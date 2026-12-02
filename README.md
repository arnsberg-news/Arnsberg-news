# Arnsberg News – Website

Einseitige Website für **@arnsberg.report** (Arnsberg News).

- `index.html` – die komplette Seite (Texte, Farben, Zahlen direkt darin)
- `fonts/` – Schriften lokal (kein Google-Server)
- `og.jpg` – Vorschaubild beim Teilen

Impressum & Datenschutz: https://beppo199-crypto.github.io/arnsberg-news-impressum/

## Zahlen monatlich aktualisieren

Datei **`zahlen.json`** öffnen → Stift ✏️ → die **genauen** Zahlen aus Instagram eintragen → *Commit changes*.

```json
{
  "follower": 2064,
  "aufrufe": 473008,
  "beitraege": 155,
  "stand": "2026-12-02"
}
```

- `follower` – Follower-Zahl vom Profil
- `aufrufe` – „Aufrufe in den letzten 30 Tagen“ aus dem Dashboard
- `beitraege` – Beiträge-Zahl vom Profil
- `stand` – Datum (nur zur Info)

Die Seite rundet selbst schön ab (z. B. 2064 → „2.000+“, 473008 → „470 Tsd.“, 1.250.000 → „1,2 Mio.“).
Nur Ziffern eintragen – **ohne Punkte**, und die Kommas zwischen den Zeilen stehen lassen.
