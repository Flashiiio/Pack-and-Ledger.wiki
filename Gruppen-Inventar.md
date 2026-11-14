🇬🇧 [English version](Group-Inventory)

Das Gruppen-Inventar fasst die Vorräte der Spielercharaktere und der mitgeführten Lager in einem Fenster zusammen, das allen zur Verfügung steht. Die Gegenstände bleiben dabei in den jeweiligen Inventaren. Das Fenster lässt sich über die Token-Steuerung öffnen. Im Standard-Charakterbogen gibt es zusätzlich eine Kachel neben den Behältern.

- **Übersicht:** Berechnet anhand des eingestellten Tagesbedarfs, für wie viele volle Tage Nahrung und Wasser reichen. Außerdem zeigt sie die Anzahl weiterer Vorräte, etwa Fackeln oder Lampenöl. Um eine weitere Gegenstandsart zu erfassen, zieht die Spielleitung einen entsprechenden Gegenstand auf *Gegenstand verfolgen*.
- **Charaktere:** Zeigt, wie viel Nahrung, Wasser und weitere erfasste Vorräte jeder Charakter bei sich trägt.
- **Lager:** Zeigt den Inhalt von Akteuren, die die Spielleitung im Kopfbereich ihres Bogens als Lager markiert hat, etwa einem Wagen. Ein Schalter im Gruppen-Inventar legt fest, ob das Lager die Gruppe begleitet. Zurückgelassene Lager zählen nicht zum verfügbaren Vorrat; Spieler können darin nichts verändern, ablegen oder entnehmen. Die Spielleitung kann sie weiterhin bearbeiten.

Die Gegenstände sind nach Kategorien sortiert: Wasser, Nahrung, Tränke, Gifte, Schriftrollen, Kleingegenstände, Munition, Waffen und sonstige Gegenstände.

Als Nahrung oder Wasser erkennt das Modul Verbrauchsgüter vom Typ „Nahrung“ mit der Eigenschaft „Nutritious“ (Nahrung), „Hydrating“ (Wasser) oder beiden. Bei älteren dnd5e-Versionen zählt stattdessen der Untertyp „Nahrung“, „Wasser“ oder „beides“. Bei Verbrauchsgütern und Beutegegenständen prüft es zusätzlich die Namensmuster in den Einstellungen.

Bei Gegenständen mit Ladungen zählt das Modul die verbleibenden Ladungen des gesamten Stapels, andernfalls die Stückzahl. Beispiel: Fünf volle Wasserschläuche mit jeweils vier Pints ergeben 20 Pints Wasser.

Nahrung wird in halben Rationen verbraucht: Isst ein Charakter nur eine halbe Ration, merkt sich das Modul die angebrochene Ration und zieht sie erst ab, wenn auch die zweite Hälfte gegessen ist. Im Gruppen-Inventar erscheint der Vorrat dann z. B. als 2,5 Rationen.

Werden beim Verbrauch einzelne Wasserschläuche eines Stapels geleert, trennt das Modul die leeren von den noch gefüllten. Leere Wasserschläuche bleiben im Inventar. Die Spielleitung kann sie in der Übersicht des Gruppen-Inventars mit „Wasserschläuche auffüllen“ wieder füllen, einzelne auch über *Auffüllen* in ihrem Kontextmenü. Wasserschläuche, die Behälter sind (dnd5e 2024), werden mit Pints Wasser aufgefüllt. Das gilt für die Charaktere und die Lager bei der Gruppe; aufgefüllte Stapel werden dabei wieder zusammengeführt.

**Magische Quellen** fließen ebenfalls in die Berechnung der verbleibenden Vorratstage ein. Bei der Zuteilung während einer Rast gilt mit dem Standard-Tagesbedarf:

- Ein *Alchemy Jug* liefert pro Tag entweder jeweils eine halbe Ration für bis zu fünf Personen oder jeweils den Tagesbedarf an Wasser für bis zu 16 Personen.
- Ein *Tankard of Plenty* liefert pro Tag den Wasserbedarf für bis zu zwei Personen. Sein Besitzer wird zuerst versorgt.

Die tägliche Nutzung wird bei Tagesanbruch anhand der Foundry-Weltzeit zurückgesetzt. Bei einer ausgerufenen langen Rast mit der Option *Neuer Tag* stehen die magischen Quellen ebenfalls wieder zur Verfügung. Die Vorratsprognose nimmt an, dass Alchemy Jugs täglich die jeweils benötigte Nahrung oder das Wasser liefern.

![Gruppen-Inventar](images/group-inventory.png)

![Gruppen-Inventar](images/group-fund.png)

## Zugehörige Einstellungen

Zu ändern in den Moduleinstellungen (Spieleinstellungen → Einstellungen konfigurieren → Pack & Ledger).

| Einstellung | Standard | Beschreibung |
| --- | --- | --- |
| **Gruppenvorrat** | An | Zeigt Nahrung und Wasser der Gruppe im Gruppen-Inventar. Du öffnest es über die Token-Steuerung. Bei langen Rasten können Charaktere diese Vorräte nutzen. |
| **Bei der Rast automatisch nehmen** | An | Gilt, wenn ein Spieler selbst eine lange Rast beginnt: Was fehlt, wird ohne Nachfrage aus dem Gruppenvorrat genommen. Aus: Der Spieler wählt in einem Dialog. Bei einer ausgerufenen Rast teilt die Gruppe die Mahlzeiten gemeinsam ein. |
| **Nahrung pro Tag** | 1 | Rationen, die ein Charakter am Tag braucht. |
| **Wasser pro Tag** | 4 Pints | Pints Wasser, die ein Charakter am Tag braucht (ein Wasserschlauch fasst 4). |
| **Nahrung (Name)** | `^(rations?\|ration \(1 day\)\|tagesration\|ration\|proviant\|reiseproviant)\b` | Gegenstände, deren Name auf diesen regulären Ausdruck passt, zählen als Nahrung. |
| **Wasser (Name)** | `^(waterskin\|water \(pint\)\|wasserschlauch\|wasser)\b` | Gegenstände, deren Name auf diesen regulären Ausdruck passt, zählen als Wasser. |
