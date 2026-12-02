# Future Planning GeoJSON Tracks

Place GeoJSON (`.geojson` or `.json`) track or waypoint files for candidate/future planning trips in this folder, and list them in `../AdventureMapFuturePlanning.csv`.

## `AdventureMapFuturePlanning.csv` Format

```csv
Type,TrailName,Filename,Miles,Gain,Note
```

- **Type**: `hike`, `paddle`, or `dive` (defaults to `hike` if left blank).
- **TrailName**: Display name of the trail or trip.
- **Filename**: Exact filename inside `future_planning/`, prefixed with the activity (e.g., `Hike - Mountains-to-Sea Trail.geojson`, `Paddle - Missouri River.geojson`, `Dive - ...geojson`). Supports GeoJSON `FeatureCollection`, `Feature`, `LineString`, `MultiLineString`, `Point`, or `{ "coordinates": [...] }` / `{ "segments": [...] }` / `{ "waypoints": [...] }`. May be left blank if you want to list a trip idea before adding a track.
- **Miles**: Length in miles (optional — auto-calculated from hike/paddle tracks if left blank).
- **Gain**: Total elevation gain in feet (optional — auto-calculated from 3D GeoJSON coordinates if present and left blank).
- **Note**: Planning notes (wrap in double quotes if the note contains commas; URLs are clickable on the map page).
