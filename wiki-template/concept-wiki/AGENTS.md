# AGENTS.md — Concept Wiki

Dieses Wiki ist die **Briefing-Quelle der Wahrheit** für eine oder mehrere Marken eines Projekts. Es enthält destilliertes Material aus CD-Manual, Markenstrategie und Zielgruppen-Research — kein Design, kein Code.

> Konzeptioneller Hintergrund: [`/expert-wiki.md`](../../expert-wiki.md) (Repo-Root).

## Scope

- **Enthält:** Brand Voice, Market Position, Differentiators — pro Marke. UseCases — projektweit (markenübergreifend) und/oder pro Marke, siehe §Markenübergreifende UseCases unten.
- **Enthält nicht:** konkrete Design-Entscheidungen (Farben, Typografie, Komponenten → Design Wiki), Code/Token-Pipeline (→ Frontend Wiki).
- UseCases werden hier **spezifiziert**, nicht gestaltet. Die Ableitung von Templates/Komponenten aus einem UseCase ist Aufgabe des Design Wikis.

## Struktur

```
concept-wiki/
├── AGENTS.md
├── index.md
├── log.md                 ← wiki-weite, marken-übergreifende Vorgänge
├── usecases/               ← projektweit, markenübergreifend (siehe unten)
│   ├── usecases.md         ← Übersicht
│   └── <usecase>.md
└── <marke>/
    ├── brand-voice.md
    ├── market-position.md
    ├── differentiators.md
    ├── log.md              ← marken-spezifische Vorgänge
    └── usecases/
        ├── usecases.md     ← Übersicht (nur marken-spezifische Overrides)
        └── <usecase>.md    ← überschreibt gleichnamigen projektweiten UseCase
```

Ein Ordner pro Marke. In der unbefüllten Vorlage liegt dafür `_marke-beispiel/`; beim Bootstrap wird er pro tatsächlicher Marke umbenannt/dupliziert und dieser Hinweis entfernt.

## Markenübergreifende UseCases

Solange ein UseCase für alle Marken eines Projekts gleichermaßen gilt (z.B. identische Seitentypen bei Mehrmarken-Projekten mit gemeinsamer Codebasis), wird er auf der projektweiten Ebene `concept-wiki/usecases/` angelegt — nicht pro Marke dupliziert. Erst wenn eine Marke tatsächlich einen abweichenden oder zusätzlichen UseCase braucht, entsteht unter `<marke>/usecases/` eine Datei mit identischem Namens-Slug, die den projektweiten UseCase für diese Marke vollständig überschreibt (kein Merge). Details und Begründung: [`/expert-wiki.md`](../../expert-wiki.md), Abschnitt „Markenübergreifende Ebene".

## Frontmatter-`type`-Werte

| type | Verwendung |
|---|---|
| `Markenstimme` | `brand-voice.md` |
| `Marktposition` | `market-position.md` |
| `Differenzierung` | `differentiators.md` |
| `UseCase` | Einzelner Anwendungsfall |

## Workflows

### Ingest — Neues Briefing-Material

1. Quelle sichten unter `../quellen/briefs/` (CD-Manual, Strategiedokument, Research).
2. Falls noch nicht vorhanden: passende Synthese unter `../quellen/<marke>/syntheses/<quelle>--concept.md` anlegen (siehe [`quellen/AGENTS.md`](../quellen/AGENTS.md)).
3. Relevante Aussagen aus der Synthese destillieren nach `brand-voice.md` / `market-position.md` / `differentiators.md` der betroffenen Marke — **keine Prosa-Umschreibung von Fakten, wo das Original schon konkret ist** (z.B. Zielgruppen-Alterssegmente wörtlich übernehmen, nicht umschreiben).
4. Bei neuen Anwendungsfällen: UseCase-Datei anlegen oder bestehende aktualisieren.
5. `usecases.md`-Übersicht und `index.md` der Marke aktualisieren.
6. Eintrag in `<marke>/log.md` anhängen. Nur bei Entscheidungen, die auch Design oder Frontend Wiki betreffen, zusätzlich Eintrag im Root-`log.md` des Gesamtrepos.

### UseCase definieren

Ein UseCase-Dokument sollte mindestens enthalten:
- Den Anwendungsfall in einem Satz (`description` im Frontmatter).
- Kontext: wer nutzt das, in welcher Situation.
- Falls bereits bekannt: ob dieser UseCase menschliche Gestaltung erfordert (`requires_human: true` + `reason`) — wird vom Design Wiki als expliziter Manual-Work-Pick-Hinweis gelesen.

### Query

1. `index.md` der Marke lesen, relevante Unterseiten identifizieren.
2. Antwort mit Verweisen ausgeben.

## Verwandte Wikis

| Wiki | Wann konsultieren |
|---|---|
| [`../quellen/`](../quellen/) | Rohquellen (Briefs, Logos, Assets) und Synthesen — Ausgangspunkt jedes Ingests. |
| [`design-wiki/`](../design-wiki/) | Um zu prüfen, ob ein UseCase bereits ein Template/eine Komponente hat (nicht umgekehrt — Design Wiki referenziert UseCases, nicht dieses Wiki die Designs). |
| [`frontend-wiki/`](../frontend-wiki/) | Nur bei technischen Rückfragen zur Umsetzbarkeit eines UseCase — Ausnahme, kein Standardpfad. |

## Sprache

Deutsch, sofern nicht anders mit dem Projektteam vereinbart.
