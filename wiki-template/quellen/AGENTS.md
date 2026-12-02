# AGENTS.md — Quellen

Dieses Verzeichnis ist **kein eigenständiges Experten-Wiki** im Sinne eines Agenten-Arbeitsbereichs, sondern die gemeinsame **Rohdaten-Schicht** (siehe die Drei-Schichten-Architektur in [`llm-wiki.md`](../../llm-wiki.md), Repo-Root: Rohquellen / Wiki / Schema), aus der Concept Wiki und Design Wiki schöpfen.

> Konzeptioneller Hintergrund: [`/expert-wiki.md`](../../expert-wiki.md) (Repo-Root).

## Scope

- Primär Input für **Concept Wiki** und **Design Wiki** — ein Markenhandbuch trägt typischerweise sowohl Tonalitäts- als auch Farb-/Typografie-relevante Informationen.
- **Frontend Wiki** bezieht seinen Input meist nicht direkt von hier, sondern aus dem Output von Concept/Design Wiki — eine Frontend-relevante Synthese ist der Ausnahmefall, kein Standardpfad.
- `briefs/` und `logos/` sind **unveränderlich** — nur lesen, nie inhaltlich bearbeiten. Frontmatter darf ergänzt werden (OKF-Konformität), der Inhalt selbst bleibt Original.
- `assets/` enthält Bilder/Screenshots, ebenfalls unverändert aus der Quelle übernommen.
- `syntheses/` wird vom Agenten erstellt und gepflegt — die einzige Ebene hier, die aktiv geschrieben wird.

## Struktur

```
quellen/
├── AGENTS.md
├── index.md
├── _projekt/            ← projektweit, markenübergreifend (siehe unten) — gleiche Unterstruktur wie <marke>/
│   ├── briefs/
│   ├── logos/
│   ├── assets/
│   └── syntheses/
└── <marke>/
    ├── briefs/           ← Originaldokumente (CD-Manual etc.) — unveränderlich
    ├── logos/            ← Original-Assets (SVG etc.) — unveränderlich
    ├── assets/           ← Bilder, Screenshots
    └── syntheses/
        ├── <quelle>--concept.md    ← nur Concept-Wiki-relevante Erkenntnisse
        ├── <quelle>--design.md     ← nur Design-Wiki-relevante Erkenntnisse
        └── <quelle>--frontend.md   ← nur falls die Quelle tatsächlich Frontend-Relevantes enthält (selten)
```

## Projektweite Quellen (`_projekt/`)

Nicht jede Rohquelle lässt sich sinnvoll einer einzelnen Marke zuordnen — projektweite Abstimmungsrunden (z.B. ein wiederkehrender Jour Fixe), allgemeine Korrespondenz ohne Markenbezug, oder Frontend-/Code-Dokumentation (z.B. eine SCSS-Architekturübersicht), die für alle Marken gleichermaßen gilt. Solche Quellen gehören nach `quellen/_projekt/`, nicht in eine naheliegende Einzelmarke hineingepresst. `_projekt/` folgt derselben Unveränderlichkeits- und Pflegelogik wie `<marke>/` (`briefs/`/`logos/` unveränderlich, `syntheses/` wird gepflegt) — nur eben ohne Markenbezug. Erst wenn sich beim Sichten zeigt, dass eine vermeintlich projektweite Quelle doch nur eine Marke betrifft, wandert sie (oder ihre Synthese) gezielt dorthin.

## Warum pro Ziel-Wiki gesplittet, nicht eine Synthese für alles

Ein Design-Wiki-Agent soll beim Ableiten von `design-rules.md` nicht durch Tonalitäts-Absätze scrollen müssen, die für ihn irrelevant sind — und umgekehrt. Die Rohquelle wird **einmal** gesichtet, die Erkenntnisse aber direkt zielgerichtet in getrennte Dateien verteilt statt in eine gemeinsame Synthese geschrieben.

## Frontmatter-`type`-Werte

| type | Verwendung |
|---|---|
| `Quelle` | Ergänzendes Frontmatter auf Original-Briefs (`briefs/`) — Inhalt bleibt unangetastet. |
| `Synthese` | Dateien in `syntheses/`. |

Zusätzliches Frontmatter-Feld (Konvention dieses Wikis, kein OKF-Pflichtfeld):
- `target_wiki` — `concept-wiki`, `design-wiki` oder `frontend-wiki`. Maschinenlesbare Zuordnung, falls die Namenskonvention (`--concept`/`--design`/`--frontend`) allein nicht eindeutig greift (z.B. nach Umbenennung).

## Workflows

### Ingest — Neue Rohquelle aufnehmen

1. Datei nach `<marke>/briefs/` (oder `logos/`, `assets/`) ablegen, OKF-Frontmatter ergänzen (Original-Inhalt nicht verändern).
2. Relevante Erkenntnisse sichten und auf eine oder mehrere `syntheses/<quelle>--<ziel>.md`-Dateien verteilen — nur dort, wo tatsächlich Inhalt für dieses Ziel-Wiki existiert.
3. `index.md` dieses Ordners aktualisieren.
4. Die jeweiligen Ziel-Wikis (Concept/Design) über die neue Synthese informieren bzw. direkt die betroffenen Seiten dort aktualisieren (siehe deren eigene `AGENTS.md`-Workflows).
5. Eintrag in `log.md`, falls vorhanden/benötigt.

## Verwandte Wikis

| Wiki | Wann konsultieren |
|---|---|
| [`../concept-wiki/`](../concept-wiki/) | Konsumiert `syntheses/<quelle>--concept.md`. |
| [`../design-wiki/`](../design-wiki/) | Konsumiert `syntheses/<quelle>--design.md`. |
| [`../frontend-wiki/`](../frontend-wiki/) | Nur im Ausnahmefall, wenn eine `--frontend`-Synthese existiert. |

## Sprache

Deutsch, sofern nicht anders mit dem Projektteam vereinbart.
