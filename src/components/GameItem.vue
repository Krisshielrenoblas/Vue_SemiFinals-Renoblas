<template>
  <div class="col-md-4 mb-3">
    <div class="card h-100" :class="{ 'border-warning': game.favorite }">
      <div class="card-body">
        <h5 class="card-title">{{ game.title }}</h5>
        <p class="card-text">{{ game.genre }} | {{ game.platform }}</p>
        <button class="btn btn-outline-warning btn-sm me-2" @click="$emit('toggle-favorite', game.id)">
          {{ game.favorite ? '★ Unfavorite' : '☆ Favorite' }}
        </button>
        <button class="btn btn-outline-danger btn-sm" @click="$emit('delete-game', game.id)">
          🗑 Delete
        </button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'GameItem',
  props: {
    game: Object
  }
}
</script>

<style scoped>
.card.border-warning {
  border-width: 3px;
}
</style>
