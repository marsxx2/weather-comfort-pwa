# هوازی — Weather & Thermal Comfort PWA

A Persian RTL installable Progressive Web App that:
- Requests device location using the browser Geolocation API.
- Fetches current weather and today's high/low from Open-Meteo (no API key).
- Displays temperature, relative humidity, weather condition, wind and pressure.
- Calculates Steadman apparent temperature.
- Calculates Fanger PMV and PPD with adjustable MRT, local air speed, MET, CLO, air temperature and RH.

## Run locally
Geolocation and service workers require a secure context (`https://` or `http://localhost`).
For example:

```bash
python -m http.server 8080
```

Then open `http://localhost:8080` (serve the contents of this folder).

## Deploy
Upload the folder contents to any static HTTPS host (GitHub Pages, Netlify, Vercel, or your own web server). Open it on Android/desktop and choose Install app / Add to Home Screen.

## Calculation notes
- Steadman/BOM-style apparent temperature: `AT = Ta + 0.33e - 0.70v - 4.00`, with vapour pressure `e` in hPa and wind speed `v` in m/s.
- PMV/PPD: Fanger heat-balance model, with vapour pressure in Pa.
- PMV is intended for controlled, relatively steady thermal environments. Outdoor use is only an estimate, especially under direct solar radiation. The app defaults MRT to air temperature and local air speed to 0.1 m/s; adjust these for the actual occupied environment.
- The weather provider is Open-Meteo: https://open-meteo.com/ . Reverse geocoding is best-effort; coordinates remain available if the place name cannot be resolved.
