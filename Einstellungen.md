🇬🇧 [English version](Settings)

Die Spielleitung verwaltet alle Moduleinstellungen in einem gemeinsamen Fenster mit thematischen Reitern. Spieler haben keine eigenen Moduleinstellungen. Benachrichtigungen lassen sich auf wichtige Meldungen beschränken.

Es öffnet sich unter **Spieleinstellungen → Einstellungen konfigurieren → Pack & Ledger**. Namensmuster sind reguläre Ausdrücke (Groß- und Kleinschreibung egal); im Reiter *Erkennung* lassen sie sich an einem Gegenstandsnamen testen.

![Einstellungen](images/settings.png)

## Allgemein

Ausnahmen für die Spielleitung, Benachrichtigungen und das Protokoll.

| Einstellung | Standard | Beschreibung |
| --- | --- | --- |
| **Spielleitung ausnehmen** | Aus | Die Spielleitung darf alle Begrenzungen ignorieren. |
| **Benachrichtigungen** | Nur wichtige | Nur wichtige: Warnungen (z. B. bei Platzmangel oder zu großer Entfernung) sowie abgelehnte und abgebrochene Handelsanfragen. Alle: zusätzlich Meldungen zum Aufheben, automatischen Verstauen, Aufräumen, zu abgeschlossenen Handelsvorgängen und neuen Protokolleinträgen. Gilt für alle Spieler und die Spielleitung. |
| **Protokoll schreiben** | An | Speichert Aktivitäten, Charakteränderungen sowie Warnungen und Fehler im Kompendium „Pack & Ledger – Logs“. Nur die Spielleitung kann es öffnen und die Einträge im Protokoll-Fenster lesen. Neue Einträge werden nur bei angemeldeter Spielleitung gespeichert. Technische Warnungen auf Spielerseite werden an sie weitergeleitet. |
| **Aufbewahrungsdauer der Protokolle (Tage)** | 0 | Löscht ältere Einträge aus dem Aktivitäts- und Münz-Protokoll, sobald sich die Spielleitung anmeldet. Der Wert legt das Höchstalter in Tagen fest. 0 = alle Einträge behalten. |

## Behälter

Wie viel in Rucksäcke, Taschen und andere Behälter passt und was beim Überfüllen passiert.

| Einstellung | Standard | Beschreibung |
| --- | --- | --- |
| **Kapazitätsgrenzen von Behältern durchsetzen** | An | Verhindert das Verstauen, wenn dadurch die Gewichts- oder Stückzahlgrenze eines Behälters überschritten würde. Das gilt auch für übergeordnete Behälter. Die Regeln für Wasserschläuche und Munitionsbehälter gelten unabhängig von dieser Einstellung. |
| **Bei Überfüllung** | Blockieren | „Blockieren“ lehnt das Einlagern ab. „Überfüllen mit Reißrisiko“ erlaubt es mit einer Warnung. Bei jedem Einlagern in einen überfüllten Behälter kann dieser reißen; der gesamte Inhalt wird dann um das Token herum auf der Karte verstreut. |
| **Maximale Überfüllung (%)** | 0 % | Legt fest, um wie viel Prozent die Kapazität höchstens überschritten werden darf. Diese Grenze gilt auch bei „Überfüllen mit Reißrisiko“. 0 = keine Grenze. |
| **Reißrisiko-Faktor** | 1 × | Reißwahrscheinlichkeit in % = Überfüllung in % × Faktor. Bei Faktor 1 reißt ein um 25 % überfüllter Behälter mit 25 % Wahrscheinlichkeit, ab 100 % Überfüllung immer. |
| **Munitionsbehälter nehmen nur ihre Munition auf** | An | Ein Köcher fasst nur Pfeile (bis zu 20), ein Armbrustbolzenkasten nur Bolzen (bis zu 20). Ehlonnas Köcher bietet gleichzeitig Platz für 60 Pfeile, Bolzen oder ähnliche Munition, 18 Wurfspeere oder ähnliche Gegenstände und 6 Langwaffen, etwa Bögen, Speere oder Kampfstäbe. Sein Inhalt zählt nicht zum Gewicht. Pfeile und Armbrustbolzen müssen in einem dieser passenden Behälter verstaut werden. Auch die zusätzlichen Munitionsbehälter des Moduls nehmen nur die jeweils vorgesehene Munition auf; ihre Verwendung ist optional. Alle Munitionsbehälter werden am Körper getragen, können nicht in anderen Behältern verstaut und nicht überfüllt werden. Daher reißen sie nicht. |
| **Munition nach dem Kampf einsammeln** | An | Zählt die gewählten Munitionsarten im Kampf. Nach Kampfende entscheidet die Spielleitung per Chatkarte über die Rückgabe. Nur die Spielleitung sieht diese Karte. |
| **Wie viel Munition zurückkommt** | Hälfte | Berechnet die Rückgabe je Stapel: „Hälfte“ rundet ab (7 Pfeile → 3 zurück); „Würfeln“ bestimmt die Menge per Wurf (7 Pfeile → 1W7). Die beim Kampfende gewählte Methode gilt für die gesamte Karte. |
| **Einzusammelnde Munition** | Pfeile, Armbrustbolzen | Nur diese Munitionsarten werden gezählt und eingesammelt. |

## Plätze am Körper

Was direkt am Körper getragen werden darf. Alles andere muss in einen Behälter.

| Einstellung | Standard | Beschreibung |
| --- | --- | --- |
| **Plätze am Körper begrenzen** | An | Begrenzt, welche und wie viele Gegenstände direkt im Inventar (außerhalb von Behältern) getragen werden dürfen. Alles andere muss in Behältern verstaut werden. |
| **Platzbegrenzung gilt für** | Nur Spielercharaktere | Welche Akteurtypen von der Platzbegrenzung betroffen sind. |
| **Automatisch verstauen** | An | Verstaut neu hinzugefügte Gegenstände ohne passenden Platz am Körper automatisch im ersten geeigneten Behälter mit ausreichend Platz. Ist kein solcher Behälter vorhanden, wird das Hinzufügen abgelehnt. Neue Behälter selbst werden nicht automatisch verstaut. |
| **Max. Waffen am Körper** | 3 | Anzahl der Waffen, die direkt getragen werden dürfen. Jede Waffe zählt einzeln, auch im Stapel (5 Langschwerter sind 5 Waffen). Ausnahme Dolche: Zwei Dolche teilen sich einen Platz (1 bis 2 Dolche belegen 1 Platz, 3 bis 4 belegen 2). |
| **Max. Schilde am Körper** | 1 | Ausrüstung vom Typ „Schild“. |
| **Max. Rüstungen am Körper** | 1 | Ausrüstung vom Typ leichte, mittlere oder schwere Rüstung. |
| **Max. Kleidung am Körper** | 2 | Ausrüstung vom Typ „Kleidung“. |
| **Max. Werkzeuge am Körper** | 2 | Gegenstände vom Typ „Werkzeug“ (Diebeswerkzeug, Handwerkszeug, Instrumente …). |
| **Max. Rucksäcke am Körper** | 2 | Alle Behälter, die nicht als Krug erkannt werden. |
| **Max. Krüge am Körper** | 1 | Behälter, deren Name dem Krug-Muster entspricht. |
| **Max. Kleingegenstände am Körper** | 5 | Kleine Gegenstände wie Ringe, Zauberfokusse, heilige Symbole, Tränke und Heilerausrüstung. |
| **Gewichtsgrenze für Kleingegenstände (lb)** | 5 lb | Nur Gegenstände, die pro Stück weniger als diesen Wert wiegen, zählen als Kleingegenstände. Gegenstände ab diesem Gewicht müssen verstaut werden. 0 = keine Grenze. |

## Erkennung

Wie das Modul Gegenstände den Plätzen am Körper zuordnet.

| Einstellung | Standard | Beschreibung |
| --- | --- | --- |
| **Kleingegenstände: Ausrüstungstypen** | `trinket, ring, rod, wand` | Ausrüstungstypen, die als Kleingegenstände zählen. Gib die dnd5e-Schlüssel durch Komma getrennt ein. Standard: trinket, ring, rod, wand. Dazu gehören Zauberfokusse wie Kristalle, Kugeln, Ruten und Zauberstäbe. |
| **Kleingegenstände: Verbrauchsguttypen** | `potion, trinket` | Verbrauchsguttypen, die als Kleingegenstände zählen. Gib die dnd5e-Schlüssel durch Komma getrennt ein. Standard: potion, trinket. Damit zählen Tränke und Heilerausrüstung als Kleingegenstände. |
| **Frei: Namensmuster (Regex)** | `unarmed\|waffenlos\|unbewaffnet` | Gegenstände, deren Name auf diesen regulären Ausdruck passt, belegen keinen Platz und müssen nicht verstaut werden. Natürliche Waffen (Typ „natürlich“, z. B. Waffenloser Schlag, Klauen, Biss) sind immer frei. |
| **Kleidung: Namensmuster (Regex)** | `\brobe\b\|\bgewand\|kleidung\|clothes\|costume\|kostüm\|vestments` | Gegenstände mit einem Namen, der zu diesem regulären Ausdruck passt, zählen als Kleidung. So werden z. B. Roben und Gewänder auch dann als Kleidung erkannt, wenn sie als Verbrauchsgut vom Typ „trinket“ importiert wurden. |
| **Krug-Muster (Regex)** | `krug\|jug\|flask\|flasche\|waterskin\|wasserschlauch\|bottle\|vial\|phiole` | Behälter, deren Name zu diesem regulären Ausdruck passt, zählen als Krug statt als Rucksack. Für einzelne Gegenstände lässt sich die Zuordnung über Rechtsklick → „Inventarplatz festlegen“ ändern. |
| **Kleingegenstände: Namensmuster (Regex)** | `ring\|focus\|fokus\|holy symbol\|heiliges symbol\|healer\|heiler\|potion\|trank` | Gegenstände mit einem Namen, der zu diesem regulären Ausdruck passt, zählen auch unabhängig von ihrem Typ als Kleingegenstände, z. B. heilige Symbole, arkane Fokusse und Heilerausrüstung. |

## Karte & Handel

Gegenstandshaufen auf der Karte und der Handel zwischen Charakteren.

| Einstellung | Standard | Beschreibung |
| --- | --- | --- |
| **Gegenstände auf der Karte ablegen** | An | Gegenstände, die aus einem Bogen auf die Karte gezogen werden, landen als Haufen am Boden. Haufen lassen sich per Doppelklick öffnen. |
| **Reichweite für Haufen (Felder)** | 1 Felder | Wie weit ein Token höchstens von einem Haufen entfernt sein darf, um ihn zu öffnen, daraus zu nehmen oder etwas abzulegen. 1 = angrenzend. 0 = keine Grenze. Gilt nicht für die Spielleitung. |
| **Leere Haufen entfernen** | An | Entfernt einen Haufen von der Karte, sobald der letzte Gegenstand genommen wurde. |
| **Tränke und Schriftrollen tarnen** | An | Tränke und Schriftrollen, die die Spielleitung aus der Seitenleiste oder einem Kompendium in einen Haufen legt, erscheinen den Spielern als „Unbekannter Trank“ bzw. „Unbekannte Schriftrolle“, bis die Spielleitung sie identifiziert. Was Spieler aus ihrem Inventar ablegen, bleibt, wie es ist. |
| **Passive Wahrnehmung entdeckt Haufen** | An | Bewegt sich ein Spielercharakter in Reichweite eines versteckten Haufens und erreicht seine passive Wahrnehmung den SG, wird der Haufen automatisch sichtbar. Aktive Wahrnehmungswürfe funktionieren immer. |
| **Reichweite zum Entdecken (Felder)** | 6 Felder | Wie nah ein Charakter einem versteckten Haufen sein muss, um ihn zu entdecken. 0 = keine Grenze. |
| **Standard-SG zum Entdecken** | 15 SG | Wahrnehmungs-SG für versteckte Haufen, bei denen im Haufen-Fenster kein eigener SG eingetragen ist. |
| **Standard-SG für Schlösser** | 15 SG | SG der Probe mit Diebeswerkzeug für Truhen, bei denen im Haufen-Fenster kein eigener SG eingetragen ist. |
| **Handel zwischen Charakteren** | An | Fügt unter der Spielerliste die Schaltfläche „Handeln“ hinzu. Beide Seiten bieten im gemeinsamen Fenster Gegenstände und Münzen an. Sobald beide zustimmen, wird getauscht. Für NSC ohne Spieler handelt die Spielleitung. |
| **Reichweite für Handel (Felder)** | 1 Felder | Wie weit die Tokens der Handelspartner höchstens voneinander entfernt sein dürfen. 1 = angrenzend. 0 = keine Grenze. Gilt nicht, wenn auf beiden Seiten die Spielleitung handelt. |
| **Laden-Symbol an Händler-Tokens** | An | Zeigt ein Münzsymbol oben rechts an sichtbaren Händler-Tokens. Bei geschlossenem Laden ist es grau und durchscheinend. Bei Tokens mit geheimer Gesinnung bleibt es verborgen. |

## Münzen

Protokoll der Münzänderungen, Rechnen in den Münzfeldern und Rechnungen an die Spieler.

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

## Charaktere

Änderungen an den Spielercharakteren verfolgen, Snapshots speichern und wiederherstellen.

| Einstellung | Standard | Beschreibung |
| --- | --- | --- |
| **Charaktere verfolgen** | An | Schreibt Änderungen an den gespeicherten Daten der Spielercharaktere (Trefferpunkte, Zauberplätze, Ressourcen, Inventar, Gegenstandsnutzungen …) mit Wert vorher und nachher ins Protokoll (Filter „Charaktere“). Münzen stehen im Münz-Protokoll. |
| **Änderungen der Spielleitung ausblenden** | An | Änderungen von Spielleitern und Assistenten nicht protokollieren. |
| **Alle Charaktere der Spieler verfolgen** | An | Alle Charaktere, die einem Spieler gehören. Aus: nur die zugewiesenen Spielercharaktere. Nicht verknüpfte Tokens zählen als eigene Charaktere. |
| **Konzentration erfassen** | An | Konzentrationseffekte protokollieren und beim Snapshot-Vergleich berücksichtigen. |
| **Zauber erfassen** | An | Ergänzt im Protokoll den Zauber, für den ein Zauberplatz verbraucht wurde. Erkennt das Modul einen Zauber, der einen Zauberplatz benötigt, ohne dass einer verbraucht wurde, protokolliert es eine Warnung. |
| **Vertrauliche Felder erfassen** | Aus | Auch die vertraulichen Felder protokollieren und wiederherstellen. Sie können persönliche Texte enthalten. |
| **Vertrauliche Felder** | `system.details.biography, system.details.trait, system.details.ideal, system.details.bond, system.details.flaw, system.details.appearance` | Durch Komma getrennte Feldpfade, z. B. system.details.biography. Diese Felder und ihre Unterfelder werden ausgelassen, solange „Vertrauliche Felder erfassen“ ausgeschaltet ist. |

## Körpergewicht

Das eigene Körpergewicht anteilig in die Traglast einrechnen.

| Einstellung | Standard | Beschreibung |
| --- | --- | --- |
| **Körpergewicht in die Traglast einrechnen** | Aus | Rechnet einen Anteil des Körpergewichts als getragene Last an. Dadurch wird die Belastungsgrenze früher erreicht. Grundlage ist das Feld „Gewicht“ in der Biografie, z. B. „180 lb“ oder „82 kg“. |
| **Anteil des Körpergewichts (%)** | 25 % | Prozentsatz des Körpergewichts, der auf die getragene Last angerechnet wird. Bei 25 % und 180 lb Körpergewicht zählen 45 lb als getragen. |

## Vorrat

Nahrung und Wasser der Gruppe, mitgeführte Lager und Verpflegung bei langen Rasten.

| Einstellung | Standard | Beschreibung |
| --- | --- | --- |
| **Gruppenvorrat** | An | Zeigt Nahrung und Wasser der Gruppe im Gruppen-Inventar. Du öffnest es über die Token-Steuerung. Bei langen Rasten können Charaktere diese Vorräte nutzen. |
| **Bei der Rast automatisch nehmen** | An | Gilt, wenn ein Spieler selbst eine lange Rast beginnt: Was fehlt, wird ohne Nachfrage aus dem Gruppenvorrat genommen. Aus: Der Spieler wählt in einem Dialog. Bei einer ausgerufenen Rast teilt die Gruppe die Mahlzeiten gemeinsam ein. |
| **Nahrung pro Tag** | 1 | Rationen, die ein Charakter am Tag braucht. |
| **Wasser pro Tag** | 4 Pints | Pints Wasser, die ein Charakter am Tag braucht (ein Wasserschlauch fasst 4). |
| **Nahrung (Name)** | `^(rations?\|ration \(1 day\)\|tagesration\|ration\|proviant\|reiseproviant)\b` | Gegenstände, deren Name auf diesen regulären Ausdruck passt, zählen als Nahrung. |
| **Wasser (Name)** | `^(waterskin\|water \(pint\)\|wasserschlauch\|wasser)\b` | Gegenstände, deren Name auf diesen regulären Ausdruck passt, zählen als Wasser. |
| **Rast-System verwenden** | An | Die Spielleitung ruft Rasten über die Schaltfläche unter der Spielerliste aus. Bei langen Rasten nutzen die Charaktere Nahrung und Wasser aus dem Gruppenvorrat. |
| **Nur die Spielleitung startet Rasten** | An | Spieler können nicht von sich aus rasten. Ausgerufene Rasten und Rast-Anfragen von dnd5e funktionieren weiterhin. |
| **Zeit vergehen lassen** | An | Vorgabe beim Ausrufen einer Rast: Die Uhr läuft um die Dauer der Rast weiter (je nach Rast-Variante von dnd5e). |
| **Mahlzeiten automatisch vorschlagen** | Aus | Bei einer ausgerufenen langen Rast schlägt das Modul gleich eine Verteilung von Nahrung und Wasser vor. Aus: Die Spieler teilen selbst ein; die Spielleitung kann bei Bedarf einen Vorschlag machen lassen. |
| **Externe Nahrungsquelle** | Keine | Anteil des täglichen Nahrungsbedarfs, den eine externe Quelle deckt, wenn sie beim Ausrufen der Rast aktiviert ist. Dabei werden keine Gegenstände verbraucht. |
| **Externe Wasserquelle** | Keine | Anteil des täglichen Wasserbedarfs, den eine externe Quelle deckt, wenn sie beim Ausrufen der Rast aktiviert ist. Dabei werden keine Gegenstände verbraucht. |
| **Erschöpfung durch Hunger und Durst** | An | Berücksichtigt bei langen Rasten Erschöpfung durch zu wenig Nahrung oder Wasser. Die Regeln stehen im Hinweis dieses Abschnitts; Grenzwerte und Rettungswurf-SG lassen sich hier anpassen. |
| **Rettungswurf-SG bei Wassermangel** | 15 | SG des Konstitutionsrettungswurfs, wenn ein Charakter mindestens die Hälfte, aber weniger als seinen vollen Wasserbedarf gedeckt hat. 0 = kein Rettungswurf und keine Erschöpfung durch diese Prüfung. |
| **Tage ohne Essen** | `3+max(1,@abilities.con.mod)` | Formel für die Anzahl der Tage ohne Nahrung, nach denen ein Charakter Erschöpfung erhält. Die Formel kann Werte des Charakters verwenden. |
