<template>
  <div class="auth-page">
    <div class="auth-container">
      <!-- Left Panel -->
      <div class="left-panel">
        <div class="branding">
          <div class="logo">
            <svg xmlns="http://www.w3.org/2000/svg" width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <circle cx="12" cy="12" r="10"></circle>
              <circle cx="12" cy="12" r="3"></circle>
              <line x1="12" y1="2" x2="12" y2="5"></line>
              <line x1="12" y1="19" x2="12" y2="22"></line>
              <line x1="4.93" y1="4.93" x2="7.05" y2="7.05"></line>
              <line x1="16.95" y1="16.95" x2="19.07" y2="19.07"></line>
              <line x1="2" y1="12" x2="5" y2="12"></line>
              <line x1="19" y1="12" x2="22" y2="12"></line>
              <line x1="4.93" y1="19.07" x2="7.05" y2="16.95"></line>
              <line x1="16.95" y1="7.05" x2="19.07" y2="4.93"></line>
            </svg>
            <h1>PetVision</h1>
          </div>

          <div class="welcome-section">
            <h2>Welcome to PetVision</h2>
            <p>We're glad you're here! <strong>PetVision</strong> is your trusted companion in keeping your beloved pets safe and secure. Our intelligent system helps you monitor, identify, and protect your furry family members with ease.</p>
          </div>

          <div class="cta-section">
            <h3>Ready to get started?</h3>
            <p>Sign in to access your dashboard, or create a new account to begin protecting what matters most.</p>
          </div>

          <div class="copyright">
            <p>Copyright © 2025 PetVision</p>
          </div>
        </div>
      </div>

      <!-- Right Panel -->
      <div class="right-panel">
        <div class="form-container">
          <h2 class="form-title">Let's Get Started</h2>

          <!-- Tab Buttons -->
          <div class="tab-buttons">
            <button
              @click="activeTab = 'login'"
              class="tab-btn"
              :class="{ active: activeTab === 'login' }"
            >
              Login
            </button>
            <button
              @click="activeTab = 'signup'"
              class="tab-btn"
              :class="{ active: activeTab === 'signup' }"
            >
              Sign Up
            </button>
          </div>

          <!-- Error Message -->
          <div v-if="errorMessage" class="error-alert">
            {{ errorMessage }}
          </div>

          <!-- Success Message -->
          <div v-if="successMessage" class="success-alert">
            {{ successMessage }}
          </div>

          <!-- Login Form -->
          <form v-if="activeTab === 'login'" @submit.prevent="handleLogin" class="auth-form">
            <div class="input-group">
              <div class="input-icon">
                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"></path>
                  <circle cx="12" cy="7" r="4"></circle>
                </svg>
              </div>
              <input
                v-model="loginForm.username"
                type="text"
                placeholder="Username"
                required
                class="form-input"
              />
            </div>

            <div class="input-group">
              <div class="input-icon">
                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <rect x="3" y="11" width="18" height="11" rx="2" ry="2"></rect>
                  <path d="M7 11V7a5 5 0 0 1 10 0v4"></path>
                </svg>
              </div>
              <input
                v-model="loginForm.password"
                :type="showLoginPassword ? 'text' : 'password'"
                placeholder="Password"
                required
                class="form-input"
              />
              <button
                type="button"
                @click="showLoginPassword = !showLoginPassword"
                class="password-toggle"
              >
                <svg v-if="!showLoginPassword" xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"></path>
                  <circle cx="12" cy="12" r="3"></circle>
                </svg>
                <svg v-else xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M17.94 17.94A10.07 10.07 0 0 1 12 20c-7 0-11-8-11-8a18.45 18.45 0 0 1 5.06-5.94M9.9 4.24A9.12 9.12 0 0 1 12 4c7 0 11 8 11 8a18.5 18.5 0 0 1-2.16 3.19m-6.72-1.07a3 3 0 1 1-4.24-4.24"></path>
                  <line x1="1" y1="1" x2="23" y2="23"></line>
                </svg>
              </button>
            </div>

            <div class="form-options">
              <label class="remember-me">
                <input type="checkbox" v-model="loginForm.rememberMe" />
                <span>Remember Me</span>
              </label>
              <a href="#" class="forgot-password" @click.prevent="handleForgotPassword">Forgot Password?</a>
            </div>

            <button type="submit" class="submit-btn" :disabled="isLoading">
              <span v-if="!isLoading">Login</span>
              <span v-else>Loading...</span>
            </button>
          </form>

          <!-- Signup Form -->
          <form v-if="activeTab === 'signup'" @submit.prevent="handleSignup" class="auth-form">
            <div class="input-group">
              <div class="input-icon">
                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"></path>
                  <circle cx="12" cy="7" r="4"></circle>
                </svg>
              </div>
              <input
                v-model="signupForm.username"
                type="text"
                placeholder="Username"
                required
                class="form-input"
              />
            </div>

            <div class="input-group">
              <div class="input-icon">
                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <rect x="3" y="11" width="18" height="11" rx="2" ry="2"></rect>
                  <path d="M7 11V7a5 5 0 0 1 10 0v4"></path>
                </svg>
              </div>
              <input
                v-model="signupForm.password"
                :type="showSignupPassword ? 'text' : 'password'"
                placeholder="Password"
                required
                class="form-input"
              />
              <button
                type="button"
                @click="showSignupPassword = !showSignupPassword"
                class="password-toggle"
              >
                <svg v-if="!showSignupPassword" xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"></path>
                  <circle cx="12" cy="12" r="3"></circle>
                </svg>
                <svg v-else xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M17.94 17.94A10.07 10.07 0 0 1 12 20c-7 0-11-8-11-8a18.45 18.45 0 0 1 5.06-5.94M9.9 4.24A9.12 9.12 0 0 1 12 4c7 0 11 8 11 8a18.5 18.5 0 0 1-2.16 3.19m-6.72-1.07a3 3 0 1 1-4.24-4.24"></path>
                  <line x1="1" y1="1" x2="23" y2="23"></line>
                </svg>
              </button>
            </div>

            <div class="input-group">
              <div class="input-icon">
                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <rect x="3" y="11" width="18" height="11" rx="2" ry="2"></rect>
                  <path d="M7 11V7a5 5 0 0 1 10 0v4"></path>
                </svg>
              </div>
              <input
                v-model="signupForm.confirmPassword"
                :type="showConfirmPassword ? 'text' : 'password'"
                placeholder="Confirm Password"
                required
                class="form-input"
              />
              <button
                type="button"
                @click="showConfirmPassword = !showConfirmPassword"
                class="password-toggle"
              >
                <svg v-if="!showConfirmPassword" xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"></path>
                  <circle cx="12" cy="12" r="3"></circle>
                </svg>
                <svg v-else xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M17.94 17.94A10.07 10.07 0 0 1 12 20c-7 0-11-8-11-8a18.45 18.45 0 0 1 5.06-5.94M9.9 4.24A9.12 9.12 0 0 1 12 4c7 0 11 8 11 8a18.5 18.5 0 0 1-2.16 3.19m-6.72-1.07a3 3 0 1 1-4.24-4.24"></path>
                  <line x1="1" y1="1" x2="23" y2="23"></line>
                </svg>
              </button>
            </div>

            <button type="submit" class="submit-btn" :disabled="isLoading">
              <span v-if="!isLoading">Create Account</span>
              <span v-else>Creating...</span>
            </button>
          </form>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'LoginPage',
  data() {
    return {
      activeTab: 'login',
      showLoginPassword: false,
      showSignupPassword: false,
      showConfirmPassword: false,
      isLoading: false,
      errorMessage: '',
      successMessage: '',
      loginForm: {
        username: '',
        password: '',
        rememberMe: false
      },
      signupForm: {
        username: '',
        password: '',
        confirmPassword: ''
      }
    }
  },
  methods: {
    async handleLogin() {
      this.errorMessage = ''
      this.successMessage = ''

      // Validation
      if (!this.loginForm.username || !this.loginForm.password) {
        this.errorMessage = 'Please fill in all fields'
        return
      }

      this.isLoading = true

      try {
        // Simulate API call
        await new Promise(resolve => setTimeout(resolve, 1000))

        // Get stored users
        const users = JSON.parse(localStorage.getItem('petvision_users') || '[]')
        
        // Check credentials
        const user = users.find(u => 
          u.username === this.loginForm.username && 
          u.password === this.loginForm.password
        )

        if (user) {
          // Store current user
          localStorage.setItem('petvision_current_user', JSON.stringify({
            username: user.username,
            loggedIn: true,
            loginTime: new Date().toISOString()
          }))

          this.successMessage = 'Login successful! Redirecting...'
          
          // Redirect to dashboard
          setTimeout(() => {
            this.$emit('login-success')
          }, 1000)
        } else {
          this.errorMessage = 'Invalid username or password'
        }
      } catch (error) {
        this.errorMessage = 'An error occurred. Please try again.'
      } finally {
        this.isLoading = false
      }
    },

    async handleSignup() {
      this.errorMessage = ''
      this.successMessage = ''

      // Validation
      if (!this.signupForm.username || !this.signupForm.password || !this.signupForm.confirmPassword) {
        this.errorMessage = 'Please fill in all fields'
        return
      }

      if (this.signupForm.username.length < 3) {
        this.errorMessage = 'Username must be at least 3 characters'
        return
      }

      if (this.signupForm.password.length < 6) {
        this.errorMessage = 'Password must be at least 6 characters'
        return
      }

      if (this.signupForm.password !== this.signupForm.confirmPassword) {
        this.errorMessage = 'Passwords do not match'
        return
      }

      this.isLoading = true

      try {
        // Simulate API call
        await new Promise(resolve => setTimeout(resolve, 1000))

        // Get existing users
        const users = JSON.parse(localStorage.getItem('petvision_users') || '[]')

        // Check if username already exists
        if (users.some(u => u.username === this.signupForm.username)) {
          this.errorMessage = 'Username already exists'
          this.isLoading = false
          return
        }

        // Add new user
        users.push({
          username: this.signupForm.username,
          password: this.signupForm.password,
          createdAt: new Date().toISOString()
        })

        localStorage.setItem('petvision_users', JSON.stringify(users))

        this.successMessage = 'Account created successfully! You can now login.'
        
        // Reset form and switch to login tab
        this.signupForm = {
          username: '',
          password: '',
          confirmPassword: ''
        }

        setTimeout(() => {
          this.activeTab = 'login'
          this.successMessage = ''
        }, 2000)
      } catch (error) {
        this.errorMessage = 'An error occurred. Please try again.'
      } finally {
        this.isLoading = false
      }
    },

    handleForgotPassword() {
      alert('Password reset functionality would be implemented here. For now, please contact support.')
    }
  }
}
</script>

<style scoped>
.auth-page {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #2d5f5d 0%, #1e3a3a 100%);
  padding: 1rem;
}

.auth-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  max-width: 1200px;
  width: 100%;
  background: white;
  border-radius: 1.5rem;
  overflow: hidden;
  box-shadow: 0 25px 50px rgba(0, 0, 0, 0.3);
}

/* Left Panel */
.left-panel {
  background: linear-gradient(135deg, #2d5f5d 0%, #1e3a3a 100%);
  padding: 3rem;
  color: white;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.branding {
  display: flex;
  flex-direction: column;
  gap: 2rem;
  height: 100%;
}

.logo {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.logo svg {
  color: #7dd3c0;
}

.logo h1 {
  font-size: 2.5rem;
  font-weight: bold;
  margin: 0;
}

.welcome-section h2 {
  font-size: 1.75rem;
  font-weight: bold;
  margin-bottom: 1rem;
}

.welcome-section p {
  font-size: 1rem;
  line-height: 1.6;
  color: #d1d5db;
}

.cta-section {
  margin-top: auto;
}

.cta-section h3 {
  font-size: 1.5rem;
  font-weight: bold;
  margin-bottom: 0.75rem;
}

.cta-section p {
  font-size: 0.9375rem;
  color: #d1d5db;
  line-height: 1.5;
}

.copyright {
  text-align: center;
  margin-top: 2rem;
}

.copyright p {
  font-size: 0.875rem;
  color: #9ca3af;
}

/* Right Panel */
.right-panel {
  background: #f3f4f6;
  padding: 3rem;
  display: flex;
  align-items: center;
  justify-content: center;
}

.form-container {
  width: 100%;
  max-width: 28rem;
}

.form-title {
  font-size: 2rem;
  font-weight: bold;
  color: #6b9096;
  text-align: center;
  margin-bottom: 2rem;
}

/* Tab Buttons */
.tab-buttons {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
  margin-bottom: 2rem;
}

.tab-btn {
  padding: 0.875rem;
  border: 2px solid #6b9096;
  border-radius: 2rem;
  background: transparent;
  color: #6b9096;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
}

.tab-btn:hover {
  background: rgba(107, 144, 150, 0.1);
}

.tab-btn.active {
  background: #6b9096;
  color: white;
}

/* Alerts */
.error-alert,
.success-alert {
  padding: 0.875rem;
  border-radius: 0.75rem;
  margin-bottom: 1rem;
  font-size: 0.9375rem;
  text-align: center;
}

.error-alert {
  background: rgba(239, 68, 68, 0.1);
  border: 1px solid #ef4444;
  color: #dc2626;
}

.success-alert {
  background: rgba(16, 185, 129, 0.1);
  border: 1px solid #10b981;
  color: #059669;
}

/* Auth Form */
.auth-form {
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
}

.input-group {
  position: relative;
}

.input-icon {
  position: absolute;
  left: 1.25rem;
  top: 50%;
  transform: translateY(-50%);
  color: #6b9096;
  z-index: 1;
}

.form-input {
  width: 100%;
  padding: 1rem 1rem 1rem 3.5rem;
  border: 2px solid #6b9096;
  border-radius: 2rem;
  font-size: 1rem;
  background: white;
  color: #1f2937;
  transition: all 0.3s;
}

.form-input:focus {
  outline: none;
  border-color: #2d5f5d;
  box-shadow: 0 0 0 3px rgba(45, 95, 93, 0.1);
}

.form-input::placeholder {
  color: #9ca3af;
}

.password-toggle {
  position: absolute;
  right: 1.25rem;
  top: 50%;
  transform: translateY(-50%);
  background: none;
  border: none;
  color: #6b9096;
  cursor: pointer;
  padding: 0.25rem;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: color 0.3s;
}

.password-toggle:hover {
  color: #2d5f5d;
}

.form-options {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.875rem;
}

.remember-me {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  color: #6b7280;
  cursor: pointer;
}

.remember-me input[type="checkbox"] {
  width: 1.125rem;
  height: 1.125rem;
  cursor: pointer;
}

.forgot-password {
  color: #6b9096;
  text-decoration: none;
  font-weight: 500;
  transition: color 0.3s;
}

.forgot-password:hover {
  color: #2d5f5d;
}

.submit-btn {
  padding: 1rem;
  background: #6b9096;
  color: white;
  border: none;
  border-radius: 2rem;
  font-size: 1.125rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.submit-btn:hover:not(:disabled) {
  background: #2d5f5d;
  transform: translateY(-2px);
  box-shadow: 0 6px 12px rgba(0, 0, 0, 0.15);
}

.submit-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

/* Responsive Design */
@media (max-width: 1024px) {
  .auth-container {
    grid-template-columns: 1fr;
  }

  .left-panel {
    display: none;
  }

  .right-panel {
    padding: 2rem 1.5rem;
  }
}

@media (max-width: 640px) {
  .auth-page {
    padding: 0.5rem;
  }

  .form-title {
    font-size: 1.5rem;
  }

  .tab-buttons {
    gap: 0.75rem;
  }

  .tab-btn {
    padding: 0.75rem;
    font-size: 0.9375rem;
  }

  .form-input {
    padding: 0.875rem 0.875rem 0.875rem 3rem;
    font-size: 0.9375rem;
  }

  .input-icon {
    left: 1rem;
  }

  .password-toggle {
    right: 1rem;
  }

  .submit-btn {
    padding: 0.875rem;
    font-size: 1rem;
  }

  .form-options {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.5rem;
  }
}
</style>