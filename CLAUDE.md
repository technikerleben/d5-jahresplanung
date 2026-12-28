# Deutsch 5 · Jahresplanung

Übergeordnete Planung für Deutsch Jahrgang 5, statische Seite auf Vercel (https://d5-jahresplanung.vercel.app). Verbindliche Arbeitsregeln:

@skill.md

## Zuständigkeiten

- Reihe 1 bis 4 haben eigene Repos mit dem verbindlichen Material: `d5ur1-wunschbriefe`, `d5ur2-zootiere`, `d5ur3-maerchen`, `d5ur4-zauberschule`. Hier nur Planung, Status und Verweise, kein Material doppelt pflegen
- Weicht die Planung hier von einem Reihen-Repo ab, gilt für das Material das Reihen-Repo. Auf den Widerspruch hinweisen, nicht still angleichen
- „Entscheidungen C“ in den Planungsdateien sind verbindlich, die jüngste gilt

## Aufbau

- `index.html`: Jahresübersicht, von Hand gepflegt. Bei Änderungen an der Planung mitziehen
- `planung/`: Jahresstruktur, Aufgabentypen, Ausblick Jahrgang 6, Sprachspur
- `01-…` bis `06-…`: ein Ordner je Reihe
- `apps/statistik/index.html`: „Lernstand & Noten“, liest JSON-Sicherungen der Auswertungs-Apps aus den Reihen-Repos

## Vorsicht

- **Öffentliches Repo:** keine Schülernamen, Noten oder JSON-Sicherungen committen, auch nicht als Testdaten. Zum Testen erfundene Namen verwenden
- `apps/statistik`: Daten bleiben im Browser. Das Importformat hängt an den Auswertungs-Apps in `d5ur1`, `d5ur2` und `d5ur3`; ältere Sicherungen müssen lesbar bleiben

## Prüfen

`python3 -m http.server 8000`, geänderte Seite im Browser öffnen, Links anklicken. Bei der Statistik-App Import, Notenberechnung und CSV mit erfundenen Daten durchspielen.
