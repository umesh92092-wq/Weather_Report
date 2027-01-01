# 🌦️ Python Weather Application

A simple and user-friendly **Weather Application** developed using Python and Tkinter. This desktop application allows users to search for any city and get its current weather information in real time using the Open-Meteo API.

## 🚀 Features

- 🔍 Search weather information by city name.
- 🌡️ Display current temperature in Celsius (°C).
- 🌤️ Show current weather conditions.
- 🌡️ Display feels-like temperature.
- 💧 Show relative humidity percentage.
- 💨 Display wind speed in km/h.
- 🖥️ Simple and user-friendly graphical interface.
- ⚠️ Handles invalid city names and connection errors.
- 🌐 Real-time weather data without requiring an API key.

## 🛠️ Technologies Used

- **Python 3** – Main programming language.
- **Tkinter** – Graphical User Interface (GUI).
- **Requests** – To send HTTP requests and retrieve API data.
- **Open-Meteo Geocoding API** – To find city coordinates.
- **Open-Meteo Weather API** – To retrieve current weather information.

## 📂 Project Structure

```text
Python-Weather-Project/
│
├── weather.py
│   └── Main Python application
│
├── requirements.txt
│   └── Required Python dependencies
│
└── README.md
    └── Project documentation
```

## ⚙️ Installation & Setup

Follow these steps to run the project on your local machine.

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Directory

```bash
cd Python-Weather-Project
```

### 3. Install Required Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Application

```bash
python weather.py
```

## 📖 How to Use

1. Run the Python application.
2. Enter the name of the city in the search box.
3. Click on the **Get Weather** button.
4. The application fetches the latest available weather information.
5. View the following details:
   - City Name and Country
   - Weather Condition
   - Temperature
   - Feels Like Temperature
   - Humidity
   - Wind Speed

## 🌐 API Integration

This project uses the **Open-Meteo API** to retrieve weather information.

**1. Geocoding API**

Used to search for a city and retrieve its latitude and longitude.

https://geocoding-api.open-meteo.com/v1/search

**2. Weather Forecast API**

Used to fetch current weather details based on the city's geographical coordinates.

https://api.open-meteo.com/v1/forecast

**Note:** An active internet connection is required to fetch weather information. No API key is required.

## 📦 Requirements

- Python 3.x
- Requests library (2.31.0 or above)
- Tkinter (Python GUI library)

## ⚠️ Error Handling

The application handles different situations:

- **Empty Input:** Displays a warning when no city name is entered.
- **Invalid City:** Displays an error if the entered city is not found.
- **Connection Error:** Displays an error if the internet connection or API request fails.
- **Data Error:** Handles missing or unreadable weather data.

## 👨‍💻 Author

**Umesh Mali**

Developed as a Python project to practice Python programming, GUI development, API integration, and real-time data handling.

---

⭐ If you like this project, don't forget to give it a star!
