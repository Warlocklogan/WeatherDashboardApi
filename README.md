## 🚀 Project Overview

> This repository contains the **backend API** for the `WeatherDashboard` project. It is written in **Go** and exposes RESTful endpoints for fetching and serving weather-related data to the **Svelte-based frontend**.

## ✨ Key Features

- **Weather Data Endpoints:** Provides access to current and forecast weather information.
- **Efficient Processing:** Built with Go for high performance and concurrency.
- **Configurable:** Uses environment variables for API keys and port configuration.
- **Clear Structure:** Organized structure for easy maintainability and scaling.

## 🛠️ Technologies Used

- **Backend:** [Go (Golang)](https://go.dev/)
- **External Data:** Uses the [OpenWeatherMap](https://openweathermap.org/) API.
- **Routing/Framework:** [Gin Gonic](https://gin-gonic.com/).

## ⚙️ Getting Started

### Prerequisites

- Go **1.25.4 or higher** installed.

### Setup and Running Locally

1.  **Clone the repository:**

    ```bash
    git clone https://github.com/Warlocklogan/WeatherDashboardApi.git
    cd WeatherDashboardApi
    ```

2.  **Configure Environment Variables:**

    - Create a `.env` file or set environment variables for your API key and port.

    ```
    # Example .env content
    PORT=8080
    WEATHER_API_KEY=your_secret_api_key_here
    ```

3.  **Run the application:**

    ```bash
    go run main.go
    # or build and run:
    # go build -o weatherapi
    # ./weatherapi
    ```

### 🔗 Related Project

- **Frontend Repository:** [WeatherDashboard](https://github.com/Warlocklogan/WeatherDashboard)
