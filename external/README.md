# external/ — fremdgepflegte Referenzdokumente

Dieser Ordner enthält Dokumente, die bewusst **nicht** als eigener Inhalt
dieses Repos versioniert werden, sondern aus ihren öffentlichen
Original-Quellen bezogen sind. Hintergrund: `expert-wiki.md` baut auf dem
LLM-Wiki-Muster und dem Open Knowledge Format auf, ohne beide neu zu
erfinden — eine eigene, hier gepflegte Kopie würde unbemerkt von der
Originalquelle abweichen (genau das Single-Source-of-Truth-Problem, das
dieses Repo an anderer Stelle vermeiden soll).

## `external/okf/` — Open Knowledge Format

Echtes **Git Submodule**, Quelle:
https://github.com/open-knowledge-format/open-knowledge-format

Eingebunden am 24.11.2026, HEAD-Commit zu diesem Zeitpunkt: `527e81a`
("Update SPEC.md"). Enthält die aktuelle Spec-Version **0.3**.

**Wichtig:** `expert-wiki.md` wurde ursprünglich gegen die einfachere
Vorgänger-Version **0.1** geschrieben (Terminologie, Frontmatter-Felder,
Abschnittsstruktur). Version 0.3 hat substanzielle neue Konzepte ergänzt
(Provenance/Trust/Lifecycle, Actor Convention, Attested Computations) —
`expert-wiki.md` ist **noch nicht** gegen diese neueren Konzepte geprüft.
Siehe `expert-wiki.md` §10 für den aktuellen Hinweis dazu.

Zur Einordnung: der Link, den der Nutzer ursprünglich für OKF genannt hatte
(`GoogleCloudPlatform/knowledge-catalog/okf`), ist laut dessen eigener
Dokumentation nur ein eingefrorener v0.2-Snapshot innerhalb eines viel
größeren, fachfremden Repos (Metadata-as-Code-CLI, Modell-Subsystem,
Demos etc.) — nicht die kanonische Quelle. Die kanonische Spec ist laut
offiziellem Ankündigungs-Blogpost (`cloud.google.com/blog/.../introducing-okf-v0-3`)
in eine eigene, dedizierte Organisation umgezogen:
`open-knowledge-format/open-knowledge-format` — das ist die hier
eingebundene Quelle.

Nebenbefund: Dieses Repo enthält unter `skills/` offenbar bereits
offizielle Agent-Skills (`okf-generate`, `okf-consume`) für den Umgang mit
OKF-Bundles — unabhängig von diesem Projekt, aber möglicherweise relevant
für das separate Vorhaben „Skill Set für wiederkehrende Arbeiten"
(`expert-wiki-skills`-Repo). Noch nicht geprüft/bewertet, nur als Fund
dokumentiert.

## `external/llm-wiki/` — LLM-Wiki-Muster

**Kein** Git Submodule, sondern eine **vendorte Kopie** mit
Herkunftsangabe. Quelle:
https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
(Autor: Andrej Karpathy, GitHub-Gist "llm-wiki.md").

Grund für die Ausnahme vom Submodule-Mechanismus: `gist.github.com` ist in
der Netzwerk-Policy dieser Umgebung nicht freigeschaltet (weder vom
Cloud-Container noch vom lokalen Gerät aus erreichbar — `git clone` scheitert
mit "request blocked: no rule allows host"). Ein echtes Submodule auf einen
Gist ist deshalb hier technisch nicht einrichtbar.

Die vendorte Kopie wurde am 24.11.2026 übernommen (Inhalt zu diesem
Zeitpunkt per Direktzugriff verifiziert, identisch mit der bereits zuvor
im Projekt vorhandenen Kopie). Da hierfür kein Commit-Pin wie bei einem
Submodule existiert: bei Zweifel an der Aktualität den Gist-Link oben
manuell prüfen.
