# Weather App

A semester project that shows current weather and five-day forecasts for a preset list of cities. Search the list, switch temperature units, or save cities to Favorites.

**[Open the live demo](https://umbrellaornot.netlify.app/)**

![Current weather and five-day forecasts](docs/images/forecasts.png)

![Favorites page with a saved city](docs/images/favorites.png)

## Features

- See temperature, wind, cloud cover, precipitation, and forecast summaries from OpenWeatherMap.
- Filter cities by name and view favorites on a separate page.
- Switch between Celsius, Fahrenheit, and Kelvin. The browser remembers your unit and favorites.

## Tech stack

React, React Router, Redux Toolkit, Vite, CSS, and OpenWeatherMap.

## Run locally

Use Node.js 22.12 or newer. From the repository root, create a `.env.local` file with your OpenWeatherMap API key.

```dotenv
VITE_WEATHER_API_KEY=your_api_key_here
```

```sh
npm install
npm run dev
```

Open [http://localhost:5173/](http://localhost:5173/). [Development notes](docs/DEVELOPMENT.md) cover routing, state, and the sample-data fallback.
