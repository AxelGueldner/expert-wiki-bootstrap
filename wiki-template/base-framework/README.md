# BaseFramework — Platzhalter

Dieses Verzeichnis ist als Einbindungspunkt für ein **externes, eigenständig weiterentwickeltes BaseFramework-Repo** gedacht (z.B. als Git Submodule). Es enthält ein Standardset an **Modulspezifikationen** (z.B. Akkordeon, Mediengalerie, Teaser-Slider) — **keine Figma-Datei**, sondern reine Spezifikationen von Aufbau, Funktion, Interaktionsmodell und Datenbedarf: ein standardisierter Konzeptionsoutput. Der Design-Agent baut daraus pro Projekt ein komplett neues, markenspezifisches Modul in Figma; nur der Markenkontext (Farben, Schriften, Icons) kommt aus `../<marke>/design-rules.md` hinzu.

Beim Bootstrap eines neuen Projekts:

1. Das BaseFramework-Repo hier einbinden (`git submodule add <url> base-framework`).
2. Projektspezifische Overrides leben in `../<marke>/komponenten/` — gleicher Namens-Slug wie im BaseFramework = Override der Spezifikation (siehe `AGENTS.md`).

*(Solange kein BaseFramework-Repo existiert, bleibt dieser Ordner ein reiner Platzhalter.)*
