🇬🇧 [English version](Coins-and-Invoices)

Das **Münz-Protokoll** erfasst manuelle Münzänderungen und Münzbewegungen durch Gegenstandshaufen, Handel und Rechnungen. Es speichert Zeitpunkt, verantwortlichen Benutzer, Betrag sowie Bestand vor und nach der Änderung, sofern beim jeweiligen Vorgang vorhanden.

Die automatische Überwachung manueller Änderungen bezieht sich auf Akteure aus der Akteur-Seitenleiste, die mindestens einem Spieler gehören. Die separaten Charakterdaten nicht verknüpfter Tokens werden dabei nicht automatisch überwacht. Änderungen durch die Spielleitung lassen sich von dieser Überwachung ausnehmen.

- Viele Änderungen in kurzer Zeit können als auffällig markiert werden.
- Nach einer Münzänderung durch einen Spieler kann die Spielleitung eine Begründung ergänzen.
- Das Fenster des Münz-Protokolls zeigt gespeicherte Änderungen und Rechnungsvorgänge als Tabelle für einen einzelnen Tag oder alle Tage. Es bietet Filter, Suche und eine Detailansicht. Einträge lassen sich löschen; die angezeigte Liste kann als CSV heruntergeladen oder als JSON in die Zwischenablage kopiert werden.

Reicht in den **Münzfeldern im Charakterbogen** der Bestand einer Münzart nicht aus, kann das Modul andere Münzen verwenden und Wechselgeld berechnen. Dafür müssen das automatische Umwechseln aktiviert und insgesamt genügend Münzen vorhanden sein.

Beispiel: Ein Charakter besitzt zwei Goldmünzen und keine Silbermünzen. Die Eingabe `-5` im Silberfeld zieht fünf Silbermünzen ab. Übrig bleiben eine Goldmünze und fünf Silbermünzen. Die Spielleitung kann erlauben, dass Wechselgeld auch in Platin und Elektrum ausgegeben wird.

**Rechnungen** sendet die Spielleitung über die Token-Steuerung oder den Kopfbereich eines Akteurbogens an Akteure mit Spielerbesitz. Dabei sind bis zu fünf gleichzeitige Entwürfe pro Spielleitung möglich. Preise können etwa als `5 gp 2 sp` oder `3 Gold 4 Silber` eingegeben werden; Vorlagen lassen sich nach Kategorien verwalten. Zum Senden muss ein Spieler mit Besitzerrechten angemeldet sein und der Münzbestand zur Bezahlung ausreichen.

Der empfangende Spieler kann die Rechnung bezahlen oder ablehnen. Beim Bezahlen prüft das Modul den aktuellen Münzbestand erneut, berechnet das Wechselgeld und stellt eine private Quittung im Chat für die Besitzer des Akteurs und die Spielleitung aus.

![Münzen und Rechnungen](images/coins-invoices.png)

## Sparziele der Gruppenkasse

Für jeden Zweck der Gruppenkasse kannst du unter **Zweck bearbeiten** ein Sparziel in Goldstücken eintragen. Ein Fortschrittsbalken zeigt, wie viel bereits reserviert ist. Sobald die Gruppe das Ziel erreicht, erscheint eine Chatnachricht.

Ein leeres Zielfeld oder 0 entfernt das Sparziel. Senkst du ein bestehendes Ziel, wird dadurch keine Erfolgsmeldung ausgelöst.

## Zugehörige Einstellungen

Zu ändern in den Moduleinstellungen (Spieleinstellungen → Einstellungen konfigurieren → Pack & Ledger).

| Einstellung | Standard | Beschreibung |
| --- | --- | --- |
| **Münzänderungen protokollieren** | An | Schreibt jede Münzänderung an einem Spielercharakter ins Münz-Protokoll: wer, wann, wie viel, vorher und nachher. Auch Münzen aus Gegenstandshaufen, aus dem Handel und aus Rechnungen werden erfasst. |
| **Auch Änderungen der Spielleitung** | An | Protokolliert auch, wenn die Spielleitung Münzen ändert. Aus: nur Änderungen durch Spieler. |
| **Nach Grund fragen** | An | Fragt die Spielleitung nach einer Münzänderung durch einen Spieler nach einer Begründung, z. B. Belohnung oder Korrektur. Die Antwort wird im Protokoll gespeichert. |
| **Anzahl für Auffälligkeitswarnung** | 3 Änderungen | So viele Änderungen eines Spielers am selben Charakter in kurzer Zeit werden als auffällig markiert (Warnung im Protokoll). 0 = nie. |
| **Zeitraum für Auffälligkeitswarnung** | 1 s | Zeitraum in Sekunden, in dem die Änderungen eines Spielers am selben Charakter gezählt werden. |
| **Rechnen mit Münzarten** | An | Erlaubt in den Münzfeldern Berechnungen mit anderen Münzarten, z. B. „-50 kupfer“ im Goldfeld. Eingaben wie „+10“ oder „-5“ für die Münzart des Feldes unterstützt dnd5e bereits. |
| **Automatisch wechseln** | An | Reicht eine Münzart nicht aus, verwendet das Modul andere Münzen und berechnet Wechselgeld. Der Gesamtwert muss zur Bezahlung ausreichen. Beispiel: 2 Goldmünzen und „-5“ im Silberfeld ergeben 1 Goldmünze und 5 Silbermünzen. |
| **Wechselgeld in Platin** | Aus | Erlaubt Platinmünzen als Wechselgeld in Münzfeldern und Rechnungen. Ist die Option aus, wird kein Platin als Wechselgeld ausgegeben. |
| **Wechselgeld in Elektrum** | Aus | Beim Wechseln darf Elektrum herauskommen. |
| **Rechnungen** | An | Die Spielleitung kann Rechnungen an Spielercharaktere senden. Die Schaltfläche dafür befindet sich in der Token-Steuerung und im Kopfbereich des Charakterbogens. Der Spieler kann bezahlen oder ablehnen. |
| **Gruppenkasse** | Mit eigener Schaltfläche am Münzhaufen | Reserviert Münzen für gemeinsame Zwecke wie „Allgemein“ oder „Boot“. Die Münzen bleiben im Geldbeutel des Charakters. Im Charakterbogen und im Reiter „Gruppenkasse“ des Gruppen-Inventars kannst du sie reservieren, freigeben oder aufteilen. Vor dem Ausgeben reservierter Münzen erscheint eine Warnung. „Mit eigener Schaltfläche“ fügt am Münzhaufen eine zusätzliche Schaltfläche hinzu, die Münzen für „Allgemein“ reserviert. „Immer“ reserviert alle Münzen, die ein Gruppencharakter aus einem Haufen nimmt. „Aus“ deaktiviert die Gruppenkasse und ihre Warnungen. |
