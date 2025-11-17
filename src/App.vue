<template>
  <div class="app-shell">
    <game-nav :brand="brand" :links="links" @updateLinks="handleUpdateLinks" />
    <main class="container my-4">
      <router-view />
    </main>
    <game-footer :text="footerText" />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import GameNav from './components/GameNav.vue'
import GameFooter from './components/GameFooter.vue'

const brand = 'PlayList'
const links = ref([
  { name: 'Home', to: '/' },
  { name: 'My Games', to: '/games' },
  { name: 'News', to: '/news' },
  { name: 'Profile', to: '/profile' },
])

const footerText = 'PlayList — for online gamers'

function handleUpdateLinks(newLinks) {
  links.value = newLinks
}
</script>
