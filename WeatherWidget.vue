<template>
  <div class="weather-widget">
    <h2>Weather Dashboard</h2>
    <input v-model="location" placeholder="Enter location" />
    <button @click="getWeather">Get Weather</button>
    
    <div v-if="weatherData">
      <h3>{{ weatherData.name }}</h3>
      <p>Temperature: {{ weatherData.main.temp }} °C</p>
      <p>Weather: {{ weatherData.weather[0].description }}</p>
    </div>
    
    <div v-if="error">{{ error }}</div>
  </div>
</template>

<script>
import { fetchWeatherData } from '../services/weatherApi';

export default {
  data() {
    return {
      location: '',
      weatherData: null,
      error: null,
    };
  },
  methods: {
    async getWeather() {
      this.error = null;
      try {
        const data = await fetchWeatherData(this.location);
        this.weatherData = data;
      } catch (err) {
        this.error = 'Failed to fetch weather data. Please try again.';
      }
    },
  },
};
</script>

<style scoped>
.weather-widget {
  border: 1px solid #ccc;
  padding: 16px;
  border-radius: 8px;
  text-align: center;
}
input {
  margin-bottom: 8px;
}
</style>