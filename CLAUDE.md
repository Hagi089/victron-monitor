# Arbeitsregeln für dieses Repo

Obelix Strom Dashboard – statische Webseite, Deploy = Push auf `main` (GitHub Pages).
Vor jeder Arbeit `DOKUMENTATION.md` lesen; Stecker-Details in `docs/SEM6000.md`.

- Antworten und Commit-Nachrichten auf Deutsch, knapp.
- Code im ES5-Stil (`var`, `function`, Promises), kein `color-mix` – Zielgerät ist ein iPad Air 2 mit iPadOS 15 (Bluefy).
- Neue reine Logik in den PURE-Block von `app.js` und mit Unit-Test absichern.
- Nach jeder Änderung: `node tests/unit.js` und `NODE_PATH=$(npm root -g) node tests/pentest.js` – beide müssen grün sein.
- Bei UI-Änderungen vorher Screenshots zeigen (`python3 tests/screenshots.py /tmp/obelix`), erst nach Freigabe pushen.
- Anzeige- und Rechenregeln (DOKUMENTATION.md, Abschnitt 5) nicht ohne Rückfrage ändern.
- Sicherheit (Abschnitt 8) ist verbindlich: nie Schlüssel oder PIN ins Repo, CSP streng lassen, nur `textContent`, Freigabelisten für Akku und Stecker nie erweitern.
