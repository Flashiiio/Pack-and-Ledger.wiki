🇬🇧 [English version](Body-Slots)

Physische Gegenstände außerhalb von Behältern belegen je nach Kategorie Plätze am Körper. Für Waffen, Schilde, Rüstungen, Kleidung, Werkzeuge, Rucksäcke, Krüge und Kleingegenstände gelten eigene, einstellbare Grenzen. Standardmäßig gelten diese Regeln für Spielercharaktere; sie lassen sich auch auf Nichtspielercharaktere (NSC) ausweiten.

- Waffen zählen einzeln, auch innerhalb eines Stapels: Fünf Langschwerter belegen fünf Waffenplätze. Eine Ausnahme sind Dolche: Zwei Dolche teilen sich einen Platz.
- In den übrigen Kategorien zählt ein Stapel als ein Platz. Für Kleingegenstände gilt zusätzlich eine einstellbare Gewichtsgrenze pro Stück.
- Gegenstände ohne passenden Platz müssen in einen Behälter, sofern sie nicht als „frei“ gelten. Wenn ein neu hinzugefügter Gegenstand am Körper keinen erlaubten Platz findet, kann das Modul ihn automatisch in einem Behälter mit ausreichend Platz verstauen. Neue Behälter selbst sind von diesem Automatismus ausgenommen.

Das Modul erkennt die Kategorie eines Gegenstands anhand seines Typs und Namens. Die Namensmuster für Kleidung, Krüge, Kleingegenstände und Gegenstände ohne Platzbedarf lassen sich in den Einstellungen ändern und direkt testen. Die Spielleitung kann die Kategorie auch manuell festlegen oder einen Gegenstand als „frei“ (ohne Platzbedarf) bzw. „immer zu verstauen“ markieren.

Auf Wunsch wird ein einstellbarer Anteil des im Charakterbogen eingetragenen Körpergewichts auf das getragene Gewicht angerechnet.

![Plätze am Körper](images/body-slots.png)

## Zugehörige Einstellungen

Zu ändern in den Moduleinstellungen (Spieleinstellungen → Einstellungen konfigurieren → Pack & Ledger).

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
| **Kleingegenstände: Ausrüstungstypen** | `trinket, ring, rod, wand` | Ausrüstungstypen, die als Kleingegenstände zählen. Gib die dnd5e-Schlüssel durch Komma getrennt ein. Standard: trinket, ring, rod, wand. Dazu gehören Zauberfokusse wie Kristalle, Kugeln, Ruten und Zauberstäbe. |
| **Kleingegenstände: Verbrauchsguttypen** | `potion, trinket` | Verbrauchsguttypen, die als Kleingegenstände zählen. Gib die dnd5e-Schlüssel durch Komma getrennt ein. Standard: potion, trinket. Damit zählen Tränke und Heilerausrüstung als Kleingegenstände. |
| **Frei: Namensmuster (Regex)** | `unarmed\|waffenlos\|unbewaffnet` | Gegenstände, deren Name auf diesen regulären Ausdruck passt, belegen keinen Platz und müssen nicht verstaut werden. Natürliche Waffen (Typ „natürlich“, z. B. Waffenloser Schlag, Klauen, Biss) sind immer frei. |
| **Kleidung: Namensmuster (Regex)** | `\brobe\b\|\bgewand\|kleidung\|clothes\|costume\|kostüm\|vestments` | Gegenstände mit einem Namen, der zu diesem regulären Ausdruck passt, zählen als Kleidung. So werden z. B. Roben und Gewänder auch dann als Kleidung erkannt, wenn sie als Verbrauchsgut vom Typ „trinket“ importiert wurden. |
| **Krug-Muster (Regex)** | `krug\|jug\|flask\|flasche\|waterskin\|wasserschlauch\|bottle\|vial\|phiole` | Behälter, deren Name zu diesem regulären Ausdruck passt, zählen als Krug statt als Rucksack. Für einzelne Gegenstände lässt sich die Zuordnung über Rechtsklick → „Inventarplatz festlegen“ ändern. |
| **Kleingegenstände: Namensmuster (Regex)** | `ring\|focus\|fokus\|holy symbol\|heiliges symbol\|healer\|heiler\|potion\|trank` | Gegenstände mit einem Namen, der zu diesem regulären Ausdruck passt, zählen auch unabhängig von ihrem Typ als Kleingegenstände, z. B. heilige Symbole, arkane Fokusse und Heilerausrüstung. |
| **Körpergewicht in die Traglast einrechnen** | Aus | Rechnet einen Anteil des Körpergewichts als getragene Last an. Dadurch wird die Belastungsgrenze früher erreicht. Grundlage ist das Feld „Gewicht“ in der Biografie, z. B. „180 lb“ oder „82 kg“. |
| **Anteil des Körpergewichts (%)** | 25 % | Prozentsatz des Körpergewichts, der auf die getragene Last angerechnet wird. Bei 25 % und 180 lb Körpergewicht zählen 45 lb als getragen. |
