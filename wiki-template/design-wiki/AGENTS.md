# AGENTS.md — Design Wiki

Dieses Wiki ist Briefing **und** Werkstatt für einen LLM-Agenten, der über eine Figma-Anbindung (Desktop-Bridge-MCP o.ä.) autonom Screendesigns erzeugt. Pro Marke ein Unterordner.

> Konzeptioneller Hintergrund: [`/expert-wiki.md`](../../expert-wiki.md) (Repo-Root).

## Scope

- **Enthält:** konkrete Design-Regeln (Farben, Typografie, Layout Constraints), Templates, projektspezifische Modulspezifikationen, Manual-Work-Kennzeichnungen.
- **Enthält nicht:** Markenstrategie/Zielgruppe (→ Concept Wiki, hier nur referenziert), Token-Export/Code (→ Frontend Wiki), vollständige Token-Abschriften (siehe §Tokens unten).
- UseCases werden **nicht hier erarbeitet** — sie kommen aus dem Concept Wiki und werden hier nur per Verweis (Name/ID) konsumiert.

## Struktur

```
design-wiki/
├── AGENTS.md
├── index.md
├── log.md                   ← wiki-weite, marken-übergreifende Vorgänge
├── templates/                ← projektweit, markenübergreifend (siehe unten)
│   └── <template>.md
├── komponenten/               ← projektweit, markenübergreifend (siehe unten)
│   └── <modul>.md
└── <marke>/
    ├── index.md
    ├── log.md
    ├── design-rules.md       ← flach, konkret: Hex/RGB/CMYK-Farbtabelle, Typografie, Layout Constraints
    ├── manual-work-pick.md   ← generierte Aggregatsicht (siehe unten)
    ├── templates/
    │   └── <template>.md      ← überschreibt gleichnamiges projektweites Template
    └── komponenten/
        └── <modul>.md         ← überschreibt gleichnamiges projektweites Modul und/oder BaseFramework
```

`../base-framework/` liegt auf gleicher Ebene wie dieses Wiki (Sibling zu `concept-wiki/`, `design-wiki/`, `frontend-wiki/`) — es ist Input für das Design Wiki, kein Unterordner davon.

## Markenübergreifende Templates und Komponenten

Templates und Modulspezifikationen, die für alle Marken eines Projekts gleichermaßen gelten, werden auf der projektweiten Ebene `design-wiki/templates/` bzw. `design-wiki/komponenten/` angelegt — nicht pro Marke dupliziert. Override-Kette bei Namensgleichheit: `<marke>/` > `design-wiki/` (projektweit) > `../base-framework/` (externes Repo) — jede Ebene ersetzt die darunterliegende vollständig, kein Merge. Faustregel: solange keine Marke tatsächlich abweicht, neuer Inhalt entsteht projektweit; ein markenspezifischer Override entsteht erst bei konkretem Divergenzfall. Details: [`/expert-wiki.md`](../../expert-wiki.md), Abschnitt „Markenübergreifende Ebene".

## Status-Spalte in `komponenten.md`/`templates.md`

Die Übersichtsdateien (`komponenten/komponenten.md`, `templates/templates.md`, projektweit wie pro Marke) führen eine **Status-Spalte** pro Eintrag — nicht nur, ob eine Datei existiert, sondern wie weit sie tatsächlich briefinggestützt spezifiziert ist (z.B. „Freigegeben", „Teilweise offen — X fehlt", „Vollständig offen — kein Briefing-Material"). Beim Pflegen der Übersicht nach jeder Änderung aktuell halten. Der Nutzen: eine Entscheidung/Freigabe kann im Log existieren, ohne dass die zugehörige Modulspezifikation bereits angelegt wurde — die Status-Spalte macht genau diese Lücke sichtbar, statt dass sie erst beim nächsten Lint-Pass zufällig auffällt (siehe [`/expert-wiki.md`](../../expert-wiki.md), §10).

## Frontmatter-`type`-Werte

| type | Verwendung |
|---|---|
| `Designregel` | `design-rules.md` |
| `Template` | Einzelnes Template, zusammengesetzt aus Modulen |
| `Modulspezifikation` | Aufbau/Funktion/Interaktionsmodell/Datenbedarf eines Moduls — sowohl im BaseFramework als auch bei projektspezifischen Overrides. **Keine Figma-Datei zugrunde** — reine Spezifikation, aus der der Agent pro Projekt ein neues, markenspezifisches Modul in Figma baut. |

Zusätzliche Frontmatter-Felder (nicht Teil der OKF-Pflichtfelder, aber Konvention dieses Wikis):
- `usecase_ref` — Verweis auf die UseCase-ID im Concept Wiki, aus der ein Template entstanden ist.
- `requires_human: true` + `reason: "..."` — Manual-Work-Pick-Flag (siehe §Manual Work Pick).
- `resource` — OKF-Standardfeld (siehe `SPEC.md` §4.1), hier verwendet für Figma-Deep-Links:
  - Auf `design-rules.md`: kanonische Figma-Design-/Library-Datei der Marke (einmal pro Marke, nicht pro Datei wiederholen).
  - Auf `templates/<template>.md` und `komponenten/<modul>.md`: Node-Deep-Link des **in diesem Projekt tatsächlich gebauten** Figma-Ergebnisses — optional, erst nach dem Bau ergänzt, rein zur schnellen menschlichen Nachprüfung. Nie bei BaseFramework-Modulspezifikationen (dort existiert kein Figma-Pendant).

## Farbregeln — wichtig

Farben werden **direkt und konkret** in `design-rules.md` dokumentiert (Hex/RGB/CMYK als Tabelle), nicht als separate verschachtelte Datei und nicht als blumige Prosa-Umschreibung. Werte stammen direkt aus dem Briefing-Material (CD-Manual), nicht aus eigener Interpretation.

```markdown
| Name | Hex | RGB | CMYK | Verwendung |
|---|---|---|---|---|
| Primär | #112233 | 17,34,51 | ... | Hauptfarbe, CTAs |
```

## Override-Kette: Marke > Projektweit > BaseFramework

Modulspezifikationen im BaseFramework (externes Repo, siehe [`../base-framework/`](../base-framework/)) gelten als Baseline — reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf, **ohne zugehörige Figma-Datei**. Eine gleichnamige Modulspezifikation in `design-wiki/komponenten/` (projektweit) überschreibt die BaseFramework-Variante für dieses Projekt vollständig; eine gleichnamige Spezifikation in `<marke>/komponenten/` überschreibt wiederum die projektweite Variante (und damit auch das BaseFramework) für diese eine Marke. Kein Merge, keine Teilüberschreibung auf irgendeiner Stufe — bei Namensgleichheit gewinnt immer die speziellere Ebene. In allen Fällen baut der Design-Agent daraus jedes Mal ein komplett neues, markenspezifisches Modul in Figma — nur der Markenkontext (Farben, Schriften, Icons) kommt aus `design-rules.md` hinzu, Aufbau/Funktion/Interaktion bleiben wie spezifiziert.

## Statusmarkierungen in Spezifikationen

Jede normative Aussage in einer Modulspezifikation trägt einen Status — `[verbindlich]`, `[offen]` oder `[optional]`. Das gilt **auch für Komponenten ohne BaseFramework-Entsprechung**: Eine in der Konzeptphase neu spezifizierte Komponente wird genauso markiert wie eine Baseline. Sonst kann die Umsetzungsebene bei ihr nicht erkennen, was festliegt und was sie selbst entscheiden darf.

Definition und Regeln: [Statusmarkierungen](../base-framework/standards/statusmarkierungen.md).

Die Markierungen regeln **nicht** die Override-Kette (siehe oben) — ein Projekt darf auch eine `[verbindlich]`-Aussage der Baseline ersetzen. Sie regeln, was Umsetzungsebene und externe Quellen von sich aus tun dürfen.

## Tokens — kein Abbild im Wiki

Farb-/Größen-/Typografie-Tokens werden **nicht** als vollständige Abschrift im Wiki gepflegt — die Figma-Variablen selbst sind die Quelle der Wahrheit. Damit der Design-Agent trotzdem versteht, wofür eine Variable gedacht ist, sollte das **Description-Feld der Figma-Variable** gepflegt sein (nicht eine Wiki-Seite). `design-rules.md` enthält nur die für Markenregeln relevante, konkrete Teilmenge (siehe §Farbregeln) — kein 1:1-Abgleich mit allen Figma-Collections. Ein systematischer Diskrepanz-Abgleich zwischen Figma-Stand und Frontend-Code ist Aufgabe des Frontend Wikis (Token-Export-Workflow), nicht dieses Wikis.

## Manual Work Pick

Statt einer manuell gepflegten Liste: `requires_human`-Frontmatter-Flag auf Template-/Komponenten-Ebene, gesetzt entweder

- **explizit** — weil bereits im Concept Wiki (UseCase-Ebene) so vorgegeben, oder
- **implizit** — weil der Design-Agent während der Arbeit selbst erkennt, dass menschliche Gestaltung nötig ist.

`manual-work-pick.md` ist eine **generierte Übersicht** über alle gesetzten Flags der Marke — bei Bedarf neu aus den Frontmatter-Daten zusammenstellen, nicht eigenständig fortschreiben.

## Platzhalter in Figma

*(Platzhalter für Skill — noch zu verfassen.)* Wenn der Agent Platzhalter-Nodes in Figma anlegt (z.B. für noch nicht final gestaltete Inhalte), braucht es eine Namenskonvention, damit diese später zuverlässig auffindbar/aufräumbar sind. Details folgen in einem eigenen Skill.

## Workflows

### Design-Rules aus Briefing ableiten

1. `design-rules.md` der Marke ggf. anlegen/aktualisieren — Werte direkt aus der Synthese `../quellen/<marke>/syntheses/<quelle>--design.md` oder direkt aus Original-CD-Material unter `../quellen/<marke>/briefs/` übernehmen (siehe [`quellen/AGENTS.md`](../quellen/AGENTS.md)).
2. Keine Interpretation von Farbwerten — bei Unsicherheit beim Menschen nachfragen statt zu schätzen.

### Template aus UseCase ableiten

1. UseCase im Concept Wiki lesen (`../concept-wiki/<marke>/usecases/` und/oder `../concept-wiki/usecases/`).
2. Prüfen, ob eine passende Modulspezifikation existiert — in dieser Reihenfolge: `<marke>/komponenten/` (markenspezifischer Override) → `design-wiki/komponenten/` (projektweit) → `../base-framework/` (externe Baseline).
3. Template-Datei anlegen (projektweit unter `design-wiki/templates/`, oder markenspezifisch unter `<marke>/templates/` bei tatsächlicher Abweichung), `usecase_ref` setzen, verwendete Module auflisten.
4. Modul(e) gemäß Spezifikation + `design-rules.md` neu in Figma bauen; optional `resource` mit dem resultierenden Node-Link ergänzen.
5. Falls menschliche Gestaltung nötig erscheint: `requires_human` setzen mit Begründung.
6. Eintrag in `<marke>/log.md`.

## Verwandte Wikis

| Wiki | Wann konsultieren |
|---|---|
| [`../quellen/`](../quellen/) | Rohquellen und Synthesen — Ausgangspunkt für `design-rules.md`. |
| [`concept-wiki/`](../concept-wiki/) | Für UseCases, Brand Voice, Market Position — nie hier duplizieren, nur referenzieren. |
| [`frontend-wiki/`](../frontend-wiki/) | Um zu prüfen, ob eine Komponente im Code bereits existiert, bevor ein neues Design dafür entworfen wird. |
| [`../base-framework/`](../base-framework/) (externes Repo) | Baseline-Modulspezifikationen vor Neuentwicklung prüfen. |

## Sprache

Deutsch, sofern nicht anders mit dem Projektteam vereinbart.
