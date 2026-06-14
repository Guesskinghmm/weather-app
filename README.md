# 🌤️ Weather & Location Map Dashboard

A beautiful, responsive single-page application that fetches real-time weather data and dynamically generates an interactive location map based on user search. 

## ✨ Features

* **Real-Time Weather Data:** Get accurate current temperatures, weather conditions, and localized time.
* **In-Depth Metrics:** Displays "Feels Like" temperature, Humidity levels, and Wind Speed.
* **Air Quality Index (AQI):** Shows current PM2.5 levels to keep you informed about air safety.
* **Dynamic Interactive Map:** Automatically centers an embedded OpenStreetMap view exactly on the searched location using geographic coordinates.
* **Responsive Design:** A clean, modern UI that works perfectly on both mobile devices and desktop screens.

## 🛠️ Tech Stack

* **HTML5:** Semantic structure.
* **CSS3:** Custom styling, Flexbox/Grid layouts, and responsive media queries.
* **JavaScript (ES6):** Asynchronous API fetching (`fetch`, `async/await`) and DOM manipulation.
* **APIs Used:** * [WeatherAPI](https://www.weatherapi.com/) (For weather metrics and coordinates)
  * [OpenStreetMap](https://www.openstreetmap.org/) (For the embedded map)

##  Getting Started

Since this is a Vanilla JavaScript front-end project, no complex installation or node modules are required!

### 1. Clone the repository
```bash
git clone [https://github.com/Guesskinghmm/weather-app.git](https://github.com/Guesskinghmm/weather-app.git)
cd weather-app
```
### 2. Run the application
Simply double-click the index.html file to open it in your default web browser. Alternatively, you can use a tool like VS Code's "Live Server" extension for a better development experience.

## 🔑 API Key Note
This project uses a free API key from WeatherAPI. If the key expires or reaches its rate limit, you can easily replace it:

Go to WeatherAPI.com and create a free account.

Generate your API key.

Open index.html (or script.js if separated) and replace the apiKey variable string with your new key:

```bash

JavaScript
const apiKey = "YOUR_NEW_API_KEY_HERE";
```
## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the issues page.
