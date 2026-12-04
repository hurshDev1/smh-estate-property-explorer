# SMH Estate Property Explorer

A static property catalogue with an interactive MapLibre map and property detail pages.

## Run locally

```powershell
python -m http.server 4173
```

Open `http://localhost:4173`.

## Deploy to Vercel

1. Push this repository to GitHub.
2. Import the repository in Vercel.
3. Use the project root as the framework root.
4. No environment variables or build command are required.

The public catalogue is read from `db/smh_estate_properties.json`; property images are served from `property_images/`.
