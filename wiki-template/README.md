# Wiki-Template — projektneutrale Startvorlage

> **Diese Datei gehört nicht ins fertige Projekt.** Sie beschreibt die Vorlage, nicht den Auftritt. Beim Bootstrap durch eine Projekt-README ersetzen oder löschen (Workflow §8, Schritt 8).

Dies ist die Instanziierung des in [`/expert-wiki.md`](../expert-wiki.md) beschriebenen Musters. Kopiere diesen Ordner an den Zielort eines neuen Projekts und folge dem Bootstrap-Workflow dort (§7).

## Enthalten

* `quellen/` — Rohquellen (Briefs, Logos, Assets, unveränderlich) + LLM-Synthesen, pro Marke, gemeinsame Basis für Concept und Design Wiki.
* `concept-wiki/` — Briefing-Quelle (Brand Voice, Market Position, Differentiators, UseCases), pro Marke.
* `design-wiki/` — Design-Regeln, Templates, Modulspezifikationen (projektspezifisch), Manual Work Pick, pro Marke.
* `base-framework/` — externes, eigenständig weiterentwickeltes Repo (Submodule-Referenz) mit Standard-Modulspezifikationen. Sibling zu `design-wiki/`, dient diesem als Input/Baseline.
* `frontend-wiki/` — Technische Umsetzung, projektweit.

Jedes Wiki hat seine eigene `AGENTS.md` mit Struktur, Frontmatter-Typen und Workflows.

## Platzhalter

Alle mit `_marke-beispiel` oder "Platzhalter"/"offen" gekennzeichneten Inhalte sind Platzhalter und müssen beim Bootstrap eines konkreten Projekts durch echtes Material ersetzt werden.
