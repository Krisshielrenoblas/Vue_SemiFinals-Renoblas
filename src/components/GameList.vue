<template>
  <div class="row">
    <GameItem
      v-for="game in games"
      :key="game.id"
      :game="game"
      @delete-game="$emit('delete-game', game.id)"
      @toggle-favorite="$emit('toggle-favorite', game.id)"
    />
  </div>
</template>

<script>
import GameItem from './GameItem.vue'

export default {
  name: 'GameList',
  components: { GameItem },
  props: {
    games: Array
  }
}
</script>
