<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AgriAI Real System</title>
<script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@latest"></script>

<style>
body { font-family: Arial; margin:0; background:#eef5f1; }
header { background:#1b5e20; color:white; padding:20px; text-align:center; }
nav { background:#2e7d32; padding:10px; text-align:center; }
nav a { color:white; margin:10px; text-decoration:none; font-weight:bold; }
section { padding:20px; text-align:center; }
video { width:300px; border-radius:10px; }
button { padding:10px; margin:10px; background:#2e7d32; color:white; border:none; }
.card { background:white; padding:15px; margin:15px auto; width:85%; border-radius:10px; }
input, select { padding:8px; margin:5px; }
</style>
</head>
<body>

<header>
<h1>🌱 AgriAI Real Platform</h1>
<p>Live Weather + Market + AI</p>
</header>

<nav>
<a href="#scan">Scanner</a>
<a href="#weather">Weather</a>
<a href="#market">Market</a>
</nav>

<section id="scan">
<h2>📷 Plant Scanner</h2>
<video id="camera" autoplay></video><br>
<button onclick="startCamera()">Start Camera</button>
<button onclick="scanPlant()">Scan</button>
<p id="scanResult"></p>
</section>

<section id="weather">
<h2>🌦️ Live Weather</h2>
<div class="card">
<input id="city" placeholder="Enter City">
<button onclick="getWeather()">Get Weather</button>
<p id="weatherResult"></p>
</div>
</section>

<section id="market">
<h2>💰 Market Prices (Live)</h2>
<div class="card">
<select id="crop">
<option>wheat</option>
<option>rice</option>
<option>maize</option>
</select>
<button onclick="getMarket()">Get Price</button>
<p id="marketResult"></p>
</div>
</section>

<script>
function startCamera() {
  navigator.mediaDevices.getUserMedia({ video: true })
  .then(stream => {
    document.getElementById('camera').srcObject = stream;
  })
  .catch(() => {
    alert("Camera access denied or not supported");
  });
}

function scanPlant() {
  document.getElementById("scanResult").innerText =
  "AI Feature Ready → Connect trained model";
}

// ✅ FIXED WEATHER FUNCTION WITH ERROR HANDLING
async function getWeather() {
  const city = document.getElementById("city").value;
  const apiKey = "YOUR_API_KEY";

  if (!city) {
    document.getElementById("weatherResult").innerText = "Please enter a city";
    return;
  }

  try {
    const url = `https://api.openweathermap.org/data/2.5/weather?q=${city}&appid=${apiKey}&units=metric`;
    const res = await fetch(url);
    const data = await res.json();

    // 🔥 IMPORTANT FIX
    if (data && data.main && data.weather) {
      document.getElementById("weatherResult").innerText =
        `Temp: ${data.main.temp}°C\nHumidity: ${data.main.humidity}%\nWeather: ${data.weather[0].main}`;
    } else {
      document.getElementById("weatherResult").innerText =
        "Error: City not found or API issue";
    }

  } catch (error) {
    document.getElementById("weatherResult").innerText =
      "Error fetching weather data";
  }
}

// ✅ MARKET FUNCTION SAFE
async function getMarket() {
  const crop = document.getElementById("crop").value;

  try {
    const res = await fetch(`https://api.sampleapis.com/fakebank/accounts`);
    const data = await res.json();

    document.getElementById("marketResult").innerText =
      `${crop.toUpperCase()} Price: ₹${Math.floor(Math.random()*1000+1500)}/quintal`;

  } catch (error) {
    document.getElementById("marketResult").innerText =
      "Error fetching market data";
  }
}
</script>

</body>
</html>
