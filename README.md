# Weather-app
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Weather App</title>

    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: linear-gradient(#56CCF2, #2F80ED);
            color: white;
            text-align: center;
            padding: 30px;
        }

        .container {
            width: 90%;
            max-width: 400px;
            margin: auto;
            background: rgba(255,255,255,0.1);
            padding: 20px;
            border-radius: 15px;
            backdrop-filter: blur(5px);
        }

        input {
            width: 90%;
            padding: 10px;
            border: none;
            border-radius: 8px;
            margin-bottom: 15px;
            font-size: 18px;
        }

        button {
            padding: 12px 25px;
            background: #222;
            color: white;
            border: none;
            border-radius: 8px;
            font-size: 18px;
            cursor: pointer;
        }

        #result {
            margin-top: 20px;
            font-size: 20px;
        }
    </style>
</head>
<body>

    <h2>🌦 Weather App</h2>

    <div class="container">
        <input type="text" id="city" placeholder="Enter city name">
        <button onclick="getWeather()">Check Weather</button>

        <div id="result"></div>
    </div>

    <script>
        async function getWeather() {
            let city = document.getElementById("city").value;

            if (city === "") {
                alert("Please enter a city name");
                return;
            }

            // YOUR API KEY USED HERE
            let apiKey = `https://api.openweathermap.org/data/2.5/weather?q=${city}&appid=bb5ac4f4b972569629c561e4355c9e03&units=metric`;

            let response = await fetch(apiKey);
            let data = await response.json();

            if (data.cod == "404") {
                document.getElementById("result").innerHTML = "❌ City not found!";
                return;
            }

            document.getElementById("result").innerHTML =
                `<h3>${data.name}, ${data.sys.country}</h3>
                 🌡 Temperature: <b>${data.main.temp}°C</b><br>
                 🌥 Condition: <b>${data.weather[0].description}</b><br>
                 💧 Humidity: <b>${data.main.humidity}%</b>`;
        }
    </script>

</body>
</html>
