# Commit Messages

Kurz und einfach: **Typ + kurze Beschreibung**, was geändert wurde.

## Format

```
typ(bereich): was geändert wurde
```

Der Bereich in Klammern ist optional.

```bash
git commit -m "fix: window bug"
git commit -m "feat(login): remember me checkbox"
```

## Typen

| Typ        | Wofür                                  | Beispiel                          |
| ---------- | -------------------------------------- | --------------------------------- |
| `feat`     | Neues Feature                          | `feat: dark mode`                 |
| `fix`      | Bugfix                                 | `fix: window bug`                 |
| `docs`     | Nur Doku / Kommentare                  | `docs: update readme`             |
| `style`    | Formatierung, keine Logikänderung      | `style: format with prettier`     |
| `refactor` | Code umbauen, Verhalten bleibt gleich  | `refactor: split user service`    |
| `perf`     | Performance verbessern                 | `perf: cache api response`        |
| `test`     | Tests hinzufügen / ändern              | `test: add login tests`           |
| `build`    | Build-System, Dependencies             | `build: bump react to 19`         |
| `ci`       | CI / Pipelines                         | `ci: add lint step`               |
| `chore`    | Kleinkram (Configs, Aufräumen)         | `chore: update gitignore`         |
| `revert`   | Commit rückgängig machen               | `revert: feat: dark mode`         |

## Regeln (Git-Richtlinien)

- **Kurz halten**: Betreffzeile max. **50 Zeichen**.
- **Imperativ**: „add", „fix", „remove" – nicht „added" oder „fixes".
- **Klein anfangen**, kein Punkt am Ende.
- **Eine Sache pro Commit** – nicht alles auf einmal.
- **Betreff = was**, Body = **warum** (wenn nötig).
- Zwischen Betreff und Body eine **Leerzeile**, Body bei **72 Zeichen** umbrechen.
- Issue-Referenz ans Ende: `Closes #42`.

## Mit Body (wenn die Änderung mehr Erklärung braucht)

```bash
git commit -m "fix: window closes on resize" -m "The resize handler used the wrong
width value, so the window closed on small screens.

Closes #42"
```

Ergebnis:

```
fix: window closes on resize

The resize handler used the wrong width value, so the window
closed on small screens.

Closes #42
```

## Breaking Change

Wenn alte Aufrufe nicht mehr funktionieren: `!` nach dem Typ und `BREAKING CHANGE:` im Body.

```bash
git commit -m "feat(api)!: rename user endpoint" -m "BREAKING CHANGE: /user is now /users"
```

## Faustregel

> Kann jemand in einem Jahr verstehen, **was** und **warum** geändert wurde?
> Wenn ja → gut. Wenn nein → Body schreiben.
