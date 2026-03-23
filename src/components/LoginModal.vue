<script setup>
import { ref } from 'vue'

const loginForm = ref({
  username: '',
  password: ''
})

const emit = defineEmits(['login-success'])

const handleLogin = () => {
  // Mock login success
  emit('login-success')
  
  // Clear form
  loginForm.value = {
    username: '',
    password: ''
  }
}
</script>

<template>
  <div class="modal fade" id="loginModal" tabindex="-1" aria-labelledby="loginModalLabel" aria-hidden="true">
    <div class="modal-dialog modal-sm modal-dialog-centered">
      <div class="modal-content">
        <div class="modal-header">
          <h5 class="modal-title fw-bold" id="loginModalLabel">Login</h5>
          <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
        </div>
        <div class="modal-body p-4">
          <form @submit.prevent="handleLogin">
            <div class="mb-3">
              <label class="form-label small fw-bold">Username</label>
              <input v-model="loginForm.username" type="text" class="form-control form-control-sm" placeholder="Username" required>
            </div>
            
            <div class="mb-3">
              <label class="form-label small fw-bold">Password</label>
              <input v-model="loginForm.password" type="password" class="form-control form-control-sm" placeholder="•••••••••" required>
            </div>

            <div class="d-grid mt-4">
              <button type="submit" class="btn btn-primary" data-bs-dismiss="modal">Login</button>
            </div>
          </form>
        </div>
        <div class="modal-footer justify-content-center border-0 pb-4">
          <p class="small text-muted mb-0">Don't have an account? <a href="#" class="text-decoration-none" data-bs-toggle="modal" data-bs-target="#signupModal">Sign Up</a></p>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.modal-content {
  border-radius: 15px;
  border: none;
  box-shadow: 0 10px 30px rgba(0,0,0,0.1);
}

.form-control {
  border-radius: 8px;
  border: 1px solid #e0e0e0;
}

.form-control:focus {
  box-shadow: 0 0 0 4px rgba(13, 110, 253, 0.1);
  border-color: #0d6efd;
}

.btn-primary {
  padding: 0.6rem;
  border-radius: 8px;
  font-weight: 600;
}
</style>
