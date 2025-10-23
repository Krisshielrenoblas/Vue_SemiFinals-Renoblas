<template>
  <div class="container mt-4">
    <h2>🎮 Trending Games (Fetched from API)</h2>
    <div v-if="loading">Loading...</div>
    <div class="row" v-else>
      <div v-for="game in games" :key="game.id" class="col-md-4 mb-3">
        <div class="card h-100">
          <img :src="game.background_image" class="card-img-top" alt="">
          <div class="card-body">
            <h5>{{ game.name }}</h5>
            <p>Rating: {{ game.rating }}</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const games = ref([])
const loading = ref(true)

onMounted(async () => {
  const res = await fetch('https://api.rawg.io/api/games?key=YOUR_API_KEY&page_size=6')
  const data = await res.json()
  games.value = data.results
  loading.value = false
})
</script>
