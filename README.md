
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Weather Forecast App</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #2193b0, #6dd5ed);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .weather-container {
            background: white;
            padding: 30px;
            width: 100%;
            max-width: 400px;
            border-radius: 20px;
            text-align: center;
            box-shadow: 0 5px 20px rgba(0,0,0,0.2);
        }

        h1 {
            color: #2193b0;
            margin-bottom: 25px;
        }

        .search-box {
            display: flex;
            gap: 8px;
            margin-bottom: 25px;
        }

        input {
            flex: 1;
            min-width: 0;
            padding: 12px;
            border: 1px solid #ccc;
            border-radius: 8px;
            font-size: 15px;
        }

        button {
            padding: 12px 15px;
            background: #2193b0;
            color: white;
            border: none;
            border-radius: 8px;
            cursor: pointer;
        }

        button:hover {
            background: #176b82;
        }

        #temperature {
            font-size: 45px;
            color: #2193b0;
            margin: 15px;
        }

        #description {
            font-size: 20px;
            color: #555;
        }

        .weather-icon {
            font-size: 60px;
            margin: 10px;
        }

        .details {
            display: flex;
            justify-content: space-around;
            margin-top: 25px;
            padding: 15px;
            background: #eaf7fb;
            border-radius: 10px;
        }

        .details p {
            line-height: 1.8;
            color: #333;
        }

        #error {
            color: red;
            margin-top: 15px;
        }

        #loading {
            color: #2193b0;
            margin-bottom: 10px;
        }
    </style>
</head>

<body>

    <div class="weather-container">

        <h1>Weather Forecast</h1>

        <!-- City Search -->
        <div class="search-box">

            <input
                type="text"
                id="cityInput"
                placeholder="Enter city name"
            >

            <button id="searchButton" onclick="getWeather()">
                Search
            </button>

        </div>

        <p id="loading"></p>

        <!-- Weather Information -->
        <div id="weatherResult">

            <h2 id="city">Enter a City</h2>

            <div class="weather-icon" id="weatherIcon">
                🌤️
            </div>

            <h1 id="temperature">-- °C</h1>

            <p id="description">Weather Condition</p>

            <div class="details">

                <div>
                    <p>💧 Humidity</p>
                    <h3 id="humidity">--%</h3>
                </div>

                <div>
                    <p>💨 Wind Speed</p>
                    <h3 id="wind">-- km/h</h3>
                </div>

            </div>

        </div>

        <p id="error"></p>

    </div>

    <script>

        // Main Weather Function
        async function getWeather() {

            const city = document
                .getElementById("cityInput")
                .value.trim();

            const error = document.getElementById("error");
            const loading = document.getElementById("loading");
            const button = document.getElementById("searchButton");

            error.textContent = "";

            if (!city) {
                error.textContent = "Please enter a city name!";
                return;
            }

            try {

                loading.textContent = "Loading weather data...";
                button.disabled = true;

                // STEP 1: Fetch City Location
                const geoURL =
                    `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(city)}&count=1&language=en&format=json`;

                const geoResponse = await fetch(geoURL);

                if (!geoResponse.ok) {
                    throw new Error("Unable to find city");
                }

                const geoData = await geoResponse.json();

                // STEP 2: Check JSON Data
                if (!geoData.results || geoData.results.length === 0) {
                    throw new Error("City not found!");
                }

                // Extract City Details
                const location = geoData.results[0];

                const latitude = location.latitude;
                const longitude = location.longitude;

                // STEP 3: Fetch Weather API Data
                const weatherURL =
                    `https://api.open-meteo.com/v1/forecast?latitude=${latitude}&longitude=${longitude}&current=temperature_2m,relative_humidity_2m,wind_speed_10m,weather_code`;

                const weatherResponse = await fetch(weatherURL);

                if (!weatherResponse.ok) {
                    throw new Error("Weather data unavailable");
                }

                // Convert API Response into JSON
                const weatherData = await weatherResponse.json();

                // STEP 4: Extract Weather Information
                const current = weatherData.current;

                const temperature = current.temperature_2m;
                const humidity = current.relative_humidity_2m;
                const wind = current.wind_speed_10m;
                const code = current.weather_code;

                // STEP 5: Identify Weather Condition
                let description = "";
                let icon = "";

                if (code === 0) {
                    description = "Clear Sky";
                    icon = "☀️";
                }
                else if ([1, 2, 3].includes(code)) {
                    description = "Partly Cloudy";
                    icon = "🌤️";
                }
                else if ([45, 48].includes(code)) {
                    description = "Foggy";
                    icon = "🌫️";
                }
                else if ([51, 53, 55, 56, 57,
                          61, 63, 65, 66, 67,
                          80, 81, 82].includes(code)) {
                    description = "Rainy";
                    icon = "🌧️";
                }
                else if ([71, 73, 75, 77, 85, 86].includes(code)) {
                    description = "Snowy";
                    icon = "❄️";
                }
                else if ([95, 96, 99].includes(code)) {
                    description = "Thunderstorm";
                    icon = "⛈️";
                }
                else {
                    description = "Variable Weather";
                    icon = "🌥️";
                }

                // STEP 6: DOM Manipulation
                // Display API Data on HTML Page

                document.getElementById("city").textContent =
                    location.name + ", " + (location.country || "");

                document.getElementById("temperature").textContent =
                    temperature + " °C";

                document.getElementById("description").textContent =
                    description;

                document.getElementById("weatherIcon").textContent =
                    icon;

                document.getElementById("humidity").textContent =
                    humidity + "%";

                document.getElementById("wind").textContent =
                    wind + " km/h";

                loading.textContent = "";

            }

            catch (err) {

                error.textContent = err.message;
                loading.textContent = "";

            }

            finally {
                button.disabled = false;
            }

        }

        // Search when Enter Key is Pressed
        document.getElementById("cityInput")
            .addEventListener("keydown", function(event) {

                if (event.key === "Enter") {
                    getWeather();
                }

            });

    </script>

</body>
</html>
