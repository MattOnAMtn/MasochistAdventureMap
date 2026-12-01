# Future Trip Research

Edit `FutureTripResearch.json` on GitHub to add or update a trip. Put its general note in
`note` and add any number of `{"label": "...", "url": "https://..."}` entries
to `links`. Leave either blank when there is nothing to share yet. Set `track`
to a relative URL for a JSON track when one is available.

Serve this directory over HTTP to preview `FutureTripResearch.html`. The page
fetches its research entries at load time. The Adventure Map CSV is fetched
only when **Show past trips** is selected. Selecting **View map** fetches just
that trip's track. The main Adventure Map does not load this page or its data.
