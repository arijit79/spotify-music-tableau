# Tableau build notes
Import data/spotify_tracks_cleaned.csv into Tableau Public/Desktop.
- Sheet 1: genre (rows) x SUM(streams) (columns), sorted descending, colour by genre.
- Sheet 2: release_year (columns) x AVG(streams) (rows), line mark.
- Sheet 3: scatter danceability (x) vs streams (y, log scale), colour genre, size energy.
- Calculated field: Streams (M) = [streams]/1000000. Filter: genre, release_year.
- Dashboard: title, 4 KPI text boxes, sheets 1-3, genre filter applied to all sheets.
