<script setup>
import axios from 'axios';
import { ref } from 'vue';
import WeatherCard from '../components/WeatherCard.vue';

const cityName = ref('Tallinn');
const location = ref(null);
const weather = ref(null);
const loading = ref(false);
const errorMessage = ref('');

async function searchWeather() {
    const searchTerm = cityName.value.trim();

    if (searchTerm.length === 0) {
        location.value = null;
        weather.value = null;
        errorMessage.value = 'Enter a city name.';
        return;
    }

    loading.value = true;
    errorMessage.value = '';

    const response = await axios.get(`https://wttr.in/${searchTerm}?format=j1`).catch(() => null);
    loading.value = false;

    if (response === null) {
        location.value = null;
        weather.value = null;
        errorMessage.value = `Could not load weather for “${searchTerm}”.`;
        return;
    }

    location.value = response.data.nearest_area[0];
    weather.value = response.data.current_condition[0];
}
</script>

<template>
    <section>
        <form class="field has-addons mb-5" @submit.prevent="searchWeather">
            <div class="control is-expanded">
                <input
                    id="weather-city"
                    v-model="cityName"
                    class="input"
                    type="search"
                    aria-label="City name"
                    placeholder="Tallinn"
                />
            </div>
            <div class="control">
                <button class="button is-primary" type="submit" :disabled="loading">
                    Search
                </button>
            </div>
        </form>

        <div v-if="loading" class="notification is-info is-light" role="status">
            Loading weather…
        </div>

        <div v-if="errorMessage" class="notification is-danger is-light" role="alert">
            {{ errorMessage }}
        </div>

        <WeatherCard v-if="location && weather" :location="location" :weather="weather" />
    </section>
</template>
