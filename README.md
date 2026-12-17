# EstateNest Ghana

A Lajjertek portfolio prototype for browsing homes in Accra, Kumasi, Tema and Takoradi. Compare saved homes, filter by budget in Ghana cedis, explore city maps and request demo viewings. All six listings and appointments are fictional.

## Run locally

Use Node.js 24 and run these commands from the project root.

```sh
npm ci
npm run build
npm start
```

Open http://127.0.0.1:3100. Run the build again after editing the React or CSS files.

## Agent dashboard

Set AGENT_KEY to a long random secret before starting the server. Enter it in the Agent tab to review viewing requests, change prices and hide or restore homes. Without a key the agent API stays disabled. Never commit secrets.

## Architecture

React and Leaflet handle discovery. Map tiles require internet access and markers show city centres. Saved homes stay in the browser. WhatsApp opens a recipient chooser.

Express uses embedded PostgreSQL through PGlite under .data by default. Run only one local process. To use external PostgreSQL, set DATABASE_URL to a dedicated empty database. The server creates tables and inserts sample homes at startup.

The server listens on loopback for local demos. Before production use, review authentication, abuse prevention and photo rights.

## Credits

Adapted from [Hozn by Ahmad JX](https://github.com/AHMAD-JX/Hozn-RealEstate-Fullstack). The original MIT notice is preserved in [LICENSE](LICENSE). The illustrative photos come from the original media and listing directories. Map data © OpenStreetMap contributors.
