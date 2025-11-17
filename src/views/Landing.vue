<template>
  <div class="text-center">
    <h1>Welcome to PlayList</h1>
    <p class="lead">Track your favorite games, save scores, and catch the latest gaming news.</p>
    <router-link to="/games" class="btn btn-primary me-2">My Games</router-link>
    <router-link to="/news" class="btn btn-outline-primary">News</router-link>
  </div>
</template>

<script setup>
defineOptions({
  name: 'LandingView'
})
</script>
