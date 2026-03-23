<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  searchQuery: {
    type: String,
    default: ''
  }
})

const posts = ref([
  { 
    id: 1, 
    user: 'john_doe', 
    caption: 'Amazing view today! 🌅', 
    image: 'https://picsum.photos/600/400?random=1',
    likes: 124,
    time: '2 minutes ago',
    hashtags: ['#nature', '#view', '#peace'],
    comments: [
      { id: 1, user: 'sarah_tech', text: 'Stunning capture!' },
      { id: 2, user: 'travel_guy', text: 'Where is this?' }
    ]
  },
  { 
    id: 2, 
    user: 'sarah_tech', 
    caption: 'Coding late night 💻', 
    image: 'https://picsum.photos/600/400?random=2',
    likes: 89,
    time: '15 minutes ago',
    hashtags: ['#coding', '#javascript', '#vuejs'],
    comments: [
      { id: 1, user: 'john_doe', text: 'Keep grinding! 🚀' }
    ]
  },
  { 
    id: 3, 
    user: 'travel_guy', 
    caption: 'Beach vibes 🌊', 
    image: 'https://picsum.photos/600/400?random=3',
    likes: 256,
    time: '1 hour ago',
    hashtags: ['#travel', '#beach', '#ocean'],
    comments: []
  },
  { 
    id: 4, 
    user: 'foodie_life', 
    caption: 'Best meal ever 🍔', 
    image: 'https://picsum.photos/600/400?random=4',
    likes: 432,
    time: '3 hours ago',
    hashtags: ['#food', '#burger', '#delicious'],
    comments: [
      { id: 1, user: 'fitness_pro', text: 'Cheat day? 😂' }
    ]
  },
  { 
    id: 5, 
    user: 'fitness_pro', 
    caption: 'Stay strong 💪', 
    image: 'https://picsum.photos/600/400?random=5',
    likes: 567,
    time: '5 hours ago',
    hashtags: ['#fitness', '#workout', '#style'],
    comments: [
      { id: 1, user: 'travel_guy', text: 'Inspiring!' }
    ]
  }
])

const selectedPost = ref(null)
const newComment = ref('')

// Computed property to filter posts based on searchQuery
const filteredPosts = computed(() => {
  if (props.searchQuery.length < 2) {
    return posts.value
  }
  return posts.value.filter(post => 
    post.caption.toLowerCase().includes(props.searchQuery.toLowerCase())
  )
})

const openPost = (post) => {
  selectedPost.value = post
}

const addComment = (post) => {
  if (!newComment.value.trim()) return
  
  post.comments.push({
    id: Date.now(),
    user: 'Current User', // Mocked user
    text: newComment.value
  })
  
  newComment.value = ''
}
</script>

<template>
  <div class="container pb-5">
    <!-- Search Results Header -->
    <div v-if="searchQuery.length >= 2" class="max-width-600 mx-auto mt-4 mb-2 px-3">
      <h5 class="text-muted">Search results for: <span class="text-dark fw-bold">"{{ searchQuery }}"</span></h5>
      <p class="small text-muted">{{ filteredPosts.length }} results found</p>
    </div>

    <!-- Posts List -->
    <div v-for="post in filteredPosts" :key="post.id" class="post-card shadow-sm">
      <!-- Header -->
      <div class="post-header d-flex justify-content-between align-items-center">
        <span>{{ post.user }}</span>
        <span class="text-muted small fw-normal">{{ post.time }}</span>
      </div>

      <!-- Image -->
      <img 
        :src="post.image"
        class="post-img"
        data-bs-toggle="modal"
        data-bs-target="#postModal"
        @click="openPost(post)"
      >

      <!-- Actions & Likes -->
      <div class="post-actions d-flex align-items-center pb-2">
        <span @click="post.likes++" style="cursor: pointer;" class="me-3">❤️</span>
        <span @click="openPost(post)" data-bs-toggle="modal" data-bs-target="#postModal" style="cursor: pointer;" class="me-3">💬</span>
        <span style="cursor: pointer;">🔗</span>
      </div>

      <div class="px-3 mb-2">
        <span class="fw-bold small text-muted me-3">{{ post.likes.toLocaleString() }} likes</span>
        <span class="fw-bold small text-muted">{{ post.comments.length }} comments</span>
      </div>

      <!-- Content & Hashtags -->
      <div class="px-3 pb-2">
        <div class="mb-1"><strong>{{ post.user }}</strong> {{ post.caption }}</div>
        <div class="hashtags mb-0">
          <span v-for="tag in post.hashtags" :key="tag" class="text-primary me-2" style="cursor: pointer; font-size: 0.9rem;">
            {{ tag }}
          </span>
        </div>
      </div>

      <!-- Comment Box (Home) -->
      <div class="comment-box mt-2">
        <form @submit.prevent="addComment(post)" class="d-flex">
          <input 
            v-model="newComment" 
            type="text" 
            class="form-control form-control-sm border-0 bg-light" 
            placeholder="Add a comment..."
          >
          <button v-if="newComment" type="submit" class="btn btn-link btn-sm text-decoration-none fw-bold">Post</button>
        </form>
      </div>
    </div>

    <!-- No Results State -->
    <div v-if="filteredPosts.length === 0" class="text-center py-5">
      <h4 class="text-muted">No posts found matching your search.</h4>
      <p class="text-muted small">Try a different keyword or check your spelling.</p>
    </div>
  </div>

  <!-- MODAL -->
  <div class="modal fade" id="postModal" tabindex="-1">
    <div class="modal-dialog modal-lg modal-dialog-centered">
      <div class="modal-content border-0" v-if="selectedPost">
        <div class="modal-header">
          <h5 class="modal-title fw-bold" id="modalUser">{{ selectedPost.user }}</h5>
          <button class="btn-close" data-bs-dismiss="modal"></button>
        </div>
        <div class="modal-body p-0">
          <div class="row g-0">
            <!-- Left: Image -->
            <div class="col-md-7 border-end bg-black d-flex align-items-center justify-content-center" style="min-height: 400px;">
              <img :src="selectedPost.image" class="img-fluid w-100 h-100" style="object-fit: contain;">
            </div>
            
            <!-- Right: Details & Comments -->
            <div class="col-md-5 d-flex flex-column" style="max-height: 80vh;">
              <div class="p-3 border-bottom">
                <p class="mb-2"><strong>{{ selectedPost.user }}</strong> {{ selectedPost.caption }}</p>
                <div class="hashtags mb-0">
                  <span v-for="tag in selectedPost.hashtags" :key="tag" class="text-primary me-2 fw-bold small">{{ tag }}</span>
                </div>
              </div>

              <!-- Comments List -->
              <div class="flex-grow-1 overflow-auto p-3" style="min-height: 200px;">
                <div v-if="selectedPost.comments.length === 0" class="text-center text-muted py-4">
                  No comments yet. Be the first to comment!
                </div>
                <div v-for="cmt in selectedPost.comments" :key="cmt.id" class="mb-3">
                  <span class="fw-bold me-2">{{ cmt.user }}</span>
                  <span class="text-dark">{{ cmt.text }}</span>
                </div>
              </div>

              <!-- Action Stats & New Comment -->
              <div class="p-3 border-top mt-auto bg-white">
                <div class="d-flex justify-content-between text-muted small mb-3">
                  <span>❤️ {{ selectedPost.likes }} likes</span>
                  <span>🕒 {{ selectedPost.time }}</span>
                </div>
                
                <form @submit.prevent="addComment(selectedPost)" class="d-flex border rounded-pill px-3 py-1 bg-light">
                  <input 
                    v-model="newComment" 
                    type="text" 
                    class="form-control form-control-sm border-0 bg-transparent" 
                    placeholder="Add a comment..."
                  >
                  <button v-if="newComment" type="submit" class="btn btn-link btn-sm text-decoration-none fw-bold p-0 ps-2">Post</button>
                </form>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.max-width-600 { max-width: 600px; }

.post-card {
  max-width: 600px;
  margin: 30px auto;
  border: 1px solid #eee;
  background: #fff;
  border-radius: 12px;
  overflow: hidden;
}

.post-header {
  padding: 12px 16px;
  font-weight: 700;
  border-bottom: 1px solid #f8f9fa;
}

.post-img {
  width: 100%;
  height: auto;
  min-height: 300px;
  max-height: 600px;
  object-fit: cover;
  cursor: pointer;
}

.post-actions {
  padding: 12px 16px 4px 16px;
  font-size: 20px;
}

.comment-box {
  border-top: 1px solid #f8f9fa;
  padding: 8px 16px;
}

.hashtags span:hover {
  text-decoration: underline;
}

.modal-content {
  border-radius: 15px;
  overflow: hidden;
}

/* Custom scrollbar for comments */
.overflow-auto::-webkit-scrollbar {
  width: 4px;
}
.overflow-auto::-webkit-scrollbar-thumb {
  background: #ddd;
  border-radius: 10px;
}
</style>
