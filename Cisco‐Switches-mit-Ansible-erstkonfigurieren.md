# Cisco-Switches mit Ansible erstkonfigurieren

Dec 1, 2026

## Überblick und Annahmen

Ein Switch ohne Startkonfiguration holt sich per **AutoInstall** eine IP-Adresse und eine kleine Bootstrap-Datei. Diese aktiviert SSH. Danach setzt Ansible den Hostnamen anhand der Seriennummer. Ansible allein reicht für den ersten Schritt nicht, weil der Switch noch kein SSH anbietet.

Annahmen, bitte prüfen:

- Mit „C3650cx“ ist der **Catalyst 3560-CX** (WS-C3560CX-…) mit IOS 15.2E gemeint. Der Catalyst 3650 ist eine andere Plattform mit IOS XE. Kontrolle mit `show version`.
- Die Switche haben keine `config.text` im Flash und werden in einem **isolierten Staging-Netz** eingerichtet.
- Ein Linux-Server ist DHCP-Server, TFTP-Server und Ansible-Steuerrechner zugleich.
- Das Image unterstützt SSH (Crypto-Image, „k9“) und EEM. Ob EEM mit deiner Lizenz verfügbar ist, zeigt `event manager ?` im Konfigurationsmodus.

Cisco beschreibt für den 3560-CX auch [Zero-Touch Provisioning](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960cx_3650cx/software/release/15-2_7_e/configuration_guide/b_1527e_consolidated_3560cx_2960cx_cg/b_1527e_consolidated_3560cx_2960cx_cg_chapter_0101100.html), nennt dabei aber IOS XE 3.10.1E. Diese Anleitung nutzt deshalb nur [AutoInstall](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960cx_3650cx/software/release/15-2_5_e/configuration_guide/b_1525e_consolidated_3560cx_2960cx_cg/b_1525e_consolidated_3560cx_2960cx_cg_chapter_01001101.html), ohne Python auf dem Switch.

## Netzaufbau und IP-Plan

Server und neue Switche liegen im selben Layer-2-Netz. Jeder neue Switch wird mit einem beliebigen Access-Port an den Staging-Switch angeschlossen und nutzt dafür VLAN 1. Die Adressen sind Beispiele.

| Zweck | Adresse / Bereich |
| --- | --- |
| Staging-Netz | 192.168.100.0/24 (Maske 255.255.255.0) |
| Gateway (hier der Server, im reinen L2-Netz ungenutzt) | 192.168.100.10 |
| Linux-Server: DHCP, TFTP, Ansible | 192.168.100.10 (statisch) |
| Reserve für feste Geräte | 192.168.100.11 – .99 |
| DHCP-Pool für neue Switche | 192.168.100.100 – .199 |

- **Nur ein DHCP-Server** darf im Staging-Netz antworten. Das Netz nicht mit dem Produktivnetz verbinden.
- **Anderes Subnetz:** Dann braucht das Gateway-Interface `ip helper-address 192.168.100.10`. DHCP-Pool und Option 3 (Gateway) müssen zum Client-Netz passen, und TFTP und SSH müssen geroutet werden.
- **Spätere Management-IP:** Diese Anleitung setzt nur den Hostnamen, die Switche behalten DHCP auf VLAN 1. Für den Betrieb brauchst du eine DHCP-Reservierung oder eine statische IP je Switch.

## DHCP- und TFTP-Server

Dnsmasq liefert DHCP und TFTP aus einem Dienst. Der Switch braucht IP-Adresse, Maske, die Adresse des TFTP-Servers und den Dateinamen.

| DHCP-Angabe | Bedeutung | Wert |
| --- | --- | --- |
| yiaddr, Option 1 | IP-Adresse und Maske | aus dem Pool, /24 |
| Option 3 | Default-Gateway | 192.168.100.10 |
| Option 150 | IP des TFTP-Servers (Cisco) | 192.168.100.10 |
| Option 67 bzw. Bootfile | Name der Konfigurationsdatei | bootstrap.cfg |

Option 66 (TFTP-Servername) wird hier nicht gesetzt. In einem [Community-Bericht](https://community.cisco.com/t5/switching/bootstrap-from-dhcp-with-cisco-2960-x-3560-c-cx/m-p/2910917/highlight/true) nutzte AutoInstall sie vorrangig vor Option 150.

Installation unter Debian/Ubuntu, danach die Datei `/etc/dnsmasq.d/staging.conf` anlegen. `eth1` durch dein Staging-Interface ersetzen, das bereits die 192.168.100.10/24 hat.

```bash
sudo apt install dnsmasq
sudo mkdir -p /srv/tftp
```

```ini
# nur DHCP und TFTP, kein DNS
port=0
interface=eth1
bind-interfaces

dhcp-range=192.168.100.100,192.168.100.199,255.255.255.0,1h
dhcp-option=option:router,192.168.100.10
dhcp-option=150,192.168.100.10
dhcp-boot=bootstrap.cfg
dhcp-leasefile=/var/lib/misc/dnsmasq.leases
log-dhcp

enable-tftp
tftp-root=/srv/tftp
```

```bash
sudo dnsmasq --test
sudo systemctl restart dnsmasq
sudo journalctl -u dnsmasq -f
```

In der Firewall müssen UDP 67 und UDP 69 erreichbar sein, außerdem die TFTP-Datenverbindungen auf hohen UDP-Ports.

**Ablauf ohne Bootfile-Angabe:** Der Switch sucht dann laut [Cisco](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960cx_3650cx/software/release/15-2_5_e/configuration_guide/b_1525e_consolidated_3560cx_2960cx_cg/b_1525e_consolidated_3560cx_2960cx_cg_chapter_01001101.html) nach `network-confg`, `cisconet.cfg`, einer Datei passend zum Hostnamen, `router-confg` und `ciscortr.cfg`. Mit `dhcp-boot` gibst du den Dateinamen direkt vor.

## Bootstrap-Konfiguration

Die Datei `/srv/tftp/bootstrap.cfg` ist für alle Switche gleich und schaltet nur den SSH-Zugang frei. Der RSA-Schlüssel entsteht nicht durch eine normale Konfigurationszeile. Deshalb erzeugt ihn ein einmaliges [EEM-Applet](https://community.cisco.com/t5/network-management/crypto-generate-script/td-p/2444855/page/2) 30 Sekunden nach dem Laden.

```text
hostname SW-BOOTSTRAP
ip domain-name staging.lan
!
username ansible privilege 15 secret BITTE-AENDERN
!
! Smart Install abschalten
no vstack
!
interface Vlan1
 ip address dhcp
 no shutdown
!
ip ssh version 2
line vty 0 15
 login local
 transport input ssh
!
event manager applet GEN-RSA authorization bypass
 event timer countdown time 30
 action 1.0 cli command "enable"
 action 2.0 cli command "configure terminal"
 action 3.0 cli command "crypto key generate rsa modulus 2048"
 action 4.0 cli command "end"
!
end
```

```bash
sudo chmod 644 /srv/tftp/bootstrap.cfg
```

- Die geladene Datei landet nur in der Running-Config. Gespeichert wird erst durch Ansible. Bricht vorher etwas ab, startet ein Neustart AutoInstall erneut.
- **TFTP ist unverschlüsselt.** Nimm ein Einmal-Passwort und ersetze es nach der Inbetriebnahme.

## Ansible-Projekt

Das Playbook liest die vergebenen IPs aus der Dnsmasq-Lease-Datei und ordnet jedem Switch den Namen über seine **Seriennummer** zu. So ist egal, welche IP er bekommt. Die Seriennummern kannst du vorab vom Gehäuseetikett erfassen.

```text
switch-bootstrap/
├── ansible.cfg
├── inventory.yml
├── group_vars/switches/
│   ├── main.yml
│   └── vault.yml
├── switch_map.yml
└── site.yml
```

### Installation

IOS 15 bietet oft nur SHA-1-Schlüsselaustausch an. Paramiko 5 [unterstützt diesen nicht mehr](https://www.paramiko.org/changelog.html), daher die Versionsgrenze. Ein [Praxistest](https://computingforgeeks.com/ansible-cisco-ios/) mit IOS-15-Routern bestätigt das, ein 3560-CX wurde dort nicht getestet. Die Paramiko-Option in `network_cli` ist als veraltet markiert.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install ansible "paramiko<5"
ansible-galaxy collection list | grep -E "cisco.ios|ansible.netcommon"
```

### ansible.cfg

Die Host-Key-Prüfung ist nur für das isolierte Staging-Netz abgeschaltet, weil sich Schlüssel und IPs ständig ändern.

```ini
[defaults]
inventory = inventory.yml
host_key_checking = False

[paramiko_connection]
host_key_checking = False

[persistent_connection]
connect_timeout = 60
command_timeout = 60
```

### inventory.yml

Die Switche kommen erst zur Laufzeit dazu.

```yaml
all:
  children:
    switches:
      hosts: {}
```

### group\_vars/switches/main.yml

```yaml
ansible_connection: ansible.netcommon.network_cli
ansible_network_os: cisco.ios.ios
ansible_network_cli_ssh_type: paramiko
ansible_user: ansible
ansible_password: "{{ vault_bootstrap_password }}"
```

### group\_vars/switches/vault.yml

Anlegen mit `ansible-vault create group_vars/switches/vault.yml`. Der Wert muss dem Passwort in `bootstrap.cfg` entsprechen.

```yaml
vault_bootstrap_password: "BITTE-AENDERN"
```

### switch\_map.yml

```yaml
switch_names:
  FOC00000001: SW-EG-01
  FOC00000002: SW-OG-01
```

### site.yml

```yaml
---
- name: Switche aus den DHCP-Leases ermitteln
  hosts: localhost
  gather_facts: false
  vars:
    lease_file: /var/lib/misc/dnsmasq.leases
    pool_prefix: "192.168.100."
  tasks:
    - name: Lease-Datei lesen
      ansible.builtin.slurp:
        src: "{{ lease_file }}"
      register: leases

    - name: Leases als Hosts aufnehmen
      ansible.builtin.add_host:
        name: "{{ item.split()[2] }}"
        groups: switches
      loop: "{{ (leases.content | b64decode).splitlines() }}"
      when: item.split()[2].startswith(pool_prefix)
      changed_when: false

- name: Hostname anhand der Seriennummer setzen
  hosts: switches
  gather_facts: false
  vars_files:
    - switch_map.yml
  tasks:
    - name: Auf SSH warten
      ansible.builtin.wait_for:
        host: "{{ inventory_hostname }}"
        port: 22
        timeout: 300
      delegate_to: localhost

    - name: Seriennummer auslesen
      cisco.ios.ios_facts:
        gather_subset: min

    - name: Seriennummer muss in der Zuordnung stehen
      ansible.builtin.assert:
        that: ansible_facts['net_serialnum'] in switch_names
        fail_msg: "Unbekannte Seriennummer {{ ansible_facts['net_serialnum'] }}"

    - name: Hostname setzen
      cisco.ios.ios_hostname:
        config:
          hostname: "{{ switch_names[ansible_facts['net_serialnum']] }}"
        state: merged

    - name: Einmaliges EEM-Applet entfernen
      cisco.ios.ios_config:
        lines:
          - no event manager applet GEN-RSA
        match: none

    - name: Hostname pruefen
      cisco.ios.ios_command:
        commands: show running-config | include ^hostname
      register: result
      failed_when: >-
        result.stdout[0] != 'hostname ' ~ switch_names[ansible_facts['net_serialnum']]

    - name: Konfiguration speichern
      cisco.ios.ios_config:
        save_when: modified
```

Verwendet wird das Modul [cisco.ios.ios\_hostname](https://docs.ansible.com/projects/ansible/14/collections/cisco/ios/ios_hostname_module.html). Die Aufgabe zum Entfernen des Applets meldet bei jedem Lauf „changed“.