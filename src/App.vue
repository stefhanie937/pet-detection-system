<template>
  <div id="app">
    <!-- Show Login Page if not authenticated -->
    <LoginPage 
      v-if="!isAuthenticated" 
      @login-success="handleLoginSuccess"
    />

    <!-- Show Main App if authenticated -->
    <template v-else>
      <!-- Sidebar Toggle Button -->
      <button
        @click="toggleSidebar"
        class="sidebar-toggle"
      >
        <svg v-if="!isSidebarOpen" xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <line x1="3" y1="12" x2="21" y2="12"></line>
          <line x1="3" y1="6" x2="21" y2="6"></line>
          <line x1="3" y1="18" x2="21" y2="18"></line>
        </svg>
        <svg v-else xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <line x1="18" y1="6" x2="6" y2="18"></line>
          <line x1="6" y1="6" x2="18" y2="18"></line>
        </svg>
      </button>

      <!-- Sidebar -->
      <SidebarNav 
        :isOpen="isSidebarOpen" 
        :currentPage="currentPage"
        @navigate="handleNavigation"
        @close="isSidebarOpen = false"
        @logout="handleLogout"
      />

      <!-- Overlay -->
      <div 
        v-if="isSidebarOpen" 
        class="sidebar-overlay"
        @click="isSidebarOpen = false"
      ></div>

      <!-- Main Content -->
      <div class="main-container">
        <component :is="currentComponent" />
      </div>
    </template>
  </div>
</template>

<script>
import LoginPage from './components/LoginPage.vue'
import SidebarNav from './components/Sidebar.vue'
import PetDetection from './components/PetDetection.vue'
import DetectionHistory from './components/DetectionHistory.vue'
import AboutPage from './components/AboutPage.vue'

export default {
  name: 'App',
  components: {
    LoginPage,
    SidebarNav,
    PetDetection,
    DetectionHistory,
    AboutPage
  },
  data() {
    return {
      isAuthenticated: false,
      isSidebarOpen: false,
      currentPage: 'detection'
    }
  },
  computed: {
    currentComponent() {
      const components = {
        detection: 'PetDetection',
        history: 'DetectionHistory',
        about: 'AboutPage'
      }
      return components[this.currentPage]
    }
  },
  created() {
    // Check if user is already logged in
    this.checkAuthentication()
  },
  methods: {
    checkAuthentication() {
      const currentUser = localStorage.getItem('petvision_current_user')
      if (currentUser) {
        try {
          const user = JSON.parse(currentUser)
          if (user.loggedIn) {
            this.isAuthenticated = true
          }
        } catch (e) {
          this.isAuthenticated = false
        }
      }
    },

    handleLoginSuccess() {
      this.isAuthenticated = true
      this.currentPage = 'detection'
    },

    handleLogout() {
      localStorage.removeItem('petvision_current_user')
      this.isAuthenticated = false
      this.isSidebarOpen = false
      this.currentPage = 'detection'
    },

    toggleSidebar() {
      this.isSidebarOpen = !this.isSidebarOpen
    },

    handleNavigation(page) {
      this.currentPage = page
      this.isSidebarOpen = false
    }
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  overflow-x: hidden;
}

#app {
  min-height: 100vh;
  background: linear-gradient(135deg, #1e293b 0%, #581c87 50%, #1e293b 100%);
}

.sidebar-toggle {
  position: fixed;
  top: 1rem;
  left: 1rem;
  z-index: 1000;
  padding: 0.75rem;
  background: linear-gradient(135deg, #2d5f5d, #1e8e82);;
  color: white;
  border: none;
  border-radius: 0.75rem;
  cursor: pointer;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.3);
  transition: transform 0.2s;
}

.sidebar-toggle:hover {
  transform: scale(1.05);
}

.sidebar-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  z-index: 900;
}

.main-container {
  transition: all 0.3s ease;
}

@media (max-width: 768px) {
  .sidebar-toggle {
    top: 0.75rem;
    left: 0.75rem;
    padding: 0.5rem;
  }
}
</style>