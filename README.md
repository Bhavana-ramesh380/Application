🌦️ Weather App (React + Vite)

A simple and responsive Weather Application built using React and Vite, which fetches real-time weather data using the OpenWeatherMap API.
The app allows users to search for any city and instantly view current weather details such as temperature, humidity, weather condition, and wind speed.

🚀 Features
🌍 Search weather by city name
🌡️ Displays current temperature, humidity, and condition
📊 Dynamic data fetching using OpenWeatherMap API
💻 Built with React (Vite) for fast performance and smooth UI
🔄 Responsive design that works on desktop and mobile

🧠 Technologies Used
React.js (Frontend framework)
Vite (Development environment)
CSS3 / Flexbox (Styling and layout)
OpenWeatherMap API (Weather data provider)

⚙️ How It Works
User enters a city name in the search bar.
The app makes an API request to
https://api.openweathermap.org/data/2.5/weather?q={city}&units=metric&appid={YOUR_API_KEY}

The fetched data is displayed in a neatly designed weather card with details like:
City and Country
Temperature (°C)
Weather Description (e.g., “clear sky”)
Humidity & Wind Speed🧩 Setup Instructions
# Clone the repository
git clone https://github.com/your-username/weather-app.git

# Navigate into the project folder
cd weather-app

# Install dependencies
npm install

# Start the app
npm run dev

Then open your browser and visit:
👉 http://localhost:5173/


