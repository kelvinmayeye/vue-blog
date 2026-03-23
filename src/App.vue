<script setup>
import { ref } from 'vue'
import Navbar from './components/Navbar.vue'
import Home from './pages/Home.vue'
import Dashboard from './pages/Dashboard.vue'
import CreatePost from './pages/CreatePost.vue'
import CreateCategory from './pages/CreateCategory.vue'

const isLoggedIn = ref(false)
const currentPage = ref('home') // home, dashboard, create-post, create-category
const searchQuery = ref('')

const setLoginState = (state) => {
  isLoggedIn.value = state
  currentPage.value = state ? 'dashboard' : 'home'
}

const navigateTo = (page) => {
  currentPage.value = page
}

const handleSearch = (query) => {
  searchQuery.value = query
  // Automatically switch to home if searching from dashboard? 
  // User might want to stay on dashboard but see filtered posts?
  // Let's keep it simple: if searching, show home (the feed).
  if (query.length >= 2 && currentPage.value !== 'home') {
    currentPage.value = 'home'
  }
}
</script>

<template>
  <Navbar 
    :isLoggedIn="isLoggedIn" 
    @login-success="setLoginState(true)" 
    @logout="setLoginState(false)"
    @navigate="navigateTo"
    @search-query="handleSearch"
  />
  
  <main>
    <!-- Public Home -->
    <div v-if="currentPage === 'home'">
      <Home :searchQuery="searchQuery" />
    </div>

    <!-- Protected Dashboard -->
    <div v-else-if="currentPage === 'dashboard'">
      <Dashboard @navigate="navigateTo" />
    </div>

    <!-- Create Post Page -->
    <div v-else-if="currentPage === 'create-post'">
      <CreatePost @back="navigateTo('dashboard')" />
    </div>

    <!-- Create Category Page -->
    <div v-else-if="currentPage === 'create-category'">
      <CreateCategory @back="navigateTo('dashboard')" />
    </div>
  </main>
</template>

<style scoped>
main {
  min-height: calc(100vh - 56px);
  background-color: #f4f7f6;
}
</style>
