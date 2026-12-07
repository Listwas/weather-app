# Developing Weather App

- `/` displays the preset city list and filters it in the browser. `/favorites` shows saved cities.
- Redux Toolkit manages temperature units. Units and favorite city names persist in `localStorage`.
- The frontend calls the OpenWeatherMap current-weather and forecast endpoints. The forecast shows one entry per eight three-hour records. If a weather request fails, the home page retains a name-only record, which the card cannot render. Use a valid key with access to both endpoints.
- Vite exposes `VITE_WEATHER_API_KEY` to the browser. Keep `.env.local` out of Git and use your own key for local development.

Run `npm run build` for a production build and `npm run lint` for static checks.
