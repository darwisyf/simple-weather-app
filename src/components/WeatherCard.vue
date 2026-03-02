<template>
  <div
    class="mx-auto max-w-2xl bg-cyan-800 rounded-3xl p-3 border-white border-3 text-white mt-10"
  >
    <div v-if="loading" class="text-5xl my-8">
      <div>
        <Icon icon="svg-spinners:gooey-balls-2" class="text-center w-full" />
      </div>
    </div>

    <div v-else-if="error">
      {{ error }}
    </div>

    <div v-else-if="weather" class="flex flex-col items-stretch mb-8">
      <div class="text-center text-sm p-4">
        <!-- Location -->
        <h3>{{ weather.city }}, {{ weather.country }}</h3>
      </div>

      <div class="h-24 flex justify-between items-center text-center mx-10">
        <div>
          <!-- Current Icon -->
          <Icon
            :icon="weatherIcon(weather.weather_code)"
            class="w-full text-[100px] text-center"
          />
          <p>{{ weather.weather_desc }}</p>
        </div>
        <div class="text-3xl">
          <!-- Temperature -->
          <p>{{ weather.temperature }}°C</p>
        </div>
        <div class="text-lg text-start ml-6">
          <!-- Right Stats -->
          <p class="my-0.5">Wind: {{ weather.wind_speed }} km/h</p>
          <p class="my-0.5">Precipitation: {{ weather.precip }} mm</p>
          <p class="my-0.5">Pressure: {{ weather.pressure }} mb</p>
        </div>
      </div>

      <div class="flex justify-evenly mt-16 text-center">
        <div>
          <Icon icon="meteocons:sunrise-fill" class="w-full text-5xl" />
          <p>Sunrise</p>
          <p>{{ weather.sunrise }}</p>
        </div>
        <div>
          <Icon icon="meteocons:sunset-fill" class="w-full text-5xl" />
          <p>Sunset</p>
          <p>{{ weather.sunset }}</p>
        </div>
        <div>
          <Icon icon="meteocons:moonrise-fill" class="w-full text-5xl" />
          <p>Moonrise</p>
          <p>{{ weather.moonrise }}</p>
        </div>
        <div>
          <Icon icon="meteocons:moonset-fill" class="w-full text-5xl" />
          <p>Moonset</p>
          <p>{{ weather.moonset }}</p>
        </div>
      </div>
    </div>

    <div v-else class="max-w-md mx-auto text-center my-8">
      <h2>Weather App by Wishy</h2>
      <p>
        For now you can only see current weather information. Search for your
        city in the searchbar...
      </p>
    </div>
  </div>
</template>
<script setup>
import { Icon } from "@iconify/vue";
import { weatherIcon } from "../utils/weatherIcon";

const props = defineProps({
  weather: Object,
  loading: Boolean,
  error: String,
});
</script>
