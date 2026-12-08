# AGENTS.md — Quellen

Dieses Verzeichnis ist **kein eigenständiges Experten-Wiki** im Sinne eines Agenten-Arbeitsbereichs, sondern die gemeinsame **Rohdaten-Schicht** (siehe die Drei-Schichten-Architektur in [`llm-wiki.md`](../../llm-wiki.md), Repo-Root: Rohquellen / Wiki / Schema), aus der Concept Wiki und Design Wiki schöpfen.

> Konzeptioneller Hintergrund: [`/expert-wiki.md`](../../expert-wiki.md) (Repo-Root).

## Scope

- Primär Input für **Concept Wiki** und **Design Wiki** — ein Markenhandbuch trägt typischerweise sowohl Tonalitäts- als auch Farb-/Typografie-relevante Informationen.
- **Frontend Wiki** bezieht seinen Input meist nicht direkt von hier, sondern aus dem Output von Concept/Design Wiki — eine Frontend-relevante Synthese ist der Ausnahmefall, kein Standardpfad.
- `briefs/` und `logos/` sind **unveränderlich** — nur lesen, nie inhaltlich bearbeiten. Frontmatter darf ergänzt werden (OKF-Konformität), der Inhalt selbst bleibt Original.
- `syntheses/` wird vom Agenten erstellt und gepflegt — die einzige Ebene hier, die aktiv geschrieben wird.

## Struktur

```
quellen/
├── AGENTS.md
├── index.md
├── briefs/              ← EINZIGER Abwurfort für Originaldokumente, markenunabhängig — unveränderlich
├── _projekt/
│   └── syntheses/        ← Erkenntnisse ohne Markenbezug (siehe unten)
└── <marke>/
    ├── logos/            ← Original-Assets (SVG etc.), eindeutig dieser Marke zugehörig — unveränderlich
    └── syntheses/
        ├── <quelle>--concept.md    ← nur Concept-Wiki-relevante Erkenntnisse
        ├── <quelle>--design.md     ← nur Design-Wiki-relevante Erkenntnisse
        └── <quelle>--frontend.md   ← nur falls die Quelle tatsächlich Frontend-Relevantes enthält (selten)
```

## Projektweite Quellen (`_projekt/`)

Nicht jede Rohquelle lässt sich sinnvoll einer einzelnen Marke zuordnen — projektweite Abstimmungsrunden (z.B. ein wiederkehrender Jour Fixe), allgemeine Korrespondenz ohne Markenbezug, oder Frontend-/Code-Dokumentation (z.B. eine SCSS-Architekturübersicht), die für alle Marken gleichermaßen gilt. Weil alle Originaldokumente ohnehin zentral in `briefs/` liegen, betrifft diese Unterscheidung nur die **Synthesen**: Erkenntnisse ohne Markenbezug werden nach `_projekt/syntheses/` geschrieben, nicht in eine naheliegende Einzelmarke hineingepresst. Im Zweifel `_projekt/` wählen — eine dort abgelegte Erkenntnis ist für alle sichtbar, eine in der falschen Markenmappe für niemanden. Zeigt sich später, dass sie doch nur eine Marke betrifft, wandert sie gezielt dorthin.

## Warum pro Ziel-Wiki gesplittet, nicht eine Synthese für alles

Ein Design-Wiki-Agent soll beim Ableiten von `design-rules.md` nicht durch Tonalitäts-Absätze scrollen müssen, die für ihn irrelevant sind — und umgekehrt. Die Rohquelle wird **einmal** gesichtet, die Erkenntnisse aber direkt zielgerichtet in getrennte Dateien verteilt statt in eine gemeinsame Synthese geschrieben.

## Frontmatter-`type`-Werte

| type | Verwendung |
|---|---|
| `Quelle` | Ergänzendes Frontmatter auf Original-Briefs (`briefs/`) und Original-Assets (`<marke>/logos/`) — Inhalt bleibt unangetastet. |
| `Synthese` | Dateien in `syntheses/`. |

Zusätzliche Frontmatter-Felder (Konventionen dieses Wikis, keine OKF-Pflichtfelder):
- `target_wiki` — `concept-wiki`, `design-wiki` oder `frontend-wiki`. Maschinenlesbare Zuordnung, falls die Namenskonvention (`--concept`/`--design`/`--frontend`) allein nicht eindeutig greift (z.B. nach Umbenennung).
- `prueffassung` — nur wenn gegen eine umgerechnete Fassung synthetisiert wurde: `true`. Die Einzelheiten (Originalgröße, Parameter, Verbleib des Originals) stehen in `briefs/index.md` und werden dort gepflegt, nicht in jeder Synthese wiederholt.

## Workflows

### Ingest — Neue Rohquelle aufnehmen

1. Datei liegt in `briefs/` (zentral, markenunabhängig) — OKF-Frontmatter ergänzen, Original-Inhalt nicht verändern. Markenspezifische Original-Assets wie Logos gehören stattdessen nach `<marke>/logos/`.
2. Relevante Erkenntnisse sichten und auf eine oder mehrere `syntheses/<quelle>--<ziel>.md`-Dateien verteilen — nur dort, wo tatsächlich Inhalt für dieses Ziel-Wiki existiert.
3. `index.md` dieses Ordners aktualisieren.
4. Die jeweiligen Ziel-Wikis (Concept/Design) über die neue Synthese informieren bzw. direkt die betroffenen Seiten dort aktualisieren (siehe deren eigene `AGENTS.md`-Workflows).
5. Eintrag in `log.md`, falls vorhanden/benötigt.

## Umgang mit dem Quellenformat

Rohquellen kommen meist als PDF, oft als Scan oder Export, häufig zusätzlich als automatische Markdown-Konvertierung. Daraus folgen drei Regeln:

**Zum Orientieren das Inhaltsverzeichnis der Quelle nutzen, nicht die Stichwortsuche.** Konvertierte PDFs haben oft nur „Page N" als Überschrift und damit keine nutzbare Gliederung. Das Inhaltsverzeichnis steht aber meist im Fließtext der ersten Seiten. Eine Stichwortzählung führt dagegen in die Irre: In einer Ausschreibung etwa häuft sich „Design" dort, wo Designangebote *bewertet* werden, und nicht dort, wo Designvorgaben stehen.

**Wo die Aussage im Bild sitzt, das PDF ansehen — nicht die Textfassung.** Markenquellen tragen ihren verbindlichsten Teil oft in Abbildungen: Do-/Don't-Bildbeispiele, Logo-No-Gos, Freiraumskizzen, Layoutraster. In der Textkonvertierung bleibt davon nichts übrig. Eine rein textbasierte Synthese erzeugt dann eine Bildsprache, die der Marke widerspricht — und niemand merkt es, weil der Text ja ausgewertet wurde.

**Seitenzählung abgleichen, bevor man ihr traut.** Textfassung und PDF laufen auseinander, wenn die Konvertierung Seiten übersprungen hat. Eine bekannte Seite als Kontrolle ansehen, bevor man nach Seitenzahlen arbeitet.

## Quellen aufbewahren — Prüffassung statt Original

Rohquellen werden **nicht gelöscht**, auch nicht nach abgeschlossenem Ingest. Zwei Gründe: Synthesen sind Interpretationen, und die Herkunftsangabe „Quelle" in einer `design-rules.md` ist nur so lange überprüfbar, wie die Quelle existiert. Zudem wird ein Ingest besser, wenn das System besser wird — ohne Original lässt sich nichts nachziehen.

Große Dateien kommen trotzdem nicht in Originalgröße ins Repo. Wann eine Prüffassung erzeugt wird, entscheidet die Dateigröße — die Schwellen stammen nicht aus Geschmack, sondern aus den Grenzen der Plattform: Git warnt ab **50 MiB**, GitHub verweigert Dateien über **100 MiB** ([Dokumentation](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)).

| Dateigröße | Vorgehen |
|---|---|
| **unter 25 MiB** | unverändert ablegen, nichts prüfen |
| **25–50 MiB** | mit `pdf-pruefassung --info` ansehen. Umrechnen **nur**, wenn die Analyse zeigt, dass substanziell etwas zu holen ist (verlustfrei gespeicherte Fotos, Bilder weit über der nötigen Auflösung). Sonst unverändert lassen — eine bereits effizient komprimierte Datei verliert durch Umrechnen nur Qualität. |
| **über 50 MiB** | Prüffassung erzeugen. Ab hier warnt Git, ab 100 MiB ist Schluss. |

Zwei Ausnahmen:

- **Vektor-PDFs nie umrechnen.** Dort gibt es keine eingebetteten Fotos zu verkleinern, und Rastern wäre reiner Verlust. Das Werkzeug lässt sie ohnehin unangetastet, aber der Lauf erübrigt sich.
- **Lässt sich eine Datei nicht unter 50 MiB bringen, ohne ihre Beweiskraft zu verlieren**, gehört sie nicht ins Repo. Dann in `briefs/index.md` mit Fundort verzeichnen und draußen lassen — das ist ehrlicher, als eine unbrauchbare Fassung zu committen.

**Nach dem Umrechnen gegenlesen**, ob die Aussagen noch tragen, statt nur auf die Dateigröße zu schauen. Wenn nicht: `--maxpx` und `--quality` erhöhen und erneut prüfen.

Unabhängig von der Größe gilt: **In `briefs/` liegt nur, woraus tatsächlich synthetisiert wurde** — nicht die komplette Kundenlieferung.

Die Prüffassung muss **gut genug sein, um jede daraus abgeleitete Behauptung zu belegen** — lesbarer Text, beurteilbare Abbildungen. Drucktauglich muss sie nicht sein. Das Original in Originalauflösung bleibt beim Auftraggeber; das Repo hält eine Prüffassung, kein Archiv.

Werkzeug dafür: `pdf-pruefassung` im Tools-Repo. Es erhält die Textebene und rechnet nur eingebettete Rasterbilder um. Dass `--info` vorweg steht, hat einen Grund: Große PDFs entstehen meist nicht durch hohe Auflösung, sondern durch Fotos, die verlustfrei statt als JPEG abgelegt sind — wer nur die Pixelmaße prüft, findet das nicht und hält die Datei für nicht reduzierbar.

**In `briefs/` liegt genau eine Datei pro Quelle** — die, die committet wird. Bei großen Rasterexporten ist das die Prüffassung, unter dem Namen der Quelle. Das Original wird dabei **aus dem Wiki-Verzeichnis herausgenommen**, nicht danebengelegt: Zwei Dateien nebeneinander hieße, bei jedem Commit die richtige auswählen zu müssen, und früher oder später wählt jemand falsch. Wo das Original bleibt, entscheidet das Projekt (Projektablage, Kundensystem) — nur eben nicht hier.

Die Prüffassung ist trotzdem ein **abgeleitetes Artefakt** und muss als solches erkennbar sein. Das leistet nicht der Dateiname, sondern das Verzeichnis [`briefs/index.md`](briefs/index.md): Es führt je Quelle Herkunft, Originalgröße, Umrechnungsparameter und den Verbleib des Originals.

## Verwandte Wikis

| Wiki | Wann konsultieren |
|---|---|
| [`../concept-wiki/`](../concept-wiki/) | Konsumiert `syntheses/<quelle>--concept.md`. |
| [`../design-wiki/`](../design-wiki/) | Konsumiert `syntheses/<quelle>--design.md`. |
| [`../frontend-wiki/`](../frontend-wiki/) | Nur im Ausnahmefall, wenn eine `--frontend`-Synthese existiert. |

## Sprache

Deutsch, sofern nicht anders mit dem Projektteam vereinbart.
