<script setup>
import { ref, computed } from 'vue'

const signupForm = ref({
  fullname: '',
  username: '',
  email: '',
  phone: '',
  address: '',
  password: '',
  confirmPassword: ''
})

// Validation Rules
const passwordValidation = computed(() => {
  const p = signupForm.value.password
  return {
    length: p.length >= 8,
    uppercase: /[A-Z]/.test(p),
    number: /[0-9]/.test(p),
    special: /[!@#$%^&*(),.?":{}|<>]/.test(p)
  }
})

const isPasswordMatching = computed(() => {
  return signupForm.value.password !== '' && 
         signupForm.value.password === signupForm.value.confirmPassword
})

const isFormValid = computed(() => {
  const v = passwordValidation.value
  return v.length && v.uppercase && v.number && v.special && isPasswordMatching.value
})

const handleSignup = () => {
  if (!isFormValid.value) {
    alert("Please fix the validation errors before signing up.")
    return
  }
  console.log("Signup success:", signupForm.value)
  alert("Sign up successful for " + signupForm.value.fullname)
  
  // Clear form
  signupForm.value = {
    fullname: '',
    username: '',
    email: '',
    phone: '',
    address: '',
    password: '',
    confirmPassword: ''
  }
}
</script>

<template>
  <div class="modal fade" id="signupModal" tabindex="-1" aria-labelledby="signupModalLabel" aria-hidden="true">
    <div class="modal-dialog modal-dialog-centered">
      <div class="modal-content">
        <div class="modal-header">
          <h5 class="modal-title fw-bold" id="signupModalLabel">Create an Account</h5>
          <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
        </div>
        <div class="modal-body p-4">
          <form @submit.prevent="handleSignup">
            <div class="mb-3">
              <label class="form-label small fw-bold">Full Name</label>
              <input v-model="signupForm.fullname" type="text" class="form-control form-control-sm" placeholder="John Doe" required>
            </div>
            
            <div class="mb-3">
              <label class="form-label small fw-bold">Username</label>
              <input v-model="signupForm.username" type="text" class="form-control form-control-sm" placeholder="johndoe123" required>
            </div>

            <div class="mb-3">
              <label class="form-label small fw-bold">Email Address</label>
              <input v-model="signupForm.email" type="email" class="form-control form-control-sm" placeholder="john@example.com" required>
            </div>

            <div class="mb-3">
              <label class="form-label small fw-bold">Phone Number</label>
              <input v-model="signupForm.phone" type="tel" class="form-control form-control-sm" placeholder="+1 (555) 000-0000" required>
            </div>

            <div class="mb-3">
              <label class="form-label small fw-bold">Physical Address</label>
              <textarea v-model="signupForm.address" class="form-control form-control-sm" rows="2" placeholder="123 Main St, City, Country" required></textarea>
            </div>

            <div class="row">
              <div class="col-md-6 mb-2">
                <label class="form-label small fw-bold">Password</label>
                <input v-model="signupForm.password" type="password" class="form-control form-control-sm" placeholder="•••••••••" required>
              </div>
              <div class="col-md-6 mb-2">
                <label class="form-label small fw-bold">Confirm Password</label>
                <input v-model="signupForm.confirmPassword" type="password" class="form-control form-control-sm" placeholder="•••••••••" required>
              </div>
            </div>

            <!-- Real-time Validation UI -->
            <div class="password-requirements mb-3 p-3 bg-light rounded shadow-sm">
              <p class="small fw-bold mb-2 text-muted uppercase">Password Security:</p>
              <div class="requirement-item" :class="{ 'text-success': passwordValidation.length, 'text-muted': !passwordValidation.length }">
                <span class="me-2">{{ passwordValidation.length ? '✅' : '⚪' }}</span> At least 8 characters
              </div>
              <div class="requirement-item" :class="{ 'text-success': passwordValidation.uppercase, 'text-muted': !passwordValidation.uppercase }">
                <span class="me-2">{{ passwordValidation.uppercase ? '✅' : '⚪' }}</span> One uppercase letter
              </div>
              <div class="requirement-item" :class="{ 'text-success': passwordValidation.number, 'text-muted': !passwordValidation.number }">
                <span class="me-2">{{ passwordValidation.number ? '✅' : '⚪' }}</span> One number
              </div>
              <div class="requirement-item" :class="{ 'text-success': passwordValidation.special, 'text-muted': !passwordValidation.special }">
                <span class="me-2">{{ passwordValidation.special ? '✅' : '⚪' }}</span> One special character
              </div>
              <hr class="my-2">
              <div class="requirement-item" :class="{ 'text-success': isPasswordMatching, 'text-muted': !isPasswordMatching }">
                <span class="me-2">{{ isPasswordMatching ? '✅' : '⚪' }}</span> Passwords match
              </div>
            </div>

            <div class="d-grid mt-3">
              <button type="submit" class="btn btn-primary btn-lg" :disabled="!isFormValid">Sign Up</button>
            </div>
          </form>
        </div>
        <div class="modal-footer justify-content-center border-0 pb-4">
          <p class="small text-muted mb-0">Already have an account? <a href="#" class="text-decoration-none" data-bs-dismiss="modal">Login</a></p>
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
  padding: 0.75rem 1rem;
  border-radius: 8px;
  border: 1px solid #e0e0e0;
}

.form-control:focus {
  box-shadow: 0 0 0 4px rgba(13, 110, 253, 0.1);
  border-color: #0d6efd;
}

.btn-primary {
  padding: 0.75rem;
  border-radius: 8px;
  font-weight: 600;
}

.password-requirements {
  font-size: 0.85rem;
  border: 1px solid #eee;
}

.requirement-item {
  display: flex;
  align-items: center;
  margin-bottom: 2px;
  transition: all 0.3s ease;
}

.text-success {
  font-weight: 500;
}
</style>
