<template>
  <div>
    <h2>User Profile</h2>
    <form @submit.prevent="saveProfile" class="mb-3">
      <div class="mb-2">
        <label class="form-label">Gamer Tag</label>
        <input v-model="profile.tag" class="form-control" required />
      </div>
      <div class="mb-2">
        <label class="form-label">Platform</label>
        <select v-model="profile.platform" class="form-select">
          <option>PC</option>
          <option>Mobile</option>
          <option>PS5</option>
          <option>Xbox</option>
          <option>Switch</option>
        </select>
      </div>
      <div class="mb-2">
        <label class="form-label">Level</label>
        <select v-model="profile.level" class="form-select">
          <option>Rookie</option>
          <option>Intermediate</option>
          <option>Pro</option>
          <option>Legend</option>
        </select>
      </div>
      <div class="mb-2 form-check">
        <input v-model="profile.streamer" class="form-check-input" type="checkbox" id="streamer" />
        <label class="form-check-label" for="streamer">I stream</label>
      </div>
      <button class="btn btn-primary" type="submit">Save Profile</button>
    </form>

    <div class="card">
      <div class="card-body">
        <h5 class="card-title">Preview</h5>
        <p><strong>Tag:</strong> {{ profile.tag }}</p>
        <p><strong>Platform:</strong> {{ profile.platform }}</p>
        <p><strong>Streamer:</strong> {{ profile.streamer ? 'Yes' : 'No' }}</p>
        <p><strong>Level:</strong> {{ profile.level }}</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive } from 'vue'
defineOptions({
  name: 'UserProfile'
})

const KEY = 'playlist-profile'
const initial = JSON.parse(localStorage.getItem(KEY) || '{}')
const profile = reactive({
  tag: initial.tag || '',
  platform: initial.platform || 'PC',
  streamer: initial.streamer || false,
  level: initial.level || 'Rookie'
})

function saveProfile() {
  localStorage.setItem(KEY, JSON.stringify(profile))
  alert('Profile saved locally')
}
</script>
