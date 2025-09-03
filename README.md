# Projekt: Routenplanung für Gefahrguttransport

Dieses Repository enthält den Code und die Dokumentation für ein **fiktives Szenario** zur Routenplanung beim Transport von Gefahrengütern auf Straßen. Ziel ist es, ein Verfahren zu entwickeln, das eine **zulässige und effiziente Route** vom Start- zum Zielort unter Berücksichtigung von Genehmigungen bestimmt.

## Ausgangssituation

* Die erreichbaren **Orte** sind durch Straßen verbunden.
* Für den Transport bestimmter Gefahrengüter ist **behördliche Genehmigung** auf einigen Straßen erforderlich.
* **Behörden** an bestimmten Orten stellen die benötigten Genehmigungen aus.
* Um eine Genehmigung zu erhalten, muss das Fahrzeug **bei der Behörde vorfahren**.
* Genehmigungen gelten nur für die aktuelle Route. Für jede neue Route müssen sie erneut eingeholt werden.

## Genehmigungssystem

* Es gibt **5 Typen von Genehmigungen**: `A38`, `F23`, `F24`, `K62`, `X09`.
* Jede genehmigungspflichtige Straße kann nur mit der **passenden Genehmigung** befahren werden.
* Das System erfordert die Planung von Zwischenstopps bei Behörden, um die Route legal durchzuführen.

## Zielsetzung

* Entwicklung eines Algorithmus, der:

  * eine **gültige Route** vom Start- zum Zielort findet,
  * **behördliche Stopps** zur Genehmigungseinholung berücksichtigt,
  * die Nutzung der Straßen **unter Einhaltung der Vorschriften** optimiert.

## Hinweise

* Das Projekt simuliert strategische Entscheidungen unter regulatorischen Einschränkungen.
* Optimierungskriterien können z. B. **Strecke, Zeit oder Anzahl der Stopps** sein.

## Kontakt

* **Autorin:** Tamara Boerner
* **Projekt:** Routenplanung für Gefahrguttransport
* **Hochschule:** TH Lübeck, Studiengang Informatik/Softwaretechnik
