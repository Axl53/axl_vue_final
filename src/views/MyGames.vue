<template>
  <div>
    <div class="d-flex justify-content-between align-items-center mb-3">
      <h2>My Games</h2>
      <div>
        <button class="btn btn-sm btn-outline-secondary me-1" @click="randomSuggest">Suggest Game</button>
        <button class="btn btn-sm btn-danger" @click="clearAll">Clear All</button>
      </div>
    </div>

    <!-- Form to add/edit games -->
    <form @submit.prevent="saveGame" class="mb-3">
      <div class="row g-2">
        <div class="col-md-4">
          <input v-model="form.title" required class="form-control" placeholder="Game title" />
        </div>
        <div class="col-md-3">
          <input v-model="form.genre" class="form-control" placeholder="Genre" />
        </div>
        <div class="col-md-3">
          <input v-model="form.image" class="form-control" placeholder="Image URL (optional)" />
        </div>
        <div class="col-md-2 d-grid">
          <button class="btn btn-success" type="submit">{{ editingId ? 'Update' : 'Add' }}</button>
        </div>
      </div>
    </form>

    <!-- Filter games -->
    <div class="mb-3">
      <input v-model="filter" class="form-control" placeholder="Filter games" />
    </div>

    <div v-if="games.length === 0" class="alert alert-info">No games yet — add your favorites!</div>

    <!-- Games list -->
    <div class="row">
      <game-card
        v-for="g in filtered"
        :key="g.id"
        :game="g"
        @edit="startEdit"
        @delete="removeGame"
        @toggle-fav="toggleFavorite"
      />
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, watch, computed } from 'vue'
import GameCard from '../components/GameCard.vue'

const STORAGE = 'playlist-games'
const suggestList = [
  { title: 'Apex Legends', genre: 'Battle Royale' },
  { title: 'Valorant', genre: 'FPS' },
  { title: 'Genshin Impact', genre: 'Action RPG' },
  { title: 'League of Legends', genre: 'MOBA' },
]

const games = ref([])
const filter = ref('')
const editingId = ref(null)
const form = reactive({ title: '', genre: '', image: '' })

// Load saved games from localStorage
function load() {
  const raw = localStorage.getItem(STORAGE)
  if (raw) games.value = JSON.parse(raw)
}
load()

// Watch for changes to save to localStorage
watch(games, (nv) => localStorage.setItem(STORAGE, JSON.stringify(nv)), { deep: true })

// Computed filtered games
const filtered = computed(() => {
  const f = filter.value.trim().toLowerCase()
  if (!f) return games.value
  return games.value.filter(g => g.title.toLowerCase().includes(f) || (g.genre || '').toLowerCase().includes(f))
})

// CRUD functions
function saveGame() {
  if (editingId.value) {
    const idx = games.value.findIndex(x => x.id === editingId.value)
    if (idx !== -1) {
      games.value[idx].title = form.title
      games.value[idx].genre = form.genre
      games.value[idx].image = form.image
    }
    editingId.value = null
  } else {
    const newGame = { id: Date.now(), title: form.title, genre: form.genre, image: form.image, favorite: false }
    games.value.unshift(newGame)
  }
  form.title = ''
  form.genre = ''
  form.image = ''
}

function startEdit(g) {
  editingId.value = g.id
  form.title = g.title
  form.genre = g.genre
  form.image = g.image
}

function removeGame(id) {
  games.value = games.value.filter(g => g.id !== id)
}

function toggleFavorite(id) {
  const idx = games.value.findIndex(g => g.id === id)
  if (idx !== -1) games.value[idx].favorite = !games.value[idx].favorite
}

function clearAll() {
  if (confirm('Clear all saved games?')) games.value = []
}

function randomSuggest() {
  const s = suggestList[Math.floor(Math.random() * suggestList.length)]
  form.title = s.title
  form.genre = s.genre
}
</script>
