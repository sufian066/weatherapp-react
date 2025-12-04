# React Weather App

A simple weather application built with React that allows users to search for any city and view the current weather conditions using the OpenWeatherMap API.

## Features

- Search weather by city name  
- Current temperature with min/max values  
- Real feel (feels_like) temperature  
- Humidity, wind speed, and pressure details  
- Dynamic background images based on weather condition (clear, clouds, rain, snow)  
- Unit toggle between Celsius and Fahrenheit  

## Tech Stack

- React (Create React App)  
- JavaScript (ES6+)  
- CSS (custom styling)  
- Axios for HTTP requests  
- OpenWeatherMap API  

## Getting Started

### Prerequisites

- Node.js and npm installed on your machine

### Installation

clone the repository
git clone https://github.com/your-username/your-repo-name.git

cd your-repo-name

install dependencies
npm install

text

### Environment Setup

Create a `.env` file in the project root and add your OpenWeatherMap API key:

REACT_APP_WEATHER_API_KEY=your_api_key_here

text

Update the app to read the key from `process.env.REACT_APP_WEATHER_API_KEY` if you switch from hard-coded key.

### Run the App

npm start

text

The app will run at `http://localhost:3000`.

## Project Structure

src/
App.js # Main app component with weather logic and UI
App.css # Styling for the weather app
index.js # React entry point
index.css # Global styles (body background etc.)
reportWebVitals.js
setupTests.js

text

## Future Improvements

- 5-day / hourly forecast  
- Geolocation-based weather  
- Better error messages and loading states  

## License

This project is for learning and practice purposes. Feel free to fork and modify it for your own use.