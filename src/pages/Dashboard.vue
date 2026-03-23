<script setup>
import { ref } from 'vue'

const emit = defineEmits(['navigate'])

const stats = ref([
  { title: 'Total Posts', value: '12', icon: '📝', color: 'primary' },
  { title: 'Followers', value: '1,234', icon: '👥', color: 'success' },
  { title: 'Total Likes', value: '5,678', icon: '❤️', color: 'danger' },
  { title: 'Notifications', value: '7', icon: '🔔', color: 'warning' }
])

const recentActivities = ref([
  { id: 1, action: 'Published a new post', time: '2 hours ago', status: 'Success' },
  { id: 2, action: 'Updated profile picture', time: '5 hours ago', status: 'Success' },
  { id: 3, action: 'Commented on "Amazing view"', time: 'Yesterday', status: 'Pending' },
  { id: 4, action: 'Changed password', time: '2 days ago', status: 'Success' }
])
</script>

<template>
  <div class="dashboard-wrapper py-5">
    <div class="container">
      
      <!-- Welcome Section -->
      <div class="row mb-4">
        <div class="col-12">
          <div class="d-flex justify-content-between align-items-center bg-white p-4 rounded-3 shadow-sm border-0">
            <div>
              <h2 class="fw-bold mb-1">Welcome back, John! 👋</h2>
              <p class="text-muted mb-0">What would you like to do today?</p>
            </div>
            <div class="d-flex gap-2">
              <button @click="$emit('navigate', 'create-post')" class="btn btn-primary fw-bold">
                Create New Post
              </button>
              <button @click="$emit('navigate', 'create-category')" class="btn btn-outline-success fw-bold">
                Add Category
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- Stats Grid -->
      <div class="row g-4 mb-4">
        <div v-for="stat in stats" :key="stat.title" class="col-6 col-md-3">
          <div class="stat-card p-4 rounded-3 bg-white shadow-sm border-0 text-center h-100">
            <div :class="`icon-badge bg-${stat.color}-light text-${stat.color} mb-3`" style="display: inline-block; padding: 10px; border-radius: 12px; font-size: 1.5rem;">
              {{ stat.icon }}
            </div>
            <h4 class="fw-bold mb-1">{{ stat.value }}</h4>
            <p class="text-muted small mb-0">{{ stat.title }}</p>
          </div>
        </div>
      </div>

      <!-- Main Content Area -->
      <div class="row g-4">
        
        <!-- Left Column: Recent Activity -->
        <div class="col-lg-8">
          <div class="card border-0 shadow-sm rounded-3 h-100">
            <div class="card-header bg-white border-0 py-3 px-4 d-flex justify-content-between align-items-center">
              <h5 class="fw-bold mb-0 text-dark">Recent Activity</h5>
              <a @click.prevent="$emit('navigate', 'home')" href="javascript:void(0)" class="text-primary text-decoration-none small" style="cursor: pointer;">View All</a>
            </div>
            <div class="card-body p-0">
              <div class="table-responsive">
                <table class="table table-hover align-middle mb-0">
                  <thead class="bg-light">
                    <tr>
                      <th class="px-4 border-0">Action</th>
                      <th class="border-0">Time</th>
                      <th class="border-0">Status</th>
                    </tr>
                  </thead>
                  <tbody>
                    <tr v-for="activity in recentActivities" :key="activity.id">
                      <td class="px-4 border-0 py-3">
                        <div class="fw-600">{{ activity.action }}</div>
                      </td>
                      <td class="border-0 text-muted small">{{ activity.time }}</td>
                      <td class="border-0">
                        <span :class="`badge rounded-pill bg-${activity.status === 'Success' ? 'success' : 'warning-light'} ${activity.status === 'Success' ? '' : 'text-warning'}`">
                          {{ activity.status }}
                        </span>
                      </td>
                    </tr>
                  </tbody>
                </table>
              </div>
            </div>
          </div>
        </div>

        <!-- Right Column: Quick Tips / Sidebar -->
        <div class="col-lg-4">
          <div class="card border-0 shadow-sm rounded-3 bg-primary text-white p-4 h-100">
            <h5 class="fw-bold mb-3">Quick Tip 💡</h5>
            <p class="mb-4 opacity-75">Did you know? Posts with high-quality images get 2.3x more engagement! Try adding one to your next post.</p>
            <button type="button" class="btn btn-light text-primary fw-bold mt-auto">Learn More</button>
          </div>
        </div>

      </div>

    </div>
  </div>
</template>

<style scoped>
.dashboard-wrapper {
  background-color: #f4f7f6;
  min-height: calc(100vh - 56px);
}

.stat-card {
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  cursor: pointer;
}

.stat-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 20px rgba(0,0,0,0.05) !important;
}

/* Custom background tints for stats icons */
.bg-primary-light { background-color: rgba(13, 110, 253, 0.1); }
.bg-success-light { background-color: rgba(25, 135, 84, 0.1); }
.bg-danger-light { background-color: rgba(220, 53, 69, 0.1); }
.bg-warning-light { background-color: rgba(255, 193, 7, 0.1); }

.table thead th {
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.05rem;
  color: #6c757d;
}

.fw-600 { font-weight: 600; }

.card {
  overflow: hidden;
}

.badge {
  font-weight: 500;
  padding: 0.5em 1em;
}
</style>
