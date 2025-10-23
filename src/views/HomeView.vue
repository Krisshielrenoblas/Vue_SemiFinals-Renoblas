<template>
  <div class="container mt-4">
    <h2 class="mb-3">🎮 My Game Wishlist</h2>

    <GameForm @add-game="addGame" />


    <GameList
      :games="games"
      @delete-game="deleteGame"
      @toggle-favorite="toggleFavorite"
    />
  </div>
</template>

<script>

import GameForm from '../components/GameForm.vue'
import GameList from '../components/GameList.vue'

export default {
  name: 'HomeView',
  components: { GameForm, GameList },
  data() {
    return {
      games: []
    }
  },
  mounted() {

    const stored = localStorage.getItem('games')
    if (stored) this.games = JSON.parse(stored)
  },
  methods: {
    addGame(newGame) {

      newGame.id = Date.now()
      this.games.push(newGame)
      this.saveGames()
    },
    deleteGame(id) {

      this.games = this.games.filter(g => g.id !== id)
      this.saveGames()
    },
    toggleFavorite(id) {

      const game = this.games.find(g => g.id === id)
      if (game) game.favorite = !game.favorite
      this.saveGames()
    },
    saveGames() {

      localStorage.setItem('games', JSON.stringify(this.games))
    }
  }
}
</script>
