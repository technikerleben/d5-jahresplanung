# Haus Blaugrund · Bildstil und Bildliste

**Status:** Entwurf (B1–B3 an Fassung 2 des Weltbuchs angepasst, übrige Motive folgen mit den Karten) · Vorlage für KI-Bilder (Vorgehen wie in der Märchenreihe, `d5ur3-maerchen/planung/Bildstil.md`)  
**Stand:** 21.12.2026

## Bildstil

**Kurzform:** schwarze Federzeichnung, etwas moderner und atmosphärischer als die Märchenbilder: geheimnisvoll, leicht unheimlich, nie verstörend. Strichfassung für den Druck, zarte Lasur für die Farbfassung.

| Merkmal | Festlegung |
|---|---|
| Technik | Tusche-/Federzeichnung, kräftige Konturen, Schatten nur über Schraffur, keine großen schwarzen Flächen (tonersparend) |
| Anmutung | Kinderbuch-Illustration, Abenteuer und Geheimnis; Nebel, Wind und Meer als wiederkehrende Elemente |
| Figuren | gut lesbare Haltung, wenige Striche im Gesicht; Schulkleidung: Pullover, Wollschal, Gummistiefel, Umhängetasche. Keine Umhänge oder Hüte, die an bekannte Zauberschulen erinnern. |
| Text im Bild | keiner |
| Lesbarkeit | erkennbar bei 4–6 cm Breite in Graustufen (Karten, A5-Druck) |
| Farbfassung | gedämpfte Lasur: Nebelgrau, Meerblau, ein kühles Nebelblau für den Bannnebel, Felsrot für Sturmfels, Leuchtturm-Gelb als einzige warme Akzentfarbe |
| Format | Karten 4:3 quer oder 1:1; Inselkarte 4:3; PNG, mindestens 1500 px |
| Dateinamen | `assets/bilder/blaugrund/<motiv>_strich.png` / `_farbe.png`; Nachweis „KI-generiert (Werkzeug), C. Wegemann“ |

**Prompt-Baustein Stil:**

> *black ink line drawing, modern children's book illustration, mysterious and adventurous but friendly mood, clean confident outlines, cross-hatching for shadows, no solid black areas, no grey fill, plain white background, no frame, no text, no letters, single centered motif, generous white space*

Farbfassung ergänzen:

> *with a soft transparent watercolor wash in fog grey, sea blue and a cool misty blue, muted rust red for the cliffs, warm lighthouse yellow as the only accent, black outlines kept*

**Negativ:** *text, letters, numbers, wizard hats, robes, wands, broomsticks, house crests, famous film or book franchise style, photorealistic, 3D, gore, horror*

**Konsistenz:** Motiv B1 (Insel) zuerst erzeugen und als Stilreferenz nutzen. Danach die vier Kinderfiguren als Charakterblatt (B10) erzeugen, damit die Figuren auf allen Karten gleich aussehen.

## Bildliste

| Nr. | Motiv (Datei) | Beschreibung (Prompt-Kern) | Einsatz |
|---|---|---|---|
| B1 | **Die Inseln** (`insel`) | a tall red sandstone island with steep cliffs in the North Sea, a small harbour village with colourful fishermen's huts at its foot and a long staircase up the cliff; beside it a small low dune island covered by a thick dome of fog, the top of a lighthouse and crooked rooftops and towers of an old rambling school building just visible in the fog; a sandbank path between the two islands at low tide | Titel Input/Merkblatt, Weltbuch-Deckblatt, Stilreferenz |
| B2 | **Inselkarte** (`inselkarte`) | hand-drawn treasure-map style overview of two neighbouring islands: a large high cliff island with harbour, staircase, bird cliff and a lone rock stack in the sea; a small dune island with a hollow in the middle, rambling school building, lighthouse at the northern tip, greenhouse, cave entrance; a sandbank path connecting both; small symbols only, no labels | Inselkarte (Beschriftung später im Satz) |
| B3 | **Gezeitenpfad** (`gezeitenpfad`) | wet sandbank path between two islands at low tide, disappearing into a thick wall of fog, footprints in the sand, a faint lighthouse glow inside the fog | Ortskarte O1 |
| B4 | **Muschelsaal** (`muschelsaal`) | long dining hall with walls and ceiling covered in shells, long wooden tables, candles | Ortskarte O2 |
| B5 | **Lichtkammer** (`lichtkammer`) | top room of a lighthouse with a huge glowing lamp, iron stairs, window to the night sea | Ortskarte O3 |
| B6 | **Flüsterarchiv** (`fluesterarchiv`) | old library with crooked shelves, one row closed off with a heavy chain, books slightly floating | Ortskarte O4 |
| B7 | **Nebelgarten** (`nebelgarten`) | glass greenhouse full of strange plants and mist, one huge plant growing towards the roof | Ortskarte O5 |
| B8 | **Tropfsteingrotte** (`grotte`) | sea cave with stalactites, puddles, glowing symbols drawn on the rock wall | Ortskarte O6 |
| B9 | **Schlafturm-Flur** (`schlafturm`) | narrow corridor at the top of a tower, round window to the sea, a bricked-up door at the end | Ortskarte O8 |
| B10 | **Charakterblatt Kinder** (`kinder`) | four 10–11 year old children in sweaters, scarves and rubber boots, each holding a piece of glowing chalk: a determined girl with braids, a quick boy with a cap, a thoughtful girl with headscarf and a book, a laughing tall boy | Figurenkarten F1–F4 (einzeln ausschneiden) |
| B11 | **Magistra Alva** (`magistra`) | very old calm woman with long white hair in a braid, knitted cardigan, standing at a window with a lantern | Figurenkarte F5 |
| B12 | **Herr Knarr** (`knarr`) | grumpy old lighthouse keeper with beard, oilskin jacket, toolbox and big key ring | Figurenkarte F6 |
| B13 | **Frau Dr. Pfefferkorn** (`pfefferkorn`) | friendly chaotic woman with round glasses and many pockets, holding a bubbling flask | Figurenkarte F7 |
| B14 | **Kompass** (`kompass`) | tabby cat with an arrow-shaped white spot on its forehead, sitting proudly on a windowsill | Figurenkarte F8 |
| B15 | **Nebelkind** (`nebelkind`) | pale translucent child figure made of fog on the stone path, pointing into the distance, gentle not scary | Figurenkarte F9 |
| B16 | **Kreisch** (`kreisch`) | huge cheeky seagull with a small ring on its leg, holding a letter in its beak | Figurenkarte F10 |
| B17 | **Zauberdinge** (`zauberdinge`) | still life of magical objects: glowing chalk, a tide clock, a shell, a scarf, a weather glass, a book without title, a driftwood key, a compass needle | Gegenstandskarten G1–G8 (einzeln ausschneiden) |
| B18 | **Zauberzeichen** (`zauberzeichen`) | a child's hand drawing a glowing symbol in the air with chalk, sparks around the lines | Signet Etappe 1 / Merkblätter, Weltregeln |
| B19 | **Spannungsbogen-Treppe** (`treppe`) | spiral staircase of the lighthouse winding upwards towards a bright light at the top | Signet Etappe 2/3 (Spannung steigt zum Höhepunkt) |

## Hinweise

- Impulskarten (I1–I12) brauchen keine eigenen Bilder: Sie wirken als Text und stehen neben einem Orts- oder Figurenbild.
- Für die LEK werden **eigene** Bilder einer anderen Zauberschule erzeugt (Sperrregel).
- Bilder für die Gruselspur: nicht nötig, wenn das Deutschbuch-Material genutzt wird.
