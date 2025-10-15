# Weather Dashboard

## Overview
The Weather Dashboard is a Vue.js application that fetches real-time weather data from an external API and displays it in a user-friendly interface. The application allows users to view current weather conditions for a specified location.

## Features
- Real-time weather data fetching
- User-friendly interface
- Responsive design
- Easy to use and extend

## Project Structure
```
M.Sc IT
└── weather-dashboard
    ├── src
    │   ├── components
    │   │   └── WeatherWidget.vue
    │   ├── services
    │   │   └── weatherApi.js
    │   ├── App.vue
    │   └── main.js
    ├── public
    │   └── index.html
    ├── package.json
    └── README.md
```

## Setup Instructions
1. Clone the repository:
   ```
   git clone <repository-url>
   ```
2. Navigate to the project directory:
   ```
   cd weather-dashboard
   ```
3. Install the dependencies:
   ```
   npm install
   ```
4. Run the application:
   ```
   npm run serve
   ```
5. Open your browser and go to `http://localhost:8080` to view the application.

## Usage
- Enter a location in the input field to fetch the current weather data.
- The weather information will be displayed in the Weather Widget.

## API
The application interacts with a weather API to fetch real-time data. Ensure you have the necessary API key and update the `weatherApi.js` file with your credentials.

## Contributing
Contributions are welcome! Please open an issue or submit a pull request for any enhancements or bug fixes.

## License
This project is licensed under the MIT License. See the LICENSE file for details.