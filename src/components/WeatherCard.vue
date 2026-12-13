<script setup>
defineProps(['location', 'weather']);
</script>

<template>
    <article class="card">
        <div class="card-content">
            <h2 class="title is-4">
                {{ location.areaName[0].value }}, {{ location.country[0].value }}
            </h2>
            <p class="title is-2">{{ weather.temp_C }}°C</p>
            <p class="subtitle is-5">{{ weather.weatherDesc[0].value }}</p>
        </div>
    </article>
</template>
