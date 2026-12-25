AI Weather Wise API

An AI-augmented backend REST API built using Node.js, Express.js, and MongoDB under the Tamil Nadu Skill Development Corporation (Naan Mudhalvan) initiative. It fetches real-time weather data, generates AI-based weather insights/recommendations, and logs query history in MongoDB.

Tech Stack

• Runtime & Framework: Node.js, Express.js
• Language: JavaScript (ES6+), Python (basics for AI/data scripting)
• Database: MongoDB (Mongoose)
• Tools: Postman, Git & GitHub

Key Features

• Fetches real-time weather details (temperature, humidity, wind speed, conditions) by city name.
• Provides AI-generated smart recommendations (e.g., travel, clothing, or outdoor activity tips) based on weather conditions.
• Stores user search history and weather logs in MongoDB for quick retrieval.
• Structured RESTful routing with JSON responses and basic error handling.

API Endpoints


Method	Endpoint	Description
GET
	/api/weather/:city	Fetch current weather and AI summary for a specific city
POST
	/api/weather	Submit city/location parameters and save query to MongoDB
GET
	/api/history	Retrieve recent weather search logs from the database

API EndpointsExport to Sheets

Sample Response (GET /api/weather/Chennai)

json
{
  "city": "Chennai",
  "temperature": "31°C",
  "condition": "Partly Cloudy",
  "humidity": "68%",
  "ai_advice": "Warm and humid weather. Stay hydrated and prefer light cotton clothing."
}
Use code with caution.

How to Run Locally

1. Clone the repositorybash
git clone https://github.com/poornima739594-blip/weather-wise-api.git
cd weather-wise-api
Use code with caution.
2. Install dependenciesbash
npm install
Use code with caution.
3. Set up environment variables
Create a .env file in the root folder and add your keys:env
PORT=5000
MONGO_URI=your_mongodb_connection_string
WEATHER_API_KEY=your_api_key
Use code with caution.
4. Start the serverbash
node index.js
Use code with caution.
(Update index.js to server.js or app.js depending on your main file name.)

Author

Poornima S
Final-Year BCA Student | Chennai, India
GitHub: @poornima739594-blip
