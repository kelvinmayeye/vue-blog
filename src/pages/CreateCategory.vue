<script setup>
import { ref } from 'vue'

const emit = defineEmits(['back'])

const categoryForm = ref({
  name: '',
  description: ''
})

const handleCreateCategory = () => {
  console.log("Category created:", categoryForm.value)
  alert("Category '" + categoryForm.value.name + "' added successfully!")
  emit('back')
}
</script>

<template>
  <div class="container py-5">
    <div class="row justify-content-center">
      <div class="col-md-6">
        <div class="card border-0 shadow-sm rounded-3">
          <div class="card-header bg-white border-0 pt-4 px-4 d-flex justify-content-between align-items-center">
            <h3 class="fw-bold mb-0">Add New Category</h3>
            <button @click="$emit('back')" class="btn btn-outline-secondary btn-sm">Cancel</button>
          </div>
          <div class="card-body p-4">
            <form @submit.prevent="handleCreateCategory">
              <div class="mb-3">
                <label class="form-label fw-bold small">Category Name</label>
                <input v-model="categoryForm.name" type="text" class="form-control" placeholder="e.g. Technology" required>
              </div>

              <div class="mb-4">
                <label class="form-label fw-bold small">Description (Optional)</label>
                <textarea v-model="categoryForm.description" class="form-control" rows="3" placeholder="What is this category about?"></textarea>
              </div>

              <div class="d-grid">
                <button type="submit" class="btn btn-success btn-lg fw-bold">Save Category</button>
              </div>
            </form>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.form-control {
  padding: 0.75rem 1rem;
  border-radius: 10px;
  border: 1px solid #e0e0e0;
}

.form-control:focus {
  box-shadow: 0 0 0 4px rgba(25, 135, 84, 0.1);
  border-color: #198754;
}

.btn-success {
  padding: 0.8rem;
  border-radius: 10px;
}
</style>
