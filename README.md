# BasketballTactics (BBT) – Basketball Spielzug-Designer

Eine einzelne HTML-Seite (ohne Installation, ohne Server), mit der man Basketball-Spielzüge in der Draufsicht anlegt, Schritt für Schritt aufbaut, mit Alternativen verzweigt, abspielt und als Video exportiert. Alles ist in Deutsch.

* **Tutorial-Video (ca. 2½ Min.):** [media/tutorial.mp4](media/tutorial.mp4) · direkt im Browser: https://paboai.github.io/BasketballTactics/media/tutorial.mp4

  [![Tutorial](media/tutorial-poster.jpg)](https://paboai.github.io/BasketballTactics/media/tutorial.mp4)
* **Online starten:** https://paboai.github.io/BasketballTactics/
* **Lokal starten:** `index.html` im Browser öffnen (Chrome, Edge oder Firefox).
* **Quelldatei:** `index.html` – eine Datei, HTML + CSS + JavaScript, keine externen Bibliotheken.

## Playbook und Spieleransicht

* **Playbook:** Im Editor (links unter „Playbook“) lassen sich beliebig viele Plays anlegen, duplizieren, sortieren und löschen. Namen, Kürzel, Teamnamen, Farben und die Beschriftung gelten für alle Plays des Playbooks.
* **Export:** „⤓ Export“ speichert das ganze Playbook als eine JSON-Datei, also alle Plays mit ihren Alternativen sowie die Namen und Einstellungen. „⤒ Import“ kann ein Playbook hinzufügen oder das aktuelle ersetzen; ältere Einzel-Play-Dateien werden weiterhin gelesen.
* **Spieleransicht:** https://paboai.github.io/BasketballTactics/spieler.html (oder im Editor „👁 Spieleransicht“). Spieler laden dort die Playbook-Datei vom Trainer und können die Plays nur ansehen: ganz abspielen, Step für Step, einen Step wiederholen oder per Zeitregler. Varianten (Alternativen) sind auswählbar.
* **Eigene Position:** Mit „Ich bin …“ wählt der Spieler seine Nummer. Seine Laufwege und Aktionen werden gelb hervorgehoben, alles andere wird abgeschwächt, und rechts bzw. unten steht pro Step eine Liste seiner Aufgaben (z. B. „Pass von #1 fangen“, „Laufen – Sprint, am Ende Block stellen“, „Abschluss: Dreier“) mit Zeitpunkt.
* Die Spieleransicht speichert das geladene Playbook und die gewählte Position im Browser des Spielers; das Playbook des Trainers im Editor bleibt davon unberührt.

### Beispiel-Playbook

[`beispiele/beispiel-playbook.json`](beispiele/beispiel-playbook.json) enthält zwei fertige Plays zum Ausprobieren:

- **Pick & Roll** mit zwei Varianten: *Roll* (Pass auf den Center, Korbleger) oder *Pull-up* (Wurf des Aufbauspielers)
- **Give & Go**: Pass, Cut zum Korb, Rückpass, Korbleger

Die Verteidigung folgt dabei automatisch (Block-Verzögerung ist aktiv). Datei herunterladen und in der Spieleransicht über **Playbook laden** öffnen oder im Editor importieren.

### Optional: Playbook mit Passwort per Link teilen

1. Im Editor auf **🔒 Export mit Passwort** klicken, Passwort zweimal eingeben → verschlüsselte JSON-Datei (AES-256, im Browser verschlüsselt).
2. Datei in den Ordner `playbooks/` dieses Repos hochladen, z. B. als `playbooks/team.json`.
3. Link teilen: `https://paboai.github.io/BasketballTactics/#spieler&pb=team` – beim Öffnen wird nach dem Passwort gefragt.

Verschlüsselte Dateien lassen sich auch ganz normal über **Playbook laden** oder den Import öffnen. Ohne Passwort ist der Inhalt nicht lesbar; das Passwort wird nirgends gespeichert.

## Bedienung

* **Einfache Ansicht (Standard):** Nur die wichtigsten Knöpfe sind sichtbar. Weitere Funktionen (Werkzeugleiste, Phasen-Details, Verzögerungen, Legende, Tastenkürzel usw.) lassen sich unter ⚙ bzw. rechts mit „Erweiterte Funktionen anzeigen“ einblenden.
* **Aktions-Pop-up:** Nach dem Verschieben oder Antippen eines Spielers erscheint ein Pop-up mit den möglichen Aktionen: Tempo (Locker/Normal/Sprint), Block am Ende, Zeitpunkt (mit einer Phase gleichzeitig oder danach), Pass an Mitspieler, Abschluss, Laufweg löschen. In der Startaufstellung: Ballhandler festlegen oder Spieler entfernen.
* **Smartphone und kleine Bildschirme:** Unter 1100 px Breite werden die Seitenleisten zu ausklappbaren Menüs (☰ Ablauf, ⚙ Spieler & Einstellungen); auf dem Handy erscheint das Pop-up als Leiste am unteren Rand. Bedienung per Touch.

## Arbeitsablauf

1. **Startaufstellung:** Spieler per Drag & Drop platzieren.
2. **Ballhandler festlegen:** Spieler antippen → „Als Ballhandler“.
3. **„Aufstellung fertig“:** Ab jetzt zeichnet Ziehen eines Spielers seinen Laufweg.
4. **Aktionen festlegen:** Spieler ziehen = Laufweg; im Pop-up danach Tempo, Block, Pass oder Abschluss wählen.
5. **„Step fertig“** oder **„Alternative“**. Positionen werden aus dem vorherigen Step übernommen.

## Funktionen

### Spielfeld und Spieler

* 2D-Draufsicht nach FIBA-Maßen, Halbfeld oder ganzes Feld.
* Zwei Teams mit frei wählbaren Farben und Namen; Spieler nummeriert, hinzufügen und entfernen, Verteidigung ausblendbar.
* Namen zuordnen: pro Team Nummer → Name, dazu optionales Kürzel (sonst automatisch die ersten 3 Buchstaben des Nachnamens). Beschriftung: nur Nummer, Nummer + Kürzel oder Nummer + voller Name. Die Nummer bleibt immer im Kreis.
* Standard-Kader im Browser merken und in neue Spielzüge übernehmen.

### Aktionen in einem Step

* **Laufweg:** Spieler ziehen; erneut ziehen verlängert, Rechtsklick löscht. Der Ballführer läuft automatisch als Dribbling (Wellenlinie).
* **Intensität:** Locker, Normal, Sprint. Bestimmt Linienstärke und Laufgeschwindigkeit (2,6 / 4,3 / 6,6 m/s).
* **Block (Screen):** T-Balken am Ende des Laufwegs, wird beim Abspielen erst nach dem Laufweg sichtbar.
* **Pass, Abschluss, Ball geben** (z. B. Rebound). Abschluss-Arten: Wurf, Dreier, Korbleger, Dunk, Floater, Freiwurf; markiert mit Stern, Wurfbogen und Ring am Korb.
* **Kurven glätten:** Aus, Leicht, Mittel, Stark. Nicht zerstörend: die Rohlinie bleibt gespeichert.

### Verteidigung: automatisch folgen und Blocks

* Option „Verteidiger folgen ihrem Gegenspieler (gleiche Nr.)“ (rechts unter „Spieler“, pro Play): Jeder Verteidiger ohne eigenen gezeichneten Laufweg folgt in jedem Step dem Angreifer mit derselben Nummer und bleibt dabei zwischen ihm und dem Korb (Abstand wie in der Startaufstellung, max. 2,5 m). Verteidiger laufen mit 5,4 m/s, also etwas langsamer als ein Sprint. Ein gezeichneter Laufweg hat immer Vorrang.
* Blocks: Läuft ein folgender Verteidiger in einen anderen Angreifer (z. B. einen Block), bleibt er einmalig für die eingestellte „Verzögerung bei Block / Kollision“ stehen (Standard 0,8 s) und geht danach außen herum. Die Stelle wird orange markiert; ist der Step zu Ende, holt er im nächsten Step weiter auf.
* **Switch:** Wer wen deckt, wird von Step zu Step weitergegeben (Start: gleiche Nummer).
  * Automatisch: Mit „Bei Block / Kollision: Switchen“ übernimmt der geblockte Verteidiger den Blocksteller und dessen Verteidiger den bisherigen Mann. Gibt es für den Blocksteller keinen Verteidiger, wird stattdessen verzögert.
  * Manuell: Im Pop-up eines Verteidigers (in einem Step) „⇄ Switch“ mit einem anderen Verteidiger wählen; die beiden tauschen ab Beginn dieses Steps ihre Gegenspieler. Das Pop-up zeigt auch, wen der Verteidiger gerade deckt. Manuelle Switches stehen in der Aktionsliste und lassen sich dort löschen.
  * Switches werden auf dem Feld mit „⇄ Switch“ markiert.
* In der Spieleransicht erscheinen dazu Aufgaben wie „Switch mit #2 – du übernimmst #2“, „Dein Block erzwingt einen Switch“, „Gegenspieler #1 folgen“, „Vom Block von #2 aufgehalten (+0.8 s)“ bzw. „Dein Block hält #1 auf“.

### Phasen: gleichzeitig oder nacheinander

* Jeder Step besteht aus Phasen. Aktionen einer Phase laufen gleichzeitig, Phasen laufen nacheinander. Mehrere Ballaktionen in einer Phase laufen innerhalb der Phase nacheinander.
* Verschieben per Drag & Drop am Griff ⠿ (auf eine Phase = gleichzeitig, zwischen Phasen = neue Phase), mit ↑/↓ zwischen Phasen, mit ⇤/⇥ in den vorherigen oder nächsten Step.
* „Start + s“ verzögert eine Aktion innerhalb ihrer Phase (z. B. Pass in den Lauf).
* „✂ hier Step teilen“ zwischen zwei Phasen: alle späteren Phasen wandern in einen neuen Step; Folge-Steps und Alternativen hängen danach am neuen Step.
* Einstellung „Neue Aktion“: Auto (Laufwege gleichzeitig, Ballaktionen danach), Gleichzeitig, Danach.

### Ablauf, Wiedergabe und Export

* Ablauf-Baum links: beliebig viele Alternativen je Step; der orange markierte Zweig ist der aktive Ablauf.
* Letzte Laufwege blass anzeigen: aus, 1, 2 oder alle vorherigen Steps.
* Wiedergabe: flüssig, Step für Step animiert, ohne Animation durchklicken, Zeitregler, 0,5× bis 2×, Vorschau des aktuellen Steps.
* Video-Export im Tool (MediaRecorder): flüssig oder Step für Step mit Pausen, 720 oder 1080 px, mit Titel und Coaching-Hinweisen. MP4 in Chrome und Edge, WebM in Firefox. Exportiert wird der aktive Zweig.
* JSON-Export/-Import des ganzen Playbooks inklusive aller Plays, Alternativen, Namen und Einstellungen.
* Rückgängig/Wiederholen (Strg+Z / Strg+Y), automatisches Speichern im Browser.

### Tastenkürzel

| Taste | Funktion |
|---|---|
| `V` `P` `S` `B` | Werkzeuge Bewegen, Pass, Abschluss, Ball |
| `1` `2` `3` | Intensität Locker, Normal, Sprint |
| `T` | Block am Ende des Laufwegs |
| `G` / `N` | Neue Aktion gleichzeitig / danach |
| `Enter` | Step abschließen |
| `Leertaste` | Abspielen / Pause |
| `←` `→` | Steps durchklicken (`Shift`+`→` = Step animiert) |
| `Entf` | Laufweg bzw. Spieler löschen |
| `Strg`+`Z` / `Strg`+`Y` | Rückgängig / Wiederholen |

## Technik

* Eine Datei, Canvas-Zeichnung in Metern (Feld 15 × 14 m bzw. 15 × 28 m), Texte separat in Pixeln.
* Datenmodell (JSON): `players` (id, team A/B, num), `nodes` als Baum (`parent`, `children`, `active`). Die Wurzel hält `positions` und `ball`; jeder Step hält `paths` (je Spieler: Punkte relativ zur Startposition, `int`, `screen`, `delay`, `ph`) und `events` (pass, shot, give mit `delay`, `ph`). Dazu `roster` (Namen und Kürzel), Farben, Teamnamen und Einstellungen.
* Startpositionen eines Steps werden immer aus dem Ende des vorherigen Steps berechnet. Deshalb passen sich spätere Steps an, wenn ein früherer geändert wird.
* Gespeichert wird im `localStorage` des Browsers: Playbook unter `bbt-playbook-v1` (ältere Einzel-Spielzüge aus `bbt-playdesigner-v1` werden automatisch übernommen), Standard-Kader unter `bbt-roster-v1`, Spieleransicht unter `bbt-viewer-v1`.
* Exportformat: `{"format":"bbt-playbook","v":2,"name","settings":{roster,colors,teams,labelMode},"plays":[…]}`.
* Die Spieleransicht ist Teil von `index.html` und wird über `#spieler` geöffnet; `spieler.html` leitet dorthin weiter.
* Im Claude-Artefakt sind `confirm()`, `alert()` und normale Downloads gesperrt. Die App nutzt deshalb eigene Dialoge und für Export und Video die Download-Funktion des Viewers (Fähigkeit `downloads`). Außerhalb des Artefakts fällt sie auf normale Browser-Downloads zurück.

## Bekannte Einschränkungen

* Ein Spieler hat pro Step nur einen Laufweg. Für zwei Bewegungen nacheinander den Step teilen oder die Aktion in den nächsten Step schieben.
* Gespeichert wird nur im jeweiligen Browser. Zwischen Rechnern und zu den Spielern wandert ein Playbook per JSON-Export und -Import.
* Während der Video-Aufnahme muss der Tab sichtbar bleiben, sonst ruckelt das Video.
* Lange Namen werden auf dem Feld nach 13 Zeichen gekürzt; eng stehende Spieler können sich mit Namensfeldern überdecken.
* Das Ziehen mit der Maus wurde nur mit simulierten Eingaben getestet.
