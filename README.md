# nekofix-mietspiegel-daten

Statische Kartendaten (Basiskarte, Gebäudekacheln, Adressindizes) für den in
[NeKoFix](https://github.com/RLethmate/NeKoFix) eingebetteten Mietspiegel-Vergleich
(RentMap). Ausgelagert in ein eigenes Repo, damit das NeKoFix-Repo klein bleibt.

- `basemap/` – PMTiles-Basiskarten je Stadt (Köln, Düsseldorf, München, Münster)
- `buildings/` – vorpaketierte Gebäudekacheln je Stadt, erzeugt aus OpenStreetMap-Daten
- `geocode/` – lokale Adressindizes je Stadt, erzeugt aus OpenStreetMap-Daten

Datenquelle: OpenStreetMap contributors (ODbL). Ausgeliefert über
`raw.githubusercontent.com` (CORS und Range-Requests werden dafür nativ unterstützt,
was PMTiles für die Basiskarte benötigt).
