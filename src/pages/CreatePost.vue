<script setup>
import { ref } from 'vue'

const emit = defineEmits(['back'])

const postForm = ref({
  title: '',
  category: '',
  image: '',
  content: ''
})

const categories = ref(['Technology', 'Travel', 'Food', 'Lifestyle', 'Fashion'])

const handleCreatePost = () => {
  console.log("Post created:", postForm.value)
  alert("Post '" + postForm.value.title + "' created successfully!")
  emit('back')
}
</script>

<template>
  <div class="container py-5">
    <div class="row justify-content-center">
      <div class="col-lg-8">
        <div class="card border-0 shadow-sm rounded-3">
          <div class="card-header bg-white border-0 pt-4 px-4 d-flex justify-content-between align-items-center">
            <h3 class="fw-bold mb-0">Create New Post</h3>
            <button @click="$emit('back')" class="btn btn-outline-secondary btn-sm">Cancel</button>
          </div>
          <div class="card-body p-4">
            <form @submit.prevent="handleCreatePost">
              <div class="mb-3">
                <label class="form-label fw-bold small">Post Title</label>
                <input v-model="postForm.title" type="text" class="form-control" placeholder="Enter an engaging title" required>
              </div>

              <div class="row mb-3">
                <div class="col-md-6">
                  <label class="form-label fw-bold small">Category</label>
                  <select v-model="postForm.category" class="form-select" required>
                    <option value="" disabled selected>Select a category</option>
                    <option v-for="cat in categories" :key="cat" :value="cat">{{ cat }}</option>
                  </select>
                </div>
                <div class="col-md-6">
                  <label class="form-label fw-bold small">Cover Image URL</label>
                  <input v-model="postForm.image" type="url" class="form-control" placeholder="https://example.com/image.jpg">
                </div>
              </div>

              <div class="mb-4">
                <label class="form-label fw-bold small">Content</label>
                <textarea v-model="postForm.content" class="form-control" rows="8" placeholder="Write your story here..." required></textarea>
              </div>

              <div class="d-grid">
                <button type="submit" class="btn btn-primary btn-lg fw-bold">Publish Post</button>
              </div>
            </form>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.form-control, .form-select {
  padding: 0.75rem 1rem;
  border-radius: 10px;
  border: 1px solid #e0e0e0;
}

.form-control:focus, .form-select:focus {
  box-shadow: 0 0 0 4px rgba(13, 110, 253, 0.1);
  border-color: #0d6efd;
}

.card {
  transition: transform 0.3s ease;
}

.btn-primary {
  padding: 0.8rem;
  border-radius: 10px;
}
</style>
