<template>
  <div 
    class="sidebar" 
    :class="{ 'sidebar-open': isOpen }"
  >
    <div class="sidebar-content">
      <!-- Logo Section -->
      <div class="sidebar-header">
        <div class="logo-container">
          <div class="logo-icon">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M14.5 4h-5L7 7H4a2 2 0 0 0-2 2v9a2 2 0 0 0 2 2h16a2 2 0 0 0 2-2V9a2 2 0 0 0-2-2h-3l-2.5-3z"></path>
              <circle cx="12" cy="13" r="3"></circle>
            </svg>
          </div>
          <div class="logo-text">
            <h2>PetVision</h2>
          </div>
        </div>
      </div>

      <!-- Navigation -->
      <nav class="sidebar-nav">
        <button
          @click="navigate('detection')"
          class="nav-button"
          :class="{ active: currentPage === 'detection' }"
        >
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M14.5 4h-5L7 7H4a2 2 0 0 0-2 2v9a2 2 0 0 0 2 2h16a2 2 0 0 0 2-2V9a2 2 0 0 0-2-2h-3l-2.5-3z"></path>
            <circle cx="12" cy="13" r="3"></circle>
          </svg>
          <span>Live Detection</span>
        </button>

        <button
          @click="navigate('history')"
          class="nav-button"
          :class="{ active: currentPage === 'history' }"
        >
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <circle cx="12" cy="12" r="10"></circle>
            <polyline points="12 6 12 12 16 14"></polyline>
          </svg>
          <span>History</span>
        </button>

        <button
          @click="navigate('about')"
          class="nav-button"
          :class="{ active: currentPage === 'about' }"
        >
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <circle cx="12" cy="12" r="10"></circle>
            <line x1="12" y1="16" x2="12" y2="12"></line>
            <line x1="12" y1="8" x2="12.01" y2="8"></line>
          </svg>
          <span>About</span>
        </button>

        <!-- Logout Button -->
        <button
          @click="handleLogout"
          class="nav-button logout-btn"
        >
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"></path>
            <polyline points="16 17 21 12 16 7"></polyline>
            <line x1="21" y1="12" x2="9" y2="12"></line>
          </svg>
          <span>Logout</span>
        </button>
      </nav>

      <!-- Footer -->
      <div class="sidebar-footer">
        <p>Copyright ©2025 PetVision System</p>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'SidebarNav',
  props: {
    isOpen: {
      type: Boolean,
      default: false
    },
    currentPage: {
      type: String,
      default: 'detection'
    }
  },
  methods: {
    navigate(page) {
      this.$emit('navigate', page)
    },
    handleLogout() {
      if (confirm('Are you sure you want to logout?')) {
        this.$emit('logout')
      }
    }
  }
}
</script>

<style scoped>
.sidebar {
  position: fixed;
  top: 0;
  left: 0;
  height: 100%;
  width: 16rem;
  background: #1e3a3a;
  backdrop-filter: blur(16px);
  border-right: 1px solid rgba(255, 255, 255, 0.1);
  z-index: 950;
  transform: translateX(-100%);
  transition: transform 0.3s ease;
}

.sidebar-open {
  transform: translateX(0);
}

.sidebar-content {
  display: flex;
  flex-direction: column;
  height: 100%;
  padding: 5rem 0 1.5rem;
}

.sidebar-header {
  padding: 0 1.5rem;
  margin-bottom: 2rem;
}

.logo-container {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.logo-icon {
  padding: 0.5rem;
  background: linear-gradient(135deg, #2d5f5d, #1e8e82);
  border-radius: 0.75rem;
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
}

.logo-text h2 {
  color: white;
  font-size: 1.125rem;
  font-weight: bold;
  margin-bottom: 0.125rem;
}

.logo-text p {
  color: #9ca3af;
  font-size: 0.75rem;
}

.sidebar-nav {
  flex: 1;
  padding: 0 0.75rem;
}

.nav-button {
  width: 100%;
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.75rem 1rem;
  margin-bottom: 0.5rem;
  background: transparent;
  border: none;
  border-radius: 0.75rem;
  color: #d1d5db;
  font-size: 0.9375rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s;
}

.nav-button:hover {
  background: rgba(255, 255, 255, 0.05);
}

.nav-button.active {
  background: linear-gradient(135deg, #2d5f5d, #1e8e82);
  color: white;
  box-shadow: 0 10px 25px rgba(45, 95, 93, 0.3);
}

.logout-btn {
  margin-top: auto;
  color: #f87171;
}

.logout-btn:hover {
  background: rgba(248, 113, 113, 0.1);
  color: #ef4444;
}

.sidebar-footer {
  padding: 0 1.5rem;
  text-align: center;
}

.sidebar-footer p {
  color: #6b7280;
  font-size: 0.75rem;
}

@media (max-width: 768px) {
  .sidebar {
    width: 14rem;
  }
}
</style>