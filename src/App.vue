<template>
  <div>
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark">
      <div class="container">
        <a class="navbar-brand">🎮 Game Wishlist</a>
        <div>
          <router-link to="/" class="nav-link d-inline text-white me-3">Home</router-link>
          <router-link to="/api" class="nav-link d-inline text-white me-3">More Games</router-link>
          <router-link to="/about" class="nav-link d-inline text-white">About</router-link>
        </div>
      </div>
    </nav>

    <router-view />
  </div>
</template>
