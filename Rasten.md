🇬🇧 [English version](Rests)

Über die Schaltfläche *Rast* unter der Spielerliste ruft die Spielleitung eine Rast für die Gruppe aus. Dabei legt sie fest:

- ob es eine kurze oder lange Rast ist und welche Charaktere teilnehmen;
- welche Charaktere gar nicht bei der Gruppe sind. Abwesende Charaktere rasten nicht mit, und ihre Vorräte und magischen Gegenstände stehen bei dieser Rast nicht zur Verfügung;
- ob die Rast als neuer Tag zählt und die Spielzeit um die Rastdauer weiterläuft;
- ob temporäre Trefferpunkte entfernt werden und bei welchen Charakteren Änderungen am Trefferpunkte-Maximum zurückgesetzt werden;
- ob eine externe Nahrungs- oder Wasserquelle verfügbar ist, etwa ein Gasthaus oder ein Fluss. Wie viel diese Quelle liefert, wird in den Moduleinstellungen festgelegt;
- ob Alchemy Jugs an diesem Tag Nahrung, Wasser oder automatisch das voraussichtlich früher ausgehende Gut liefern (nur wenn ein Charakter oder ein Lager bei der Gruppe einen Alchemy Jug dabeihat).

Spieler können diese Vorgaben nicht ändern. Standardmäßig startet nur die Spielleitung Rasten; diese Beschränkung lässt sich abschalten. Trefferpunkte, Trefferwürfel, Zauberplätze und andere Erholungen berechnet weiterhin das dnd5e-Spielsystem. Bei einer kurzen Rast öffnet sich dessen Rastdialog.

**Bei einer ausgerufenen langen Rast mit Nahrungs- oder Wasserbedarf** teilen die beteiligten Spieler die Vorräte in einem gemeinsamen Fenster zu:

1. Standardmäßig teilen die Spieler selbst ein, wer welche Nahrung und welches Wasser bekommt. Bei Bedarf kann die Spielleitung mit *Verteilung vorschlagen* einen Vorschlag des Moduls einholen. In den Einstellungen lässt sich festlegen, dass das Modul schon zu Beginn eine Verteilung vorschlägt. Der Vorschlag berücksichtigt externe Quellen, die unterstützten magischen Quellen, mitgeführte Lager und die Vorräte der anwesenden Spielercharaktere, auch von Charakteren, die selbst nicht rasten.
2. Alle Beteiligten können Quellen hinzufügen, austauschen und die Mengen anpassen. Nach jeder Änderung müssen alle erneut zustimmen.
3. Sobald alle beteiligten Spieler zugestimmt haben, beginnt die Rast. Die Spielleitung kann sie auch ohne vollständige Zustimmung starten oder abbrechen. Sind keine Spieler beteiligt, startet sie die Rast selbst.
4. Die zugeteilten Vorräte werden verbraucht und die Charaktere führen ihre Rast durch. Wenn aktiviert, läuft die Spielzeit für die gesamte Gruppe um die Rastdauer weiter.

**Erschöpfung durch Hunger und Durst** wird bei langen Rasten berücksichtigt und lässt sich separat abschalten. Das Modul rechnet bereits an diesem Tag verzehrte Nahrung und getrunkenes Wasser an. Tagesbedarf, Rettungswurf-SG und die Grenze für Tage ohne Nahrung sind einstellbar. Mit den Standardeinstellungen gilt:

- **Weniger als die Hälfte des täglichen Wasserbedarfs:** Der Charakter erhält eine Stufe Erschöpfung, bei bereits bestehender Erschöpfung zwei Stufen.
- **Mindestens die Hälfte, aber weniger als der volle Wasserbedarf:** Ein Konstitutionsrettungswurf gegen Schwierigkeitsgrad (SG) 15 entscheidet, ob der Charakter diese Erschöpfung erhält.
- **Nahrung:** Wer etwas, aber höchstens eine halbe Ration isst, sammelt einen halben Tag ohne Nahrung an. Wer gar nichts isst, sammelt einen ganzen Tag an. Die Grenze beträgt drei Tage plus Konstitutionsmodifikator; dabei wird der Modifikator mit mindestens +1 angesetzt. Überschreitet die Summe diese Grenze, erhält der Charakter eine Stufe Erschöpfung. Mehr als eine halbe Ration setzt den Zähler für Tage ohne Nahrung zurück.
- **Erholung:** Bei zu wenig Wasser oder höchstens einer halben Ration wird Erschöpfung während dieser Rast nicht abgebaut.

Wasser wird in Pints gezählt. Standardmäßig deckt ein Wasserschlauch mit vier Pints den Tagesbedarf eines Charakters. Das Rast-System lässt sich in den Einstellungen im Reiter *Vorrat* ausschalten.

![Rasten](images/rests.png)

![Rasten](images/rest-meals.png)

## Zugehörige Einstellungen

Zu ändern in den Moduleinstellungen (Spieleinstellungen → Einstellungen konfigurieren → Pack & Ledger).

| Einstellung | Standard | Beschreibung |
| --- | --- | --- |
| **Rast-System verwenden** | An | Die Spielleitung ruft Rasten über die Schaltfläche unter der Spielerliste aus. Bei langen Rasten nutzen die Charaktere Nahrung und Wasser aus dem Gruppenvorrat. |
| **Nur die Spielleitung startet Rasten** | An | Spieler können nicht von sich aus rasten. Ausgerufene Rasten und Rast-Anfragen von dnd5e funktionieren weiterhin. |
| **Zeit vergehen lassen** | An | Vorgabe beim Ausrufen einer Rast: Die Uhr läuft um die Dauer der Rast weiter (je nach Rast-Variante von dnd5e). |
| **Mahlzeiten automatisch vorschlagen** | Aus | Bei einer ausgerufenen langen Rast schlägt das Modul gleich eine Verteilung von Nahrung und Wasser vor. Aus: Die Spieler teilen selbst ein; die Spielleitung kann bei Bedarf einen Vorschlag machen lassen. |
| **Externe Nahrungsquelle** | Keine | Anteil des täglichen Nahrungsbedarfs, den eine externe Quelle deckt, wenn sie beim Ausrufen der Rast aktiviert ist. Dabei werden keine Gegenstände verbraucht. |
| **Externe Wasserquelle** | Keine | Anteil des täglichen Wasserbedarfs, den eine externe Quelle deckt, wenn sie beim Ausrufen der Rast aktiviert ist. Dabei werden keine Gegenstände verbraucht. |
| **Erschöpfung durch Hunger und Durst** | An | Berücksichtigt bei langen Rasten Erschöpfung durch zu wenig Nahrung oder Wasser. Die Regeln stehen im Hinweis dieses Abschnitts; Grenzwerte und Rettungswurf-SG lassen sich hier anpassen. |
| **Rettungswurf-SG bei Wassermangel** | 15 | SG des Konstitutionsrettungswurfs, wenn ein Charakter mindestens die Hälfte, aber weniger als seinen vollen Wasserbedarf gedeckt hat. 0 = kein Rettungswurf und keine Erschöpfung durch diese Prüfung. |
| **Tage ohne Essen** | `3+max(1,@abilities.con.mod)` | Formel für die Anzahl der Tage ohne Nahrung, nach denen ein Charakter Erschöpfung erhält. Die Formel kann Werte des Charakters verwenden. |
