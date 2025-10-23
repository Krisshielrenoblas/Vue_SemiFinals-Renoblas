<template>
  <form @submit.prevent="submitForm" class="mb-4">
    <div class="row">
      <div class="col-md-3 mb-2">
        <input v-model="title" class="form-control" placeholder="Game Title" required>
      </div>
      <div class="col-md-3 mb-2">
        <input v-model="genre" class="form-control" placeholder="Genre" required>
      </div>
      <div class="col-md-3 mb-2">
        <input v-model="platform" class="form-control" placeholder="Platform" required>
      </div>
      <div class="col-md-3 mb-2">
        <button class="btn btn-primary w-100">Add Game</button>
      </div>
    </div>
  </form>
</template>

<script>
export default {
  name: 'GameForm',
  data() {
    return {
      title: '',
      genre: '',
      platform: ''
    }
  },
  methods: {
    submitForm() {

      const newGame = {
        title: this.title,
        genre: this.genre,
        platform: this.platform,
        favorite: false
      }
      this.$emit('add-game', newGame)


      this.title = ''
      this.genre = ''
      this.platform = ''
    }
  }
}
</script>
