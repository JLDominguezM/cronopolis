# Cronopolis

Urban access atlas for the Monterrey metropolitan area.

Cronopolis answers a simple question that almost nobody can verify with data in Mexico: from any point in the city, how far can you get in 15, 30 or 45 minutes? It computes isochrones (the areas reachable within a given time) over the real street network and draws them as reach bands, along with the area covered, the radius and a population estimate.

The goal is to show, visually, how connected or isolated each neighborhood is, something that urban planning in Monterrey rarely puts on the table.

![Cronopolis screenshot](docs/preview.png)

## Running it

No install and no server. Open `index.html` in a browser.

By default it runs in demo mode, with isochrones approximated by radius. To use real street-network data:

1. Create a free account at https://openrouteservice.org/dev and copy your API key.
2. Copy `config.example.js` to `config.local.js`.
3. Paste your key into `config.local.js`.
4. Reload the page. The badge switches from DEMO to ORS REAL.

`config.local.js` is in `.gitignore`, so your key never reaches the repository.

## How to use it

Click anywhere on the map to set the origin. Adjust the travel time and mode (walk, bike or bus) from the left panel. The readout panel shows the area, the estimated population and the reach radius.

## Stack

- MapLibre GL for the map, with CARTO tiles over OpenStreetMap.
- OpenRouteService for real isochrone computation.
- Turf.js for geometry (area, distances).
- Plain HTML, CSS and JavaScript, with no framework and no build step.

## Status

Version 0.1, a prototype. The population estimate uses an average metro-area density, so it is only indicative.

Next steps:

- Real population by census block (AGEB) using INEGI data.
- Compare accessibility across neighborhoods to visualize access inequality.
- Public transit layer with routes and schedules.

## Author

José Luis Domínguez Morales

## License

MIT. See the `LICENSE` file.
