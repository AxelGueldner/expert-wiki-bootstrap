# Expert Wiki — ein Multi-Wiki-Muster für autonome Design-Agenten

**Version 0.5 — Draft** (§2 um das Prinzip „Tool-Code bleibt außerhalb des Wiki-Baums" ergänzt)

Dieses Dokument beschreibt eine Erweiterung des [LLM-Wiki-Musters](/llm-wiki.md) (und baut auf dem [Open Knowledge Format](/SPEC.md) auf) für einen spezifischen Anwendungsfall: ein Set kleiner, fokussierter Wikis, die zusammen einem LLM-Agenten genug Kontext geben, um — über eine Figma-Anbindung (z.B. ein Desktop-Bridge-MCP) — eigenständig Screendesigns zu entwerfen, ausgehend von Marken-Briefing-Material.

Wie `llm-wiki.md` ist dies ein **Ideen-Dokument**, kein starres Schema. Es beschreibt das Muster; die konkrete Ausprägung entsteht in Zusammenarbeit zwischen Mensch und Agent pro Projekt. Der Ordner [`wiki-template/`](/wiki-template/) neben diesem Dokument ist eine projektneutrale Startvorlage, die dieses Muster instanziiert.

---

## 1. Warum nicht ein einziges Wiki?

Das klassische LLM-Wiki-Muster (ein Wiki, das alles über ein Projekt akkumuliert) stößt bei Design-/Frontend-Projekten an eine konkrete Grenze: **zu viele, teils redundante Daten für zu viele unterschiedliche Aufgaben.**

Drei Symptome, die den Split motivieren:

1. **Fehlende Trennung der Zuständigkeiten (Separation of Concerns).** Eine Standardaufgabe wie "aktualisiere die Token-Dokumentation" braucht keinen Kontext über Entscheidungsträger, Markenwerte oder Bildsprache-Regeln — aber in einem Gesamtwiki wird all das trotzdem mitgeladen oder zumindest mitgedacht.
2. **Ineffizienz bei Standardaufgaben.** Mit wachsendem Wiki steigt der Tokenverbrauch pro Routineaufgabe, und Agenten übersehen zunehmend bereits dokumentierte Stände, die in anderen Teilen desselben großen Wikis stehen — ein Zeichen für zu viel irrelevanten Kontext im Weg des eigentlich relevanten Abschnitts.
3. **Falscher Ort für bestimmte Fakten.** Manche Dinge werden mit Aufwand in Markdown dokumentiert, obwohl sie bereits in einem spezialisierten System (z.B. Figma-Variablen) die eigentliche Quelle der Wahrheit sind. Das Wiki sollte **briefen und referenzieren**, nicht alles duplizieren, was ein Tool bereits zuverlässig hält.

Die Lösung: statt eines Gesamtwikis ein **Set von Experten-Wikis**, jedes mit eigenem Scope, eigener `AGENTS.md`, und bewusst sparsamen Querverweisen statt automatischem Mitladen.

## 2. Die Bestandteile: Quellen + drei (plus) Wiki-Typen

### Quellen (keine eigenes Experten-Wiki, sondern die Rohdaten-Schicht)
Analog zur "Raw sources"-Schicht aus `llm-wiki.md`: unveränderliche Originaldokumente (Briefs, Logos, Assets) plus daraus vom Agenten erstellte **Synthesen**. Primär Input für Concept Wiki *und* Design Wiki — ein Markenhandbuch trägt meist Informationen für beide. Damit kein Wiki durch für es irrelevante Inhalte der Rohquelle navigieren muss, werden Synthesen **pro Ziel-Wiki getrennt** erstellt (`<quelle>--concept.md`, `<quelle>--design.md`, im Ausnahmefall `<quelle>--frontend.md`), nicht als eine gemeinsame Zusammenfassung.

### Concept Wiki
Die **Briefing-Quelle der Wahrheit**. Enthält, destilliert aus den Quellen-Synthesen (CD-Manual, Markenstrategie, Zielgruppen-Research o.ä.):

- **Brand Voice** — Tonalität, "things we say / never say", Umgang mit Emojis, Trigger Words.
- **Market Position** — Position im Markt, Zielgruppe.
- **Differentiators** — Abgrenzung zum Wettbewerb (normativ: was muss ein Design transportieren, um diese Differenzierung zu stützen).
- **UseCases** — konkrete Anwendungsfälle, aus denen sich im Design Wiki Templates ableiten. Die Erarbeitung der UseCases selbst ist **nicht** Aufgabe des Design Wikis — das Design Wiki konsumiert sie nur per Verweis.

Ändert sich selten; ist eher strategischer Input als Arbeitsergebnis eines Design-Agenten.

### Design Wiki
Das **Briefing + die Werkstatt** für den autonomen Design-Agenten. Enthält pro Marke:

- **Design Rules** — flach und konkret (keine blumigen Umschreibungen): Farbtabelle mit Hex/RGB/CMYK, Typografie, Layout Constraints, Photography Rules. Werte direkt aus den Quellen-Synthesen (z.B. CD-Manual) übernommen, nicht interpretiert.
- **Templates** — zusammengesetzt aus Modulen, abgeleitet aus UseCases (Concept Wiki).
- **Modulspezifikationen** — pro Projekt in Figma tatsächlich gebaute Module, deren Aufbau/Funktion/Interaktionsmodell aber im Regelfall aus dem BaseFramework stammt (siehe §3). Projektspezifische Spezifikationen können gleichnamige Gegenstücke aus dem BaseFramework überschreiben.
- **Manual Work Pick** — siehe §4.

Das Design Wiki ist der Ort, an dem ein LLM-Agent (via Figma-Bridge) tatsächlich Design-Artefakte erzeugt.

**Content vs. Konvention:** Nicht jede wiederkehrende Detail-Entscheidung gehört in jede einzelne Modulspezifikation hinein. Projektweite, aber nicht firmenweite Fakten (z.B. "welche Gridspalten nutzen Inhaltselemente auf welchem Breakpoint") werden in einer eigenen, referenzierten Datei geführt (z.B. `design-wiki/layout.md`), auf die `AGENTS.md` und einzelne Modulspezifikationen verweisen — statt die Herleitung in jeder Komponente erneut auszuschreiben. Das hält Komponenten-Dokumentation schlank und verhindert Drift zwischen mehreren Kopien derselben Konvention. Firmenweite, projektübergreifende Konzepte gehören dagegen weder hierher noch ins BaseFramework (siehe dort, „Scope-Abgrenzung").

**Design-Referenzgrößen vs. Frontend-Breakpoints:** Die Breite, auf die ein Design-Agent konkrete Viewport-Varianten baut (Design-Referenzgröße, z.B. "Mobile-Minimum" / "Desktop FullHD"), und die Breakpoints, die das Frontend tatsächlich im Code verwendet, sind **zwei unabhängige Systeme** — sie stimmen in der Praxis meist nur lose überein, da sie aus unterschiedlichen Anforderungen heraus festgelegt werden (Design-Referenzgrößen aus Kundenanforderung, Frontend-Breakpoints pro Projekt neu vergeben). Ein Design-Agent baut Viewport-Validierungen grundsätzlich auf Basis der Design-Referenzgröße, nicht auf Basis eines im Frontend-Code gefundenen Breakpoint-Werts — dass beide Zahlen auseinanderlaufen, ist kein Fehler. Die konkrete Zuordnung (welcher Breakpoint welcher Referenzgröße am nächsten kommt) ist projektspezifisch zu dokumentieren, nicht Teil dieses Musters.

### Markenübergreifende Ebene in Quellen, Concept- und Design Wiki

Bei Mehrmarken-Projekten mit gemeinsamer Codebasis sind nicht alle Inhalte tatsächlich pro Marke unterschiedlich. Rohquellen (z.B. projektweite Abstimmungsrunden, übergreifende Korrespondenz, Frontend-/Code-Dokumente ohne Markenbezug), UseCases (Concept Wiki) sowie Templates und Modulspezifikationen (Design Wiki) können **projektweit, markenübergreifend** gelten, solange keine Marke tatsächlich abweicht — eine Verdopplung identischen Inhalts pro Marke wäre dann unnötiger Pflegeaufwand ohne Mehrwert. Für Quellen gilt dieselbe Logik: `quellen/_projekt/` ist das projektweite Gegenstück zu `quellen/<marke>/`, mit identischer Unterstruktur (`briefs/`, `logos/`, `assets/`, `syntheses/`). Details: [`wiki-template/quellen/AGENTS.md`](wiki-template/quellen/AGENTS.md).

Beide Wikis bekommen dafür zusätzlich zur `<marke>/`-Ebene eine **projektweite Ebene auf Wiki-Root**:

```
concept-wiki/
├── usecases/              ← projektweit, markenübergreifend
│   └── <usecase>.md
└── <marke>/
    └── usecases/
        └── <usecase>.md   ← marken-spezifisch, überschreibt gleichnamigen projektweiten UseCase

design-wiki/
├── komponenten/            ← projektweit, markenübergreifend
│   └── <modul>.md
├── templates/              ← projektweit, markenübergreifend
│   └── <template>.md
└── <marke>/
    ├── komponenten/
    │   └── <modul>.md      ← marken-spezifisch, überschreibt gleichnamiges projektweites Modul
    └── templates/
        └── <template>.md   ← marken-spezifisch, überschreibt gleichnamiges projektweites Template
```

**Erweiterte Override-Kette (Design Wiki, Modulspezifikationen und Templates):** `<marke>/` überschreibt `design-wiki/` (projektweit) überschreibt `base-framework/` (externes Repo). Bei Namensgleichheit gewinnt immer die speziellere Ebene — kein Merge, keine Teilüberschreibung, analog zur BaseFramework-Override-Regel oben.

Faustregel, wann projektweit statt pro Marke angelegt wird: Solange kein konkreter Divergenzfall vorliegt, entsteht neuer Inhalt auf der projektweiten Ebene. Erst wenn eine Marke tatsächlich abweicht, entsteht eine marken-spezifische Datei mit identischem Namens-Slug — als bewusster, punktueller Override, nicht als Standard-Vorgehen.

### Frontend Wiki
Trägt die Informationen und Skills, die für die **Code-seitige Umsetzung** nötig sind — insbesondere den Export von Design Tokens aus Figma zu CSS Custom Properties, Coding-Styleguides, Architektur-Dokumentation. Anders als Concept/Design Wiki ist das Frontend Wiki typischerweise **projektweit**, nicht pro Marke, wenn mehrere Marken eine gemeinsame Codebasis teilen — das verbindende Element zwischen Marken ist hier technischer, nicht gestalterischer Natur. Sein Input stammt meist aus dem Output von Concept/Design Wiki, nur im Ausnahmefall direkt aus einer Quellen-Synthese.

**Tool-Code bleibt außerhalb des Wiki-Baums.** Ein lauffähiges Referenz-Tool (z.B. ein Figma-Token-Export-Generator) ist Code, kein Wiki-Konzept-Dokument — es gehört deshalb nicht als Kopie in den Wiki-Baum, auch nicht in ein eigenes Unterverzeichnis wie `frontend-wiki/tools/`. Es lebt außerhalb (typischerweise am Projekt-Root, ggf. später im Ziel-Repo), und das Wiki referenziert es nur als dokumentierten Pointer (§3), analog zur Skill-Ebene weiter unten. Eine Wiki-interne Kopie erzeugt sonst zwei Wahrheiten, die unbemerkt auseinanderlaufen, sobald nur eine der beiden tatsächlich ausgeführt und gepflegt wird.

### BaseFramework (externes Repo)
Ein **eigenständiges, über Projekte hinweg wiederverwendbares Repo** mit einem Standardset an **Modulspezifikationen** (z.B. Akkordeon, Mediengalerie, Teaser-Slider) — ausdrücklich **keine Figma-Datei mit fertigen Komponenten**, sondern reine Spezifikationen von Aufbau, Funktion, Interaktionsmodell und Datenbedarf: ein standardisierter Konzeptionsoutput. Der Gedanke: Wie ein Akkordeon strukturell und funktional aufgebaut ist, unterscheidet sich zwischen Projekten kaum — nur der Markenkontext (Farben, Schriften, Icons) weicht ab. Der Design-Agent baut aus dieser Spezifikation **jedes Mal ein komplett neues, markenspezifisches Modul in Figma**, statt eine vorgefertigte Komponente zu instanziieren.

Wird einem Design Wiki als Baseline "aufgestöpselt" (z.B. per Git Submodule), nicht pro Projekt kopiert — Verbesserungen am BaseFramework kommen so allen Projekten zugute.

**Scope-Abgrenzung:** Bewusst außerhalb des BaseFrameworks bleiben firmenweite, projektübergreifende Konzepte, die nicht modul-, sondern grundsatzbezogen sind (z.B. ein generelles Breakpoint-Modell oder ein Farbmodus-System) — auch wenn sie technisch ebenso wiederverwendbar wären wie eine Modulspezifikation. Sie würden den Scope des BaseFrameworks (reine Modulspezifikationen: Aufbau/Funktion/Interaktionsmodell/Datenbedarf) aufweichen. Für solche Konzepte eignet sich eher ein zentraler, account-weiter Mechanismus außerhalb des Wikis selbst (z.B. ein Skill) — dieses Muster trifft dazu bewusst keine abschließende Aussage.

**Override-Regel:** Eine projektspezifische Modulspezifikation mit demselben Namens-Slug wie eine BaseFramework-Spezifikation ersetzt diese vollständig für dieses Projekt. Dopplung ist hier explizit gewünscht, nicht zu vermeiden — das BaseFramework liefert die Baseline-Erwartung, das Projekt kann sie gezielt überschreiben. Bei Mehrmarken-Projekten mit einer zusätzlichen projektweiten Ebene (siehe §2, „Markenübergreifende Ebene") erweitert sich diese Kette entsprechend: marken-spezifisch > projektweit > BaseFramework.

## 3. Querverweis-Kontrakt zwischen Wikis

Mehrere Wikis brauchen eine Regel, wie sie aufeinander verweisen, ohne dass sich das Redundanzproblem nur verlagert. Konvention:

- Jede `AGENTS.md` hat einen Abschnitt **"Verwandte Wikis"**: Pfad + eine Zeile, *wann* dorthin gewechselt werden soll.
- Kein automatisches Mitladen anderer Wikis — ein Agent arbeitet primär im Wiki seines aktuellen Scopes und wechselt nur bei konkretem Bedarf (z.B. Design Wiki fragt kurz im Frontend Wiki nach, ob eine Komponente im Code schon existiert).
- Verweise sind nur dann als Dateipfad referenzierbar, wenn alle Wikis im selben Repo liegen (empfohlen). Bei separaten Repos (wie BaseFramework) bleibt der Verweis ein dokumentierter Pointer statt eines funktionierenden relativen Links.

## 4. Manual Work Pick

Es wird immer Module/Anwendungsfälle geben, die einen erfahrenen Designer statt eines autonomen Agenten brauchen. Das Muster dafür ist **bidirektional**:

- **Explizit** — bereits im Briefing (Concept Wiki, UseCase-Ebene) als "braucht menschliche Gestaltung" markiert.
- **Implizit** — der Design-Agent erkennt während der Arbeit selbst den Bedarf und markiert entsprechend.

Technisch als **Frontmatter-Feld** (`requires_human: true` + `reason: "..."`) auf Template-/Komponenten-Ebene, nicht als separat gepflegte Liste — sonst veraltet die Liste gegenüber dem tatsächlichen Stand. Eine `manual-work-pick.md`-Seite ist eine **generierte Aggregatsicht** über alle gesetzten Flags, keine eigenständig gepflegte Quelle.

## 5. Status-Spalten-Konvention

Jede Übersichtsdatei (`komponenten.md`, `usecases.md`, `templates.md` o.ä.) listet ihre Einträge tabellarisch mit einer **Status-Spalte**. Konvention:

- **Status ist Freitext, kein festes Enum.** Ein kurzer, datierter Ist-Zustand ("Baseline definiert (09.11.2026); erster konkreter Figma-Build ... (10.11.2026)") ist aussagekräftiger als eine grobe Kategorie wie "Draft/Stable/Deprecated" und zwingt nicht dazu, Zwischenzustände in ein starres Schema zu pressen.
- **Status ist ebenenbezogen, nicht global.** Auf BaseFramework-Ebene beschreibt Status den Reifegrad der Baseline-Spezifikation selbst — unabhängig vom Status eines projektspezifischen Overrides, der in der jeweiligen `<marke>/komponenten.md` bzw. `design-wiki/komponenten.md` (projektweit) separat geführt wird. Eine Komponente kann gleichzeitig "Baseline definiert" (BaseFramework) und "Überarbeitet nach Design-Feedback" (markenspezifischer Override) sein — beide Angaben widersprechen sich nicht, sie beschreiben unterschiedliche Ebenen.
- **Overrides bekommen eine eigene Übersichtstabelle**, nicht nur einen Status-Vermerk in der Haupttabelle: Jede projektweite Übersichtsdatei führt zusätzlich eine Tabelle „Markenspezifische Overrides" (Komponente/UseCase, Marke, Grund) — macht sichtbar, wo und warum von der projektweiten/BaseFramework-Baseline abgewichen wird, ohne die Haupttabelle zu überladen.
- Diese Struktur gilt unverändert für alle Übersichtsdateien, unabhängig von der Ebene (BaseFramework, projektweit, markenspezifisch) — nur der *Inhalt* der Status-Spalte unterscheidet sich je Ebene, nicht ihr Aufbau.

## 6. Logging — lokal vs. zentral

Jedes Wiki führt ein eigenes, schlankes `log.md` (OKF §7 erlaubt das auf jeder Hierarchieebene) für Vorgänge, die nur dieses Wiki betreffen. Zusätzlich gibt es **ein zentrales `log.md` auf Repo-Root**, das ausschließlich wiki-übergreifende Entscheidungen festhält — also Entscheidungen, die mehr als ein Wiki betreffen oder die Zusammenarbeit zwischen Wikis selbst verändern (z.B. "wir führen jetzt pro Marke getrennte Design-Wikis ein"). Eine dedizierte, separat gepflegte Entscheidungs-Datei mit Rationale (wie in einem früheren, nicht aufgeteilten Gesamtwiki-Ansatz) ist **kein Bestandteil dieses Musters** — Entscheidungsrationale gehört ins jeweilige Log, am Ort der Entscheidung.

## 7. Markentrennung bei Mehrmarken-Projekten

Wenn ein Projekt mehrere Marken mit gemeinsamer Codebasis umfasst:

- **Concept Wiki** und **Design Wiki**: ein Unterordner pro Marke (CDs können stark divergieren, auch wenn das verbindende Element oft organisatorisch/politisch ist).
- **Frontend Wiki**: projektweit, ein Wiki für alle Marken (gemeinsame Codebasis).

## 8. Bootstrap-Workflow für ein neues Projekt

> Die Schritte 1–3 sind bewusst in dieser Reihenfolge: **Welche Marken es gibt, steht in den Quellen.** Wer die Markenordner vorher anlegt, rät.

1. `wiki-template/` kopieren an den Zielort des neuen Projekts.
2. **Projekt unter Versionskontrolle stellen** (`git init`, erster Commit). Ohne Repo scheitert Schritt 6 — `git submodule add` bricht mit „not a git repository" ab.
3. **Briefing-Material in `quellen/briefs/` ablegen und sichten.** `briefs/` ist der einzige Abwurfort, markenunabhängig. Erst aus der Sichtung ergibt sich, welche Marken das Projekt überhaupt führt.
4. **Markenordner anlegen:** `_marke-beispiel/` in Quellen, Concept Wiki und Design Wiki pro tatsächlicher Marke umbenennen/duplizieren. Dabei **auch die Verweise nachziehen**: die `index.md` der drei Wikis zeigen sonst weiterhin auf `_marke-beispiel/` und laufen ins Leere. Ebenso die Platzhaltertitel in den Marken-Dateien (`index.md`, `log.md`, `manual-work-pick.md`).
5. **Synthesen und Wiki-Seiten befüllen:** pro Quelle und Ziel-Wiki `quellen/<marke>/syntheses/<quelle>--concept.md` bzw. `--design.md` anlegen, daraus `brand-voice.md`, `market-position.md`, `differentiators.md` und `design-rules.md` (konkrete Werte!) befüllen. Lücken ausdrücklich als offen markieren, nicht mit Annahmen schließen.
6. **BaseFramework einbinden:** zuerst den mitkopierten Platzhalterordner `base-framework/` löschen (`git submodule add` bricht sonst mit „already exists and is not a valid git repo" ab), dann aus dem Projektwurzelverzeichnis `git submodule add <url-des-base-framework-repos> base-framework` — Sibling zu `concept-wiki/`, `design-wiki/`, `frontend-wiki/`, `quellen/`. Das Submodule fixiert einen **bestimmten Commit**: Das Projekt bleibt auf dem eingebundenen Stand, bis jemand ihn bewusst mit `git submodule update --remote base-framework` nachzieht und den neuen Zeiger committet. Ältere Projekte ziehen also nicht automatisch mit — weder Erweiterungen noch Korrekturen. (Ohne Submodule-Mechanismus: Referenz samt Commit-Stand dokumentieren.)
7. **UseCases im Concept Wiki erarbeiten** — mit dem Auftraggeber/Projektteam, nicht autonom vom Agenten. Aus Briefings und Lastenheften sind UseCases in der Regel *nicht* ableitbar: Solche Dokumente beschreiben Anforderungen und Module, keine Nutzungsszenarien.
8. **`README.md` der Vorlage ersetzen.** Die mitkopierte Datei beschreibt das Template, nicht das Projekt. Durch eine Projekt-README ersetzen oder löschen.
9. Frontend Wiki mit projektspezifischer Architektur/Token-Pipeline befüllen, sobald eine Codebasis existiert.
10. Index-Dateien (`index.md`) pro Wiki aktuell halten — Standard-`index.md` nach OKF §6, keine projektspezifische Umbenennung mehr (siehe Hinweis unten).

## 9. Abweichung von früheren Konventionen

Eine frühere Variante dieses Wiki-Ansatzes benannte Verzeichnis-Übersichtsdateien nach ihrem Ordner (z.B. `marke/acme/acme.md` statt `marke/acme/index.md`), um Obsidian-Tab-Verwechslungen zu vermeiden. Diese Sonderbehandlung wird **im Expert-Wiki-Muster nicht fortgeführt** — erstens, weil nicht feststeht, ob Obsidian das darstellende Tool bleibt, zweitens, weil es von OKF §3.1 abweicht ohne zwingenden Grund. Alle Wikis in diesem Muster verwenden den reservierten Namen `index.md` gemäß Spec.

---

## 10. Verhältnis zu llm-wiki.md und SPEC.md

Dieses Dokument spezifiziert kein neues Dateiformat — jedes einzelne Wiki in diesem Muster ist weiterhin eine OKF-konforme Bundle (siehe `SPEC.md`), und die grundlegende Ingest/Query/Lint-Logik aus `llm-wiki.md` gilt unverändert pro Wiki. Was hier hinzukommt, ist ausschließlich die **Topologie mehrerer Bundles zueinander** und die daraus entstehenden Konventionen (Querverweis-Kontrakt, Override-Regel, Manual-Work-Flags, zweistufiges Logging) für den speziellen Anwendungsfall eines autonomen Design-Agenten.

## 11. Lint für Multi-Wiki-Bundles

Die generische Lint-Anleitung aus `llm-wiki.md` (Widersprüche, veraltete Aussagen, verwaiste Seiten, fehlende Querverweise) gilt weiterhin, ist aber für ein **einzelnes** Wiki formuliert. Ein Bundle aus mehreren Experten-Wikis braucht vier zusätzliche, mechanisch prüfbare Checks, die sich aus der Topologie dieses Musters ergeben und sich in der Praxis als notwendig erwiesen haben, um Dinge zu finden, die eine rein heuristische Prüfung übersehen hätte:

1. **Frontmatter-Platzierung, nicht nur -Vorhandensein.** OKF-Frontmatter muss am exakten Dateianfang stehen (`---` als erstes Byte). Eine Prüfung, die nur nach „enthält die Datei irgendwo ein Frontmatter-Delimiter" sucht, übersieht Dateien mit vorangestellten Leerzeilen — ein strenger Parser würde deren Frontmatter gar nicht erst erkennen. Lint-Check: Datei öffnen, auf `---
` als allerersten Inhalt prüfen (reservierte Namen wie `index.md`/`log.md`/`AGENTS.md`/`README.md` sind wie gewohnt ausgenommen).
2. **Linkauflösung wiki-übergreifend, nicht nur innerhalb eines Wikis.** In diesem Muster verweisen Seiten routinemäßig über Wiki-Grenzen hinweg (eine Synthese in `quellen/` auf eine Entscheidung im Design Wiki, eine `design-rules.md` auf eine Quellen-Synthese, das Frontend Wiki auf Design-Wiki-Komponenten). Ein Lint-Pass muss relative Links über die gesamte Projekt-Instanz hinweg auflösen, nicht pro Wiki isoliert — sonst bleiben genau die Links ungeprüft, die den eigentlichen Zweck der Topologie ausmachen.
3. **Verwaiste Seiten über die `index.md`-Erreichbarkeitskette.** Statt generischer Backlink-Heuristik: jede Content-Datei muss von der `index.md` ihres Wikis aus über eine Kette von Links erreichbar sein (Wiki-Root-`index.md` → Marken-`index.md` → Content-Datei, bzw. projektweite Ebene). Das ist für dieses Muster präzise und automatisierbar, weil die Index-Struktur selbst schon hierarchisch ist.
4. **`AGENTS.md`-Struktur-Diagramme gegen die tatsächliche Verzeichnisstruktur.** Jede `AGENTS.md` enthält einen literalen Verzeichnisbaum als Dokumentation. Diese Bäume veralten unbemerkt, wenn neue Dateien/Ordner entstehen (z.B. eine neue projektweite Datei), ohne dass die Doku nachgezogen wird — ein einfacher Abgleich Baum-gegen-Realität deckt das auf.

Eine fünfte Beobachtung ist kein Check, sondern eine Lint-Haltung: Findet ein Lint-Pass einen Fehler in einer **unveränderlichen Quelle** (`quellen/<marke>/briefs/`, `logos/`), wird dieser Fehler dokumentiert (Log-Eintrag, offener Punkt), nicht stillschweigend repariert — Unveränderlichkeit gilt auch für Defekte der Quelle selbst, nicht nur für ihren Inhalt.

**Zweiter Validierungsmeilenstein (funktional, nicht strukturell):** Der obige Durchlauf prüfte die migrierte **Struktur**. Ein zweiter, davon unabhängiger Testlauf in einem Beispielprojekt prüfte stattdessen, ob das Muster **funktional trägt** — end-to-end an einem durchgängigen Beispiel (BaseFramework-Baseline → markenspezifischer Figma-Build ohne neue Tokens → UseCase-Ableitung mit daraus resultierender Design-Entscheidung, Modul Akkordeon). Bestätigt wurden insbesondere die Override-Kette und die Token-Wiederverwendungs-Disziplin in der Praxis. Die dabei gefundenen Lücken waren durchweg inhaltlich-konzeptioneller Natur (fehlende Konventions-Dokumentation, unklare Scope-Grenzen) und sind in §5 bzw. in den projektspezifischen Logs eingeflossen — kein zusätzlicher mechanischer Lint-Check war nötig, um sie zu finden.
