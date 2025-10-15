<template>
  <div id="app">
    <h1>Weather Dashboard</h1>
    <WeatherWidget />
  </div>
</template>

<script>
import WeatherWidget from './components/WeatherWidget.vue';

export default {
  name: 'App',
  components: {
    WeatherWidget
  }
};
</script>

<style>
#app {
  text-align: center;
  margin-top: 50px;
}

h1 {
  font-size: 2.5em;
  color: #333;
}
</style>