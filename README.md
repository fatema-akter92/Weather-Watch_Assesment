# Weather Watch

A clean, lightweight weather lookup web application built with **React**, **Vite**, and **Tailwind CSS**, powered by the **OpenWeatherMap Current Weather API**.

## Features

- **City Weather Search** — Search any city to view its current weather conditions.
- **Real-Time Weather Metrics** — Displays temperature (in °C), weather condition summary, humidity percentage, and wind speed (converted to km/h).
- **Responsive UI** — Minimal, mobile-friendly card layout styled with Tailwind CSS v4.
- **Loading & Error States** — Clear feedback while fetching data, for invalid city names, or when a network error occurs.

- ----------

## Tech Stack
 [![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![OpenWeatherMap](https://img.shields.io/badge/API-OpenWeatherMap-orange?style=for-the-badge&logo=cloudflare&logoColor=white)](https://openweathermap.org/current)


----------
## Getting Started

### Prerequisites

- **Node.js** (v18 or higher recommended)
- **npm** or **pnpm**
- An **OpenWeatherMap API key** (free tier available at [openweathermap.org](https://openweathermap.org/api))

### Installation

1. **Navigate to the project directory:**

   ```bash
   cd weather-watch-main
   ```

2. **Install dependencies:**

   Using `npm`:

   ```bash
   npm install
   ```

   Or using `pnpm`:

   ```bash
   pnpm install
   ```

3. **Configure environment variables:**

   Create a `.env` file in the project root (`weather-watch-main/.env`) and add your OpenWeatherMap API key:

   ```env
   VITE_WEATHER_API_KEY=your_openweathermap_api_key_here
   ```

   > **Note:** `.env` is already listed in `.gitignore`, so your API key will not be committed to version control.



## Available Scripts

| Command           | Description                              |
| ----------------- | ---------------------------------------- |
| `npm run dev`     | Start the Vite development server        |
| `npm run build`   | Build the production bundle into `dist/` |
| `npm run preview` | Preview the production build locally     |

## How It Works

1. Submitting a city name in `src/App.jsx` triggers a request to:
   ```
   https://api.openweathermap.org/data/2.5/weather?q={city}&units=metric&appid={API_KEY}
   ```
2. On a successful response, the app displays the city name, primary weather condition, rounded temperature in `°C`, humidity (`%`), and wind speed (`km/h`).
3. If the city is not found or the request fails, an error message is shown below the search bar.
