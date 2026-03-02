<template>
  <Search @search="fetchWeather" :error="errorMessage" />
  <WeatherCard :weather="weatherData" :loading="isLoading" />
</template>
<script setup>
import axios from "axios";
import WeatherCard from "../components/WeatherCard.vue";
import Search from "../components/Search.vue";
import { ref } from "vue";

const key = "11bb2b6f9c7eca01045069a79d610568";

const weatherData = ref(null);
const errorMessage = ref(null);
const isLoading = ref(false);

const fetchWeather = async (city) => {
  if (!city) {
    weatherData.value = null;
    return;
  }

  try {
    isLoading.value = true;
    errorMessage.value = null;

    const res = await axios.get(
      `https://api.weatherstack.com/current?access_key=${key}&query=${city}`,
    );

    weatherData.value = {
      city: res.data.location.name,
      country: res.data.location.country,
      weather_code: res.data.current.weather_code,
      weather_desc: res.data.current.weather_descriptions[0],
      temperature: res.data.current.temperature,
      wind_speed: res.data.current.wind_speed,
      precip: res.data.current.precip,
      pressure: res.data.current.pressure,
      sunrise: res.data.current.astro.sunrise,
      sunset: res.data.current.astro.sunset,
      moonrise: res.data.current.astro.moonrise,
      moonset: res.data.current.astro.moonset,
    };
  } catch (error) {
    errorMessage.value = "Something went wrong.";
    weatherData.value = null;
  } finally {
    isLoading.value = false;
  }
};
</script>
