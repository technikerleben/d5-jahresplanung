# Deutsch 5 · Jahresplanung

Zentrale Jahresplanung für Deutsch im Jahrgang 5.

Dieses Repository bündelt die **übergreifende Planung**, gemeinsame Standards und die interaktive Jahresübersicht. Bereits bestehende Unterrichtsreihen bleiben zunächst in ihren eigenen Repositories und werden von hier aus verknüpft.

## Unterrichtsreihen 2026/27

1. **Wunschbriefe** · Aufgabentyp 3 · bestehendes Repo: [d5ur1-wunschbriefe](https://github.com/technikerleben/d5ur1-wunschbriefe)
2. **Zootiere** · Aufgabentyp 2 · bestehendes Repo: [d5ur2-zootiere](https://github.com/technikerleben/d5ur2-zootiere)
3. **Märchen** · Aufgabentyp 6 · fünf Etappen
4. **Spannend erzählen · Zauberschule** · Aufgabentyp 1 · fünf Etappen
5. **Unterwegs mit der Bahn** · Aufgabentyp 4b · fünf Etappen
6. **Ganzschrift** · Aufgabentyp 4a · fünf Etappen

Aufgabentyp 5 wird nicht künstlich in Jahrgang 5 erzwungen und kann in Jahrgang 6 gezielt aufgegriffen werden.

## Doppeljahrgangsstufe 5/6

Die Planung für Jahrgang 5 wird bereits mit Blick auf das folgende Schuljahr aufgebaut:

- [Doppeljahrgangsstufe 5/6 · Kompetenzaufbau und Aufgabentypen](planung/doppeljahrgangsstufe_5_6.md)
- [Ausblick Jahrgang 6 · Grobraster](planung/jahrgang6_ausblick.md)

Ziel ist ein kontinuierlicher Kompetenzaufbau über beide Jahre. **Typ 5 wird in Jahrgang 6 in der Reihe „Essen verbindet“ als Schwerpunkt der Lernerfolgskontrolle verankert; Typ-2-Kompetenzen bleiben dort Teil der Lernaufgaben.**

## Gemeinsame SRL-Architektur

Die Reihen werden grundsätzlich rückwärts von der zentralen Zielaufgabe geplant:

**Zielkompetenz → Etappen → Input + identisches Merkblatt → Pflichtübungen → freiwillige Vertiefungen → Gelingensnachweis → Probearbeit → Projekte / Wiederholung → Lernerfolgskontrolle**

Die Anzahl der Etappen richtet sich nach Umfang und Lerngegenstand. Zootiere ist bewusst kompakt auf drei Etappen angelegt; ab Märchen werden fünf Etappen als Planungsrahmen genutzt.

## Struktur

- `index.html` – interaktive Jahresübersicht
- `apps/statistik/` – **Lernstand & Noten**: Import der JSON-Sicherungen aus den Auswertungsapps (Wunschbriefe LEK 1, Zootiere- und Märchen-Klassenarbeit), Namensabgleich, Kompetenzverlauf, schriftliche Gesamtnote, Profile, Notenliste, CSV. Daten bleiben im Browser.
- `planung/` – gemeinsame Jahresstandards und Aufgabentypen
- `01-wunschbriefe/` bis `06-ganzschrift/` – Themenordner mit Planung, Status und Verweisen
- `skill.md` – Arbeitsregeln für die Weiterentwicklung des Repositories

Stand: 01.10.2026
