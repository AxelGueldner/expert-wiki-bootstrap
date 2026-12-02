# AGENTS.md — Frontend Wiki

Dieses Wiki trägt die Informationen und Skills, die für die **Code-seitige Umsetzung** eines Designs nötig sind — insbesondere den Export von Design Tokens aus Figma zu CSS Custom Properties sowie Coding-Styleguides und Architektur-Dokumentation.

> Konzeptioneller Hintergrund: [`/expert-wiki.md`](../../expert-wiki.md) (Repo-Root).

## Scope

- **Enthält:** Technische Architektur, Coding-Styleguide, Token-Pipeline-Konzept, Barrierefreiheits-Strategie, Browser-Support.
- **Enthält nicht:** Design-Entscheidungen/Markenregeln (→ Design Wiki), Markenstrategie (→ Concept Wiki).
- Anders als Concept/Design Wiki ist dieses Wiki bei Mehrmarken-Projekten **projektweit**, nicht pro Marke — vorausgesetzt, die Marken teilen eine gemeinsame Codebasis. Teilen die Marken keine Codebasis, ist eine Aufteilung pro Marke zu prüfen.

## Struktur

```
frontend-wiki/
├── AGENTS.md
├── index.md
├── log.md
├── architektur.md
├── coding-styleguide.md
├── tokens-pipeline.md
├── barrierefreiheit.md
├── browser-support.md
└── tools/                   ← lauffähige Skripte, z.B. Figma-Token-Generator
```

## Frontmatter-`type`-Werte

| type | Verwendung |
|---|---|
| `Referenz` | Technische Referenzdokumentation |
| `Analyse` | LLM-generierte Analyse/Vergleich |

## Workflows

### Token-Export anstoßen

Details hierzu sollten als eigener Skill dokumentiert werden (analog zu `tools/<generator>/`), sobald eine konkrete Pipeline existiert. Grundprinzip: Figma-Variablen auslesen, pro Collection die zugehörige CSS-Datei vollständig neu generieren (kein inkrementelles Merging), Aliase als Referenzen beibehalten statt aufzulösen.

### Query

1. `index.md` lesen, relevante Seite identifizieren.
2. Antwort mit Verweisen ausgeben.

## Verwandte Wikis

| Wiki | Wann konsultieren |
|---|---|
| [`design-wiki/`](../design-wiki/) | Um zu prüfen, welche Design-Regeln/Tokens für eine Marke gelten, bevor ein Export läuft. |

## Sprache

Deutsch, sofern nicht anders mit dem Projektteam vereinbart.
