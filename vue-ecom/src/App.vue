<script setup>
import { RouterLink, RouterView } from 'vue-router'
import './App.css'
</script>

<template>
  <header class="header">
    <nav class="nav">
      <RouterLink to="/">Home</RouterLink>
      <RouterLink to="/orders">Orders</RouterLink>
    </nav>
  </header>
  <main>
    <RouterView />
  </main>
</template>
