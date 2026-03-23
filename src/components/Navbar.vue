<script setup>
import { ref, watch } from 'vue'
import SignupModal from './SignupModal.vue'
import LoginModal from './LoginModal.vue'

const props = defineProps({
  isLoggedIn: Boolean
})

const emit = defineEmits(['login-success', 'logout', 'navigate', 'search-query'])

const searchQuery = ref('')

const handleLoginSuccess = () => {
  emit('login-success')
}

const handleLogout = () => {
  emit('logout')
}

// Watch for search query changes and emit to App.vue
watch(searchQuery, (newVal) => {
  emit('search-query', newVal)
})
</script>

<template>
  <nav class="navbar navbar-expand-lg navbar-light bg-light shadow-sm sticky-top">
    <div class="container">
      
      <!-- Brand -->
      <a @click.prevent="$emit('navigate', isLoggedIn ? 'dashboard' : 'home')" class="navbar-brand fw-bold" href="#" style="cursor: pointer;">MyBlog</a>

      <!-- Toggle button (mobile) -->
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarContent">
        <span class="navbar-toggler-icon"></span>
      </button>

      <!-- Navbar links -->
      <div class="collapse navbar-collapse" id="navbarContent">
        
        <ul class="navbar-nav me-auto mb-2 mb-lg-0">
          <li class="nav-item">
            <a @click.prevent="$emit('navigate', isLoggedIn ? 'dashboard' : 'home')" class="nav-link active" href="#" style="cursor: pointer;">Home</a>
          </li>
        </ul>

        <!-- Search bar -->
        <form class="d-flex me-3" @submit.prevent>
          <input 
            v-model="searchQuery"
            class="form-control me-2 form-control-sm" 
            type="search" 
            placeholder="Search post/articles..."
          >
          <button class="btn btn-outline-primary btn-sm" type="submit">Search</button>
        </form>

        <!-- Auth buttons -->
        <div v-if="!isLoggedIn">
          <button class="btn btn-outline-secondary btn-sm me-2" data-bs-toggle="modal" data-bs-target="#loginModal">Login</button>
          <button class="btn btn-primary btn-sm" data-bs-toggle="modal" data-bs-target="#signupModal">Sign Up</button>
        </div>
        
        <!-- Logged in view -->
        <div v-else class="d-flex align-items-center">
          <div class="me-3 d-none d-md-block small fw-bold text-muted">John Doe</div>
          <button @click="handleLogout" class="btn btn-outline-danger btn-sm">Logout</button>
        </div>

      </div>
    </div>
  </nav>

  <SignupModal />
  <LoginModal @login-success="handleLoginSuccess" />
</template>

<style scoped></style>
