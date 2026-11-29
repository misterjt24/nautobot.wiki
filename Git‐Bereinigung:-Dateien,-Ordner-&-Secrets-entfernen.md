# Git-Bereinigung: Dateien, Ordner & Secrets entfernen

Kompakte Übersicht der wichtigsten Befehle, um Dateien, Ordner oder sensible Daten (wie API-Keys) sicher aus einem Git-Repository zu entfernen, ohne die Repository-Struktur zu beschädigen.

---

## 1. Datei / Ordner aus Repo entfernen (ab dem nächsten Commit)

Die bisherige Commit-Historie bleibt unverändert erhalten.

* **Datei lokal & aus Git löschen:**
  ```bash
  git rm pfad/zur/datei.txt
  ```

* **Ordner lokal & aus Git löschen:**
  ```bash
  git rm -r pfad/zum/ordner
  ```

* **Nur aus Git entfernen, lokal behalten** *(danach in `.gitignore` eintragen)*:
  ```bash
  git rm --cached pfad/zur/datei.txt
  git rm -r --cached pfad/zum/ordner
  ```

* **Änderung abschließen:**
  ```bash
  git commit -m "Entferne Datei/Ordner"
  git push
  ```

---

## 2. Datei / Ordner aus Repo und allen Commits entfernen

> **Voraussetzung:** Backup erstellen, in einem frischen Klon arbeiten und `git-filter-repo` installieren (`pip install git-filter-repo` oder `brew install git-filter-repo`).

```bash
# Datei oder Ordner aus gesamter Historie löschen
git filter-repo --path pfad/zur/datei_oder_ordner --invert-paths

# Remote neu verbinden & bereinigten Stand pushen
git remote add origin <DEINE_REMOTE_URL>
git push --force --all
git push --force --tags
```

---

## 3. Text (z. B. API-Keys) aus allen Dateien in allen Commits entfernen

> **Wichtig:** Geleakte Keys/Tokens beim Anbieter **sofort sperren und neu generieren**, den Key im aktuellen Code entfernen und vorab ein Backup anlegen.

1. **Ersetzungsdatei `replacements.txt` anlegen:**
   ```text
   ALTER_API_KEY==>ENTFERNT
   ```
   *(Optional mit regulärem Ausdruck: `regex:ghp_[A-Za-z0-9]{36}==>ENTFERNT`)*

2. **Historie bereinigen & pushen:**
   ```bash
   git filter-repo --replace-text replacements.txt
   rm replacements.txt

   git remote add origin <DEINE_REMOTE_URL>
   git push --force --all
   git push --force --tags
   ```

---

## Wichtige Hinweise nach einem Force-Push

* **Neue Commit-Hashes:** Das Umschreiben der Historie erzeugt neue Commit-IDs.
* **Team-Synchronisation:** Andere Entwickler sollten das Repository entweder neu klonen oder ihren lokalen Stand sauber zurücksetzen:
  ```bash
  git fetch origin
  git reset --hard origin/<branch>
  ```
* **Speicherplatz freigeben (optional):**
  ```bash
  git gc --prune=now --aggressive
  ```
