# BaseFramework — Platzhalter

Dieses Verzeichnis ist als Einbindungspunkt für ein **externes, eigenständig weiterentwickeltes BaseFramework-Repo** gedacht (z.B. als Git Submodule). Es enthält ein Standardset an **Modulspezifikationen** (z.B. Akkordeon, Mediengalerie, Teaser-Slider) — **keine Figma-Datei**, sondern reine Spezifikationen von Aufbau, Funktion, Interaktionsmodell und Datenbedarf: ein standardisierter Konzeptionsoutput. Der Design-Agent baut daraus pro Projekt ein komplett neues, markenspezifisches Modul in Figma; nur der Markenkontext (Farben, Schriften, Icons) kommt aus `../<marke>/design-rules.md` hinzu.

Beim Bootstrap eines neuen Projekts:

1. **Diesen Platzhalterordner löschen.** `git submodule add` bricht sonst mit „already exists and is not a valid git repo" ab.
2. Aus dem Projektwurzelverzeichnis einbinden: `git submodule add <url-des-base-framework-repos> base-framework`.
3. Projektspezifische Overrides leben in `../<marke>/komponenten/` — gleicher Namens-Slug wie im BaseFramework = Override der Spezifikation (siehe `AGENTS.md`).

**Versionsbindung:** Ein Submodule zeigt auf einen bestimmten Commit, nicht auf „den neuesten Stand". Das Projekt arbeitet mit genau den Spezifikationen, gegen die es gebaut wurde, bis jemand den Zeiger bewusst mit `git submodule update --remote base-framework` nachzieht und committet. Das ist gewollt — es schützt laufende Projekte vor Änderungen am Standard, bedeutet aber auch, dass Korrekturen nicht von selbst ankommen.
