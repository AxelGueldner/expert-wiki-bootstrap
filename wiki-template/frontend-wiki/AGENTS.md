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

## Rangfolge bei der Umsetzung

Gilt beim Bau jeder Komponente — unabhängig davon, woher ihre Spezifikation stammt (BaseFramework-Baseline, projektweit oder markenspezifisch) und welche externen Skills im Harness gerade installiert sind:

1. **Zuerst die Modulspezifikation lesen.** Ohne sie entsteht kein Widerspruch, der auffallen könnte — wer direkt loslegt, merkt nicht, dass er abweicht.
2. **`[verbindlich]` wird nicht überschrieben**, auch nicht durch eine externe Guidance, die es besser zu wissen meint. Ein Widerspruch wird *gemeldet*, nicht eigenmächtig aufgelöst.
3. **`[offen]` darf gefüllt werden** — durch Techstack-Regeln oder externe Guidance. Die Entscheidung wird sichtbar gemacht (`log.md`), nicht stillschweigend getroffen.
4. **Die Spezifikation sagt *was*, diese Ebene sagt *wie*.** Markup, Komponentenschnitt, Dateibenennung und Libraries entscheidet der Techstack; Interaktionsmodell und Datenbedarf nicht.

Zu den Status: [Statusmarkierungen](../base-framework/standards/statusmarkierungen.md).

**Im Ergebnis benennen, worauf die Umsetzung sich gestützt hat** — welche Spezifikation, welche externe Guidance, und welche erwartete Quelle nicht verfügbar war. Welche Skills installiert sind, unterscheidet sich von Arbeitsplatz zu Arbeitsplatz; ohne diesen Hinweis bleibt unsichtbar, warum zwei Umsetzungen derselben Spezifikation auseinandergehen.

## Verwandte Wikis

| Wiki | Wann konsultieren |
|---|---|
| [`design-wiki/`](../design-wiki/) | Um zu prüfen, welche Design-Regeln/Tokens für eine Marke gelten, bevor ein Export läuft. |

## Sprache

Deutsch, sofern nicht anders mit dem Projektteam vereinbart.
