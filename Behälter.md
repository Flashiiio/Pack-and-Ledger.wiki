🇬🇧 [English version](Containers)

- Pack & Ledger prüft beim Verstauen die im Behälter eingestellten Gewichts- und Stückzahlgrenzen. Auch eine Erhöhung der Menge oder des Gewichts bereits verstauter Gegenstände wird geprüft. Ein Grenzwert von 0 bedeutet unbegrenzte Kapazität.
- Verschachtelte Behälter und ihr Inhalt werden mitgerechnet. Das Modul prüft auch die Grenzen der übergeordneten Behälter. Die Eigenschaft „gewichtsloser Inhalt“ wird bei der Gewichtsberechnung berücksichtigt.
- Munitionsbehälter nehmen nur ihre Munition auf. Ein Köcher fasst bis zu 20 Pfeile, ein Armbrustbolzenkasten bis zu 20 Armbrustbolzen. Ehlonnas Köcher hat drei Fächer, die gleichzeitig genutzt werden können: 60 Pfeile, Bolzen oder ähnliche Munition, 18 Wurfspeere oder Ähnliches und 6 Langwaffen wie Bögen, Speere oder Kampfstäbe. Sein Inhalt wiegt nichts, der Köcher wiegt also unabhängig vom Inhalt 2 lb. Pfeile und Armbrustbolzen dürfen nur in diese Behälter, nicht in einen Rucksack oder einen anderen Behälter. Munitionsbehälter lassen sich nie überfüllen und reißen daher nie. Sie werden am Körper getragen und lassen sich nicht in einen Rucksack oder einen anderen Behälter packen.
- Verschossene Munition lässt sich nach dem Kampf über eine Chatkarte der Spielleitung teilweise zurückholen.
- Das Modul stellt im Welt-Kompendium „Pack & Ledger – Behälter“ weitere Behälter bereit: Nadeletui (Blasrohrnadeln), Schleuderkugelbeutel (Schleuderkugeln), Munitionsbeutel (Feuerwaffenkugeln), Wurfpfeiletui (Wurfpfeile), Wurfspeerköcher (Wurfspeere) und Wurfmesserscheide (Wurfmesser und Dolche). Jeder Behälter nimmt nur die dafür vorgesehene Munition auf. Seine Kapazität legt die Höchstmenge fest und kann von der Spielleitung geändert werden. Ob sie verwendet werden, entscheidet die Spielleitung: Schleuderkugeln, Nadeln, Wurfpfeile und Ähnliches dürfen weiterhin in jeden Behälter.
- Wasserschläuche nehmen nur Wasser auf (z. B. „Water (Pint)“), höchstens so viel, wie ihr Fassungsvermögen von 4 Pints erlaubt. Sie lassen sich nie überfüllen und reißen daher nie. Die Spielleitung kann einen einzelnen Wasserschlauch über *Auffüllen* in seinem Kontextmenü im Inventar wieder füllen.
- Standardmäßig verhindert das Modul das Überfüllen. Wahlweise lässt sich Überfüllen mit einem einstellbaren Risiko erlauben: Beim Überschreiten der Kapazität kann der Behälter reißen. Dafür braucht der Charakter einen Token in einer Szene, und eine Spielleitung muss angemeldet sein. Die darin verstauten Gegenstände verteilen sich dann als Gegenstandshaufen um den Token. Vor dem Überfüllen fragt das Modul nach und warnt, dass der Behälter reißen kann.
- Zerrissene Behälter nehmen keine weiteren Gegenstände auf. Über den Eintrag *Behälter reparieren* im Kontextmenü des Gegenstands lassen sie sich wieder nutzbar machen.

![Behälter](images/containers.png)

## Munition nach dem Kampf einsammeln

Nach dem Kampf erhält die Spielleitung eine Chatkarte mit der verschossenen Munition. Nur die Spielleitung sieht diese Karte. Spielercharaktere stehen oben, NSCs in einer aufklappbaren Liste. Wähle je Kampfteilnehmer **Einsammeln** oder das **✕**, um die Munition liegen zu lassen. **Alles einsammeln** bearbeitet alle noch offenen Einträge.

Wie viel zurückkommt, wird je Munitionsstapel berechnet:

- **Hälfte:** die Hälfte der verschossenen Menge, abgerundet. Beispiel: 7 Pfeile verschossen, 3 zurück.
- **Würfeln:** ein Würfel mit so vielen Seiten wie verschossene Einheiten. Beispiel: 7 Pfeile verschossen, Rückgabe nach 1W7.

Die Munition kommt in ihren bisherigen Stapel oder Behälter zurück, soweit dort Platz ist. Ein aufgebrauchter Stapel wird neu angelegt. Fehlt der Behälter oder ist er voll, landet die restliche Munition lose im Inventar.

Jeder Eintrag kann nur einmal bearbeitet werden. Ist die Figur nicht mehr verfügbar oder schlägt die Rückgabe fehl, zeigt die Karte eine Fehlermeldung. Erfolgreich eingesammelte Munition wird protokolliert.

## Zugehörige Einstellungen

Zu ändern in den Moduleinstellungen (Spieleinstellungen → Einstellungen konfigurieren → Pack & Ledger).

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
