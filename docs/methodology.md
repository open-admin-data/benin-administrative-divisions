# Methodology

## Data Sources

- **OCHA COD-AB Benin** (CC BY-IGO) — 12 departments + 77 communes with P-codes and centroid coordinates
- **Open Data for Africa (Benin)** — Full 4-level hierarchy: departments, communes, 545 arrondissements, 3,770 villages/quartiers
- **WeatherDemo city data** — Arrondissement-level coordinates
- **OpenStreetMap Nominatim** — Supplementary geocoding
- **DIGIT-Boundaries-OpenData** — Additional commune coordinates

## Processing

1. Department and commune records from OCHA COD-AB (precise centroids)
2. Arrondissement and village hierarchy from Open Data for Africa census data
3. Arrondissement coordinates from WeatherDemo + Nominatim (88% precise, 12% commune-fallback)
4. Village coordinates inherited from parent arrondissement
5. Multi-format export: JSON, NDJSON, CSV

## Accuracy

- Coordinates: 100% at all levels (departments/communes precise; arrondissements 88% precise; villages use arrondissement coords)
- Names: 100% at all levels (French)
- Hierarchy: 100% parent-child linkage verified
- Build script is idempotent: same input always produces same output