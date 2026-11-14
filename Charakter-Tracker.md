🇬🇧 [English version](Character-Tracker)

Der Charakter-Tracker protokolliert Änderungen an den gespeicherten Daten von Spielercharakteren mit den Werten vor und nach der Änderung. Erfasst werden unter anderem Trefferpunkte, Zauberplätze, Ressourcen, Inventar, Gegenstandsnutzungen und Konzentration. Änderungen in kurzer Folge werden zusammengefasst. Standardmäßig werden alle Charaktere mit Spielerbesitz verfolgt, einschließlich nicht verknüpfter Tokens; wahlweise nur die den Spielern zugewiesenen Charaktere.

Änderungen durch die Spielleitung und vertrauliche Felder wie die Biografie werden standardmäßig ausgelassen. Beides lässt sich einstellen. Münzänderungen stehen im separaten Münz-Protokoll.

**Zauber:** Erkennt das Modul anhand einer dnd5e-Anwendungskarte den Verbrauch eines Zauberplatzes, ergänzt es den gewirkten Zauber im Protokoll. Unter „Zauberplätze Grad 3: 3 → 2“ steht beispielsweise „gewirkt: Feuerball (Grad 3)“. Erkennt es eine Anwendung, die einen Zauberplatz benötigt, ohne dass einer verbraucht wurde, erscheint eine Warnung. Manuell geänderte Zauberplätze lassen sich so keinem Zauber zuordnen. Beim Bewegen des Mauszeigers über einen Zauberlink erscheint eine Vorschau; ein Klick öffnet den Zauber.

**Snapshots** sind gespeicherte Momentaufnahmen eines Charakters. Die Spielleitung öffnet das Snapshot-Fenster über *Charakter-Snapshot* im Kopfbereich des Charakterbogens und erstellt dort eine Aufnahme. Mit *Alle Charaktere speichern* im Protokoll-Fenster werden Momentaufnahmen aller verfolgten Charaktere erstellt. Vorhandene Snapshots werden dabei ersetzt.

Das Snapshot-Fenster vergleicht den gespeicherten Stand mit dem aktuellen Stand. Die Spielleitung kann einzelne Unterschiede oder alle angezeigten Unterschiede auf den gespeicherten Stand zurücksetzen. Dazu gehört auch das Wiederherstellen gelöschter bzw. Entfernen neu hinzugefügter Gegenstände. Der Münzbestand des Charakters und in den Einstellungen vom Vergleich ausgeschlossene Felder werden dabei nicht zurückgesetzt.

![Charakter-Tracker](images/character-tracker.png)

## Zugehörige Einstellungen

Zu ändern in den Moduleinstellungen (Spieleinstellungen → Einstellungen konfigurieren → Pack & Ledger).

| Einstellung | Standard | Beschreibung |
| --- | --- | --- |
| **Charaktere verfolgen** | An | Schreibt Änderungen an den gespeicherten Daten der Spielercharaktere (Trefferpunkte, Zauberplätze, Ressourcen, Inventar, Gegenstandsnutzungen …) mit Wert vorher und nachher ins Protokoll (Filter „Charaktere“). Münzen stehen im Münz-Protokoll. |
| **Änderungen der Spielleitung ausblenden** | An | Änderungen von Spielleitern und Assistenten nicht protokollieren. |
| **Alle Charaktere der Spieler verfolgen** | An | Alle Charaktere, die einem Spieler gehören. Aus: nur die zugewiesenen Spielercharaktere. Nicht verknüpfte Tokens zählen als eigene Charaktere. |
| **Konzentration erfassen** | An | Konzentrationseffekte protokollieren und beim Snapshot-Vergleich berücksichtigen. |
| **Zauber erfassen** | An | Ergänzt im Protokoll den Zauber, für den ein Zauberplatz verbraucht wurde. Erkennt das Modul einen Zauber, der einen Zauberplatz benötigt, ohne dass einer verbraucht wurde, protokolliert es eine Warnung. |
| **Vertrauliche Felder erfassen** | Aus | Auch die vertraulichen Felder protokollieren und wiederherstellen. Sie können persönliche Texte enthalten. |
| **Vertrauliche Felder** | `system.details.biography, system.details.trait, system.details.ideal, system.details.bond, system.details.flaw, system.details.appearance` | Durch Komma getrennte Feldpfade, z. B. system.details.biography. Diese Felder und ihre Unterfelder werden ausgelassen, solange „Vertrauliche Felder erfassen“ ausgeschaltet ist. |
