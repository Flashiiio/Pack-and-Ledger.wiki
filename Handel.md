🇬🇧 [English version](Trading)

Über die Schaltfläche *Handeln* unter der Spielerliste können zwei Charaktere Gegenstände und Münzen tauschen. Auch der Handel mit NSC ist möglich; für NSC ohne Spieler übernimmt die Spielleitung.

Beide Seiten stellen ihre Angebote in einem gemeinsamen Fenster zusammen und sehen Änderungen sofort. Jede Angebotsänderung setzt beide Zustimmungen zurück. Sobald beide zustimmen, prüft das Modul die Angebote und überträgt die Gegenstände und Münzen. Reicht der Platz beim Empfänger nicht aus, wird der Tausch zurückgenommen. Der abgeschlossene Handel erscheint im Chat.

Standardmäßig müssen die beteiligten Tokens in Handelsreichweite stehen. Die Reichweite ist einstellbar. Handelt die Spielleitung für beide Seiten, entfällt diese Prüfung.

![Handel](images/trading.png)

## Händler

Die Spielleitung kann einen NSC als Händler einrichten. Spieler kaufen und verkaufen dann in einem Ladenfenster. Die Spielleitung sieht den Korb live und muss jedem Geschäft zustimmen. Die Schaltfläche *Handeln* öffnet bei Händlern dieses Ladenfenster.

### Händler einrichten (Spielleitung)

Öffne den Bogen des NSC und klicke im Kopf auf **Händler einrichten**.

**Allgemein**

- **Ist Händler:** schaltet den Laden ein.
- **Ladenname** und **Bild:** ersetzen Name und Porträt des NSC für die Spieler (im Laden, in Meldungen und auf der Chatkarte).
- **Beschreibung:** steht oben im Laden neben dem Bild.
- **Spieler können Gegenstände ansehen:** Spieler können den Namen einer Ware anklicken, um ihren Gegenstandsbogen anzusehen. Unbekannte Eigenschaften unidentifizierter Gegenstände bleiben verborgen. Die Einstellung ist standardmäßig aktiviert.
- **Öffnungszeiten:** Wähle „Immer geöffnet“, „Geschlossen“ oder „Nach Öffnungszeiten“. Für feste Öffnungszeiten legst du Beginn, Ende und Ruhetage nach dem Kalender und der Uhrzeit der Welt fest. Außerhalb dieser Zeiten können Spieler den Laden nicht betreten. Laufende Einkäufe dürfen sie abschließen. Die Spielleitung kann den Laden jederzeit öffnen.
- **Beschreibung für die Spielleitung:** Zeigt die Ladenbeschreibung auch im eigenen Ladenfenster. Standardmäßig aktiviert.

**Preise**

- **Aufschlag %:** Aufschlag beim Verkauf an Spieler. 0 bedeutet Listenpreis, 20 bedeutet 20 % teurer. Negative Werte senken den Preis.
- **Ankauf %:** Anteil des Listenpreises, den der Händler für Gegenstände der Spieler zahlt. Standardmäßig 50, also die Hälfte.
- **Wertsachen zum Listenpreis:** Beute dieser Arten (Standard Edelsteine und Kunstgegenstände) wird zum vollen Listenpreis gekauft und verkauft.

**Geld & Bestand**

- **Kauft nichts an:** Spieler können dem Laden nichts verkaufen.
- **Unbegrenztes Geld:** Der Händler kann jeden Ankauf bezahlen, ohne dass sich seine Kasse verändert. Ist die Einstellung aus, werden Zahlungen mit seinem tatsächlichen Münzbestand verrechnet.
- **Kasse beim Auffüllen:** „Laden auffüllen“ setzt die Kasse auf diesen Betrag. Sind alle Felder leer oder 0, bleibt sie unverändert. Bei unbegrenztem Geld hat der Betrag keine Wirkung.

Unten im Dialog findest du außerdem **Vorlagen** und **Laden auffüllen**.

### Sortiment verwalten

Doppelklicke auf das Token des Händlers, um das Ladenfenster der Spielleitung zu öffnen. Über **Händler einrichten** oben rechts kommst du zurück zu den Einstellungen. Den NSC-Bogen öffnest du über das Menü im Fensterkopf.

Links steht das Sortiment. Je Gegenstand kannst du Folgendes einstellen:

- **Menge:** wie viele Stück vorrätig sind.
- **∞ (Unbegrenzt):** der Bestand geht nie aus.
- **Preis:** Ein positiver Betrag setzt einen Festpreis in GM. Bei einem leeren Feld oder 0 gilt der Listenpreis mit Aufschlag, der grau angezeigt wird.
- **Stück pro Preis** (hinter dem Stift): Anzahl der Stücke, für die der Preis gilt. Beispiel: 1000 bei einem Preis von 1 GM für 1000 Kugellager. Die Einstellung bleibt nach dem Kauf am Gegenstand erhalten.
- **Höchstbestand** (hinter dem Stift): Menge, bis zu der „Laden auffüllen“ fehlende Ware ergänzt. Höhere Bestände bleiben erhalten. Ohne Höchstbestand wird der Gegenstand nicht aufgefüllt.
- **Nur für kurze Zeit** (hinter dem Stift): Dauer des Angebots in Tagen und Stunden Spielzeit, ab jetzt gerechnet. Danach ist die Ware für Spieler verborgen und für dich als „abgelaufen“ markiert. Leer oder 0 bedeutet dauerhaft erhältlich.

**Laden auffüllen** in „Händler einrichten“ ergänzt fehlende Ware bis zum jeweiligen Höchstbestand und setzt die Kasse auf den festgelegten Betrag. Ausverkaufte Waren bleiben mit Menge 0 im Sortiment, damit du sie später auffüllen kannst. Spieler sehen sie erst wieder, wenn Bestand verfügbar ist.

Ziehe Gegenstände aus einem Kompendium, der Seitenleiste oder einem Bogen ins Sortiment. Dabei wird eine Kopie angelegt. Der Mülleimer löscht einen Gegenstand aus dem Sortiment.

### Dienstleistungen anbieten

Unter dem Sortiment legst du mit **Dienstleistung hinzufügen** zum Beispiel Übernachtungen, Mahlzeiten, Stallplätze oder Überfahrten an. Trage Name, Kategorie und Preis in GM ein. Ein Klick auf das Bild ändert es. Hinter dem Stift kannst du eine Beschreibung eintragen, die Spieler beim Darüberfahren mit der Maus sehen.

Dienstleistungen erzeugen keine Gegenstände im Inventar. Sie sind unbegrenzt verfügbar und können nicht zurückverkauft werden. Der Laden-Aufschlag gilt für sie nicht. Rabatt und Preisänderungen im Korb sind weiterhin möglich.

### Vorlagen verwenden

Öffne **Vorlagen** in „Händler einrichten“. Links findest du mitgelieferte Profile, etwa Krämer, Schmied, Gasthaus oder Stall, sowie deine eigenen Vorlagen. Die Profile enthalten passende Ladeneinstellungen, Bild, Beschreibung und ein Sortiment aus den dnd5e-Kompendien. Einige enthalten auch Dienstleistungen. Gegenstände haben einen Höchstbestand zum späteren Auffüllen.

Die Profile verwenden vorrangig die Kompendien deiner Regelversion (2014 oder 2024). Fehlende Gegenstände werden nach Möglichkeit aus der anderen Version ergänzt. Fehlende Beschreibungen gewöhnlicher Waffen von 2024 ergänzt das Modul um Regeltexte zu Übung und Meisterschaft; bei anderen Gegenständen nutzt es die Beschreibung aus der anderen Regelversion.

Wähle rechts in der Vorschau die gewünschten Waren, Mengen und Dienstleistungen. Danach entscheidest du:

- **Ladeneinstellungen übernehmen:** Übernimmt unter anderem Aufschlag, Ankaufspreise und Einstellungen zur Kasse.
- **Bild und Beschreibung übernehmen:** Übernimmt diese Angaben, sofern sie in der Vorlage vorhanden sind. Name und Öffnungszeiten des Ladens bleiben erhalten.
- **Hinzufügen** ergänzt das bestehende Sortiment. **Ersetzen** entfernt alle bisherigen Waren und Dienstleistungen und übernimmt anschließend deine Auswahl.

Erst **Anwenden** ändert den Laden. Mit **Diesen Laden als Vorlage speichern** sicherst du einen fertigen Laden für andere Händler. **Exportieren** speichert eigene Vorlagen als Datei; **Importieren** übernimmt sie in eine andere Welt. Gleichnamige eigene Vorlagen werden dabei ersetzt.

Eigene Vorlagen liegen im Kompendium **Pack & Ledger – Laden-Vorlagen** im Ordner „Pack & Ledger“ der Kompendium-Seitenleiste. Nur die Spielleitung sieht dieses Kompendium. Über **Kompendium öffnen** gelangst du dorthin. Jede Vorlage ist ein Ordner mit ihren Gegenständen, die du dort bearbeiten, ergänzen oder löschen kannst. Ein neuer Ordner mit Gegenständen wird ebenfalls als Vorlage erkannt. Ladeneinstellungen, Dienstleistungen, Bild und Beschreibung werden beim Speichern eines Ladens am Vorlagenordner hinterlegt.

### Kreaturen verkaufen (Spielleitung)

Ziehe den Akteur eines Tiers oder einer anderen Kreatur aus dem Akteursverzeichnis oder einem Kompendium ins Sortiment. Der Laden erhält einen Eintrag mit Name und Bild der Kreatur. Ziehst du denselben Akteur erneut hinein, steigt die verfügbare Menge. Spielercharaktere und den Händler selbst kannst du nicht hinzufügen.

Für Kreaturen gelten dieselben Einstellungen wie für Waren: Menge, unbegrenzter Bestand, Festpreis, Höchstbestand, Auffüllen, Angebote auf Zeit und Vorlagen. Pro Eintrag im Korb können höchstens 20 Kreaturen gekauft werden.

Für die folgenden englischen Akteursnamen sind Listenpreise hinterlegt. Bei anderen Namen musst du einen Festpreis setzen.

| Tier | Akteursname für die Preiserkennung | Listenpreis (GM) |
| --- | --- | ---: |
| Kamel | `Camel` | 50 |
| Zugpferd | `Draft Horse` | 50 |
| Elefant | `Elephant` | 200 |
| Mastiff | `Mastiff` | 25 |
| Esel | `Donkey` | 8 |
| Maultier | `Mule` | 8 |
| Pony | `Pony` | 30 |
| Reitpferd | `Riding Horse` | 75 |
| Schlachtross | `Warhorse` | 400 |

Das Stall-Profil enthält Reitpferd, Zugpferd, Pony, Maultier und Schlachtross.

Spieler finden die Angebote unter **Tiere & Kreaturen**. Ist **Spieler können Gegenstände ansehen** aktiviert, öffnet ein Klick den Kreaturenbogen zum Lesen. Eigene Kreaturen können Spieler nicht an einen Händler verkaufen.

Für jede gekaufte Kreatur entsteht ein eigener Akteur im Ordner des Käufercharakters. Ist der Charakter keinem Ordner zugeordnet, erscheint die Kreatur direkt im Akteursverzeichnis. Der kaufende Spieler erhält Besitzerrechte. Das Modul platziert ein verknüpftes, freundliches Token möglichst nahe beim Token des Käufers.

Fehlt ein Käufer-Token oder ist kein Platz frei, bleibt die Kreatur als Akteur erhalten. Käufer und Spielleitung bekommen einen Hinweis und können das Token später selbst platzieren. Scheitert das Geschäft, werden die dafür angelegten Akteure und Tokens wieder entfernt.

### Laden-Symbol am Token

Ein Münzsymbol oben rechts kennzeichnet Händler-Tokens. Es ist nur sichtbar, wenn auch das Token sichtbar ist. Bei Tokens mit geheimer Gesinnung bleibt das Symbol verborgen. Ist der Laden geschlossen, erscheint es grau und durchscheinend. Mit **Laden-Symbol an Händler-Tokens** in den Moduleinstellungen schaltest du die Anzeige aus.

### Einkaufen (Spieler)

Doppelklicke auf das Token des Händlers (dafür brauchst du keine Rechte am NSC), oder visiere den Händler an und nutze die Schaltfläche *Handeln*. Es gilt dieselbe Reichweite wie beim Handel, und eine Spielleitung muss online sein.

Oben stehen Bild, Name, Beschreibung und Öffnungszeiten des Ladens. Links findest du das Warenangebot mit einer Suche, in der Mitte deine eigenen Gegenstände zum Verkaufen und rechts den Korb mit den Summen. Zeitlich begrenzte Angebote stehen unter **Nur für kurze Zeit** mit ihrer Restzeit.

Lege Waren, Dienstleistungen oder eigene Verkaufsangebote in den Korb. Die Menge kannst du dort ändern. Passt die Spielleitung einen Preis an, erscheint der bisherige Preis durchgestrichen daneben.

Ein Händler bedient immer nur einen Kunden. Kauft gerade jemand anderes ein, schaust du zu: Du siehst das Sortiment und seinen Korb live, kannst aber nichts ändern. Ist der Händler wieder frei, bekommst du Bescheid.

Bist du mit dem Korb einverstanden, klicke auf **Einverstanden**. Sobald auch die Spielleitung zustimmt, wird das Geschäft abgeschlossen. Jede Änderung am Korb setzt beide Zustimmungen zurück.

[![Ladenfenster eines Spielers mit Warenangebot, eigenem Inventar und Korb](images/shop-player.png)](images/shop-player.png)

*Links das Warenangebot, in der Mitte die eigenen Gegenstände zum Verkaufen, rechts der Korb mit Gesamtsumme und Schaltfläche zum Bestätigen. Abgelehnte Verkäufe sind durchgestrichen. Eine Warnung zeigt, wenn das Geld nicht reicht. Die Aufnahme zeigt die englische Oberfläche.*

### Mitbestimmen (Spielleitung)

Sobald ein Spieler den Laden betritt, öffnet sich bei dir das Ladenfenster des Händlers. Rechts siehst du seinen Korb und alle Änderungen sofort. Du kannst:

- den **Preis** jeder Position ändern (ein leeres Feld verwendet den vorgeschlagenen Händlerpreis; bei Mengenpreisen gilt er für die angegebene Stückzahl),
- Verkäufe **annehmen** oder ablehnen,
- einen **Rabatt** auf die Einkäufe in Prozent geben,
- Positionen aus dem Korb nehmen.

Der Spieler sieht deine Änderungen sofort. Mit **Einverstanden** bestätigst du das Geschäft; mit **Wegschicken** beendest du den Einkauf des Spielers. Wenn du nur dein Fenster schließt, kann der Spieler weiter auswählen. Über **Läden** unter der Spielerliste öffnest du das Fenster erneut. Es öffnet sich auch automatisch, sobald der Spieler zustimmt.

[![Ladenfenster der Spielleitung mit Sortiment, Kundenkorb, Preisen und Geldübersicht](images/shop-gm.png)](images/shop-gm.png)

*Links das Sortiment, rechts der Kundenkorb mit Einkäufen, Verkäufen und Gesamtsumme. Die Spielleitung kann Preise und Rabatt ändern sowie Verkäufe annehmen oder ablehnen. Eine Warnung zeigt, wenn das Geld nicht reicht. Die Aufnahme zeigt die englische Oberfläche.*

### Das Geschäft

Gegenstände und Münzen werden getauscht, mit Wechselgeld. Ein Händler mit begrenztem Geldbeutel zahlt aus diesem und nimmt Einnahmen dort hinein. Das Geschäft erscheint im Münzprotokoll, im Aktivitätsprotokoll und als Chatkarte.

- Was nicht mehr ins Inventar des Käufers passt, landet bei aktivierten Haufen neben seinem Token.
- Gegenstände ohne Preis lassen sich nicht kaufen, außer sie haben einen Festpreis.
- Behälter mit Inhalt lassen sich nicht verkaufen.
- Gekaufte Gegenstände übernehmen „Unbegrenzt“ nie.

## Zugehörige Einstellungen

Zu ändern in den Moduleinstellungen (Spieleinstellungen → Einstellungen konfigurieren → Pack & Ledger).

| Einstellung | Standard | Beschreibung |
| --- | --- | --- |
| **Handel zwischen Charakteren** | An | Fügt unter der Spielerliste die Schaltfläche „Handeln“ hinzu. Beide Seiten bieten im gemeinsamen Fenster Gegenstände und Münzen an. Sobald beide zustimmen, wird getauscht. Für NSC ohne Spieler handelt die Spielleitung. |
| **Reichweite für Handel (Felder)** | 1 Felder | Wie weit die Tokens der Handelspartner höchstens voneinander entfernt sein dürfen. 1 = angrenzend. 0 = keine Grenze. Gilt nicht, wenn auf beiden Seiten die Spielleitung handelt. |
| **Laden-Symbol an Händler-Tokens** | An | Zeigt ein Münzsymbol oben rechts an sichtbaren Händler-Tokens. Bei geschlossenem Laden ist es grau und durchscheinend. Bei Tokens mit geheimer Gesinnung bleibt es verborgen. |
