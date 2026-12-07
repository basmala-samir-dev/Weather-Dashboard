# WeatherPro — Weather Dashboard

An Arabic, right-to-left weather dashboard. It opens on the visitor's own location, lets them search any city in the world, and shows the current conditions, a three-day forecast and the details that matter at a glance.

**Live demo:** https://weather-dashboard-flax-kappa.vercel.app

## What it does
- **Opens on the visitor's location** through the browser's geolocation; if permission is refused it falls back to Tanta, Egypt
- **City search** in English or Arabic: press Enter, or type three letters and the search runs on its own after a short pause
- **Geolocation button** to re-centre on the visitor's position
- **Current conditions card:** city, country, temperature, condition text and icon, daily high and low, rain probability and the time of the last update
- **Three-day forecast:** weekday name in Arabic, date, condition icon and text, high and low
- **Six detail tiles:** wind speed, humidity, UV index, pressure, visibility and cloud cover
- **Dynamic background** that switches between four gradients depending on the weather condition
- **Loading and error states:** a spinner while a request runs, and a clear Arabic message when a city cannot be found

## Tech stack
- HTML5, Arabic RTL layout
- CSS3: custom properties, grid and flexbox, four condition-based background gradients, media queries at 900px and 550px
- Vanilla JavaScript: `fetch`, the Geolocation API, debounced search input, DOM rendering, `Intl` date formatting
- WeatherAPI.com forecast endpoint (three days, Arabic language)
- Font Awesome 6.5.1 and the Cairo font from CDNs
- No framework, no build step

## Run it locally
The app calls WeatherAPI directly from the browser, so you need your own free key from weatherapi.com. Put it in the `API_KEY` constant at the top of `js/script.js`, then open `index.html` in your browser.

## Project structure
```
.
├── index.html
├── css/
│   └── style.css
└── js/
    └── script.js
```

## Known limits / next steps
- The API key is used from the browser, so it is visible to anyone who opens the page. Rotating it and moving the request into a serverless function that keeps the key in an environment variable is the next step.
- The condition-to-background mapping checks a short list of English and Arabic words; because the API answers in Arabic, some conditions do not match and fall back to the default gradient.
- The last searched city is not remembered between visits.
- Celsius only, and no hourly chart yet.
