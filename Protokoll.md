🇬🇧 [English version](Log)

Das Modul speichert seine Protokolle im Welt-Kompendium **Pack & Ledger – Logs**, das nur die Spielleitung öffnen kann. Dazu gehören Aktivitäten wie Aufheben und Verstauen, zerrissene Behälter, Handel, Entdeckungen, geöffnete Truhen und Mahlzeiten. Auch Charakteränderungen sowie Warnungen und Fehler des Moduls werden dort festgehalten.

Neue Protokolleinträge werden von der angemeldeten Spielleitung gespeichert. Für Aktivitäten und Charakteränderungen muss *Protokoll schreiben* aktiviert sein; die Münzüberwachung hat einen eigenen Schalter.

- **Protokoll-Tab:** Ein eigener Reiter in der Seitenleiste zeigt der Spielleitung bis zu 300 Einträge aus den letzten 24 Stunden als Karten. Die Ansicht aktualisiert sich automatisch und lässt sich nach Aktivitäten, Münzen und Charakteren filtern. Zauberwarnungen sind ebenfalls sichtbar; technische Warnungen und Fehler stehen im Protokoll-Fenster. Ein Punkt weist auf neue Einträge hin.
- **Protokoll-Fenster:** Zeigt Aktivitäten, Charakteränderungen sowie technische Meldungen für einen einzelnen Tag oder alle Tage. Es bietet eine Suche sowie Filter nach Meldungsart, Benutzer und Charakter. Einzelne Einträge oder ganze Tage lassen sich löschen. Die geladenen Einträge können als Textdatei heruntergeladen werden; die aktuell gefilterten Einträge lassen sich als CSV exportieren. Münzbewegungen werden im eigenen Münz-Protokoll angezeigt.
- **Aufbewahrung:** Ältere Einträge können nach einer einstellbaren Anzahl von Tagen automatisch gelöscht werden.

![Protokoll](images/log.png)

## Zugehörige Einstellungen

Zu ändern in den Moduleinstellungen (Spieleinstellungen → Einstellungen konfigurieren → Pack & Ledger).

| Einstellung | Standard | Beschreibung |
| --- | --- | --- |
| **Protokoll schreiben** | An | Speichert Aktivitäten, Charakteränderungen sowie Warnungen und Fehler im Kompendium „Pack & Ledger – Logs“. Nur die Spielleitung kann es öffnen und die Einträge im Protokoll-Fenster lesen. Neue Einträge werden nur bei angemeldeter Spielleitung gespeichert. Technische Warnungen auf Spielerseite werden an sie weitergeleitet. |
| **Aufbewahrungsdauer der Protokolle (Tage)** | 0 | Löscht ältere Einträge aus dem Aktivitäts- und Münz-Protokoll, sobald sich die Spielleitung anmeldet. Der Wert legt das Höchstalter in Tagen fest. 0 = alle Einträge behalten. |
