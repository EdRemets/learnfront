<script setup>
import axios from 'axios';

let res = await axios.get('https://wttr.in/Tallinn?format=j1');
console.log(res);
</script>

<template>
    <pre>{{ res.data }}</pre>
</template>
