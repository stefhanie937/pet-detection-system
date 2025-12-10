<template>
  <div class="app-container">
    <!-- Navigation Bar -->
    <nav class="">
      <div class="nav-content">
        <div></div> <!-- Empty spacer -->
        <div class="nav-left">
          <div class="title-section">
            <h1>PetVision</h1>
          </div>
          <div class="logo">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M14.5 4h-5L7 7H4a2 2 0 0 0-2 2v9a2 2 0 0 0 2 2h16a2 2 0 0 0 2-2V9a2 2 0 0 0-2-2h-3l-2.5-3z"></path>
              <circle cx="12" cy="13" r="3"></circle>
            </svg>
          </div>
        </div>
      </div>
    </nav>

    <!-- Main Content -->
    <div class="main-content">
      <div class="content-grid">
        <!-- Camera Section -->
        <div class="camera-section">
          <div class="card">
            <div class="card-header">
              <h2>Live Camera Feed</h2>
            </div>
            
            <div class="card-body">
              <!-- Error Message -->
              <div v-if="error" class="error-message">
                {{ error }}
              </div>

              <!-- Video Container -->
              <div class="video-container">
                <div v-if="!isStreaming" class="placeholder">
                  <svg xmlns="http://www.w3.org/2000/svg" width="64" height="64" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M14.5 4h-5L7 7H4a2 2 0 0 0-2 2v9a2 2 0 0 0 2 2h16a2 2 0 0 0 2-2V9a2 2 0 0 0-2-2h-3l-2.5-3z"></path>
                    <circle cx="12" cy="13" r="3"></circle>
                  </svg>
                  <p class="placeholder-text">Camera is off</p>
                  <p class="placeholder-subtext">Click "Start Camera" to begin detection</p>
                </div>
                
                <video
                  ref="videoElement"
                  autoplay
                  playsinline
                  muted
                  v-show="isStreaming"
                ></video>
                
                <canvas
                  ref="canvasElement"
                  v-show="isStreaming"
                ></canvas>
              </div>

              <!-- Controls -->
              <div class="controls">
                <button
                  v-if="!isStreaming"
                  @click="startCamera"
                  class="btn btn-start"
                >
                  <span>▶</span>
                  Start Camera
                </button>
                <button
                  v-else
                  @click="stopCamera"
                  class="btn btn-stop"
                >
                  <span>⏸</span>
                  Stop Camera
                </button>
              </div>
            </div>
          </div>
        </div>

        <!-- Sidebar -->
        <div class="sidebar">
          <!-- Detection Statistics -->
          <div class="card">
            <div class="card-header-small">
              <h3>📊 Detection Statistics</h3>
            </div>
            <div class="stats-grid">
              <div class="stat-card total">
                <div class="stat-label">Total Detections</div>
                <div class="stat-value">{{ stats.total }}</div>
              </div>

              <div
                v-for="(count, pet) in petCounts"
                :key="pet"
                class="stat-card"
                :style="{ borderColor: classColors[pet] }"
              >
                <div class="stat-row">
                  <div class="pet-info">
                    <div
                      class="color-indicator"
                      :style="{ backgroundColor: classColors[pet] }"
                    ></div>
                    <span class="pet-name">{{ capitalize(pet) }}</span>
                  </div>
                  <span class="pet-count">{{ count }}</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Model Information -->
          <div class="card">
            <div class="card-header-small">
              <h3>ℹ️ Model Information</h3>
            </div>
            <div class="info-list">
              <div class="info-item">
                <span>Model Version:</span>
                <strong>v5</strong>
              </div>
              <div class="info-item">
                <span>Model Type:</span>
                <strong>Instance Seg</strong>
              </div>
              <div class="info-item">
                <span>Classes:</span>
                <strong>5</strong>
              </div>
              <div class="info-item">
                <span>Confidence:</span>
                <strong>40%</strong>
              </div>
            </div>
          </div>

          <!-- Detection Legend -->
          <div class="card">
            <div class="card-header-small">
              <h3>🎨 Detection Legend</h3>
            </div>
            <div class="legend-list">
              <div
                v-for="(color, pet) in classColors"
                :key="pet"
                class="legend-item"
              >
                <div
                  class="legend-box"
                  :style="{ borderColor: color }"
                ></div>
                <span>{{ capitalize(pet) }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'PetDetection',
  data() {
    return {
      isStreaming: false,
      detections: [],
      fps: 0,
      stats: { total: 0 },
      error: '',
      
      ROBOFLOW_API_KEY: 'fCSyxz52GBmkqRnRECIq',
      ROBOFLOW_MODEL: 'my-first-project-m7r1d/5',
      DETECTION_INTERVAL: 300,
      
      classColors: {
        cat: '#FF6B6B',
        dog: '#4ECDC4',
        bird: '#FFE66D',
        rabbit: '#95E1D3',
        hamster: '#F38181'
      },
      
      stream: null,
      detectionInterval: null,
      fpsInterval: null,
      frameCount: 0
    }
  },
  computed: {
    petCounts() {
      return {
        cat: this.stats.cat || 0,
        dog: this.stats.dog || 0,
        bird: this.stats.bird || 0,
        rabbit: this.stats.rabbit || 0,
        hamster: this.stats.hamster || 0
      }
    }
  },
  methods: {
    capitalize(str) {
      return str.charAt(0).toUpperCase() + str.slice(1)
    },
    
    async startCamera() {
      try {
        this.error = ''
        this.stream = await navigator.mediaDevices.getUserMedia({
          video: { width: 1280, height: 720, facingMode: 'user' }
        })
        
        this.$refs.videoElement.srcObject = this.stream
        this.isStreaming = true
        
        this.$refs.videoElement.onloadedmetadata = () => {
          this.startDetection()
          this.startFPSCounter()
        }
      } catch (err) {
        this.error = 'Camera access denied. Please allow camera permissions.'
        console.error('Camera error:', err)
      }
    },
    
    stopCamera() {
      if (this.stream) {
        this.stream.getTracks().forEach(track => track.stop())
        this.stream = null
      }
      if (this.detectionInterval) {
        clearInterval(this.detectionInterval)
      }
      if (this.fpsInterval) {
        clearInterval(this.fpsInterval)
      }
      this.isStreaming = false
      this.detections = []
      this.fps = 0
      this.frameCount = 0
      this.stats = { total: 0 }
    },
    
    startFPSCounter() {
      this.fpsInterval = setInterval(() => {
        this.fps = this.frameCount
        this.frameCount = 0
      }, 1000)
    },
    
    startDetection() {
      this.detectionInterval = setInterval(async () => {
        await this.detectPets()
      }, this.DETECTION_INTERVAL)
    },
    
    async detectPets() {
      const video = this.$refs.videoElement
      const canvas = this.$refs.canvasElement
      
      if (!video || !canvas) return
      
      const ctx = canvas.getContext('2d')
      canvas.width = video.videoWidth
      canvas.height = video.videoHeight
      
      ctx.drawImage(video, 0, 0, canvas.width, canvas.height)
      
      canvas.toBlob(async (blob) => {
        if (!blob) return
        
        try {
          const formData = new FormData()
          formData.append('file', blob, 'frame.jpg')
          
          const response = await fetch(
            `https://detect.roboflow.com/${this.ROBOFLOW_MODEL}?api_key=${this.ROBOFLOW_API_KEY}&confidence=40&overlap=30`,
            {
              method: 'POST',
              body: formData
            }
          )
          
          const data = await response.json()
          
          if (data.predictions) {
            this.detections = data.predictions
            this.updateStats(data.predictions)
            this.drawDetections(ctx, data.predictions, canvas.width, canvas.height)
            this.frameCount++
          }
        } catch (err) {
          console.error('Detection error:', err)
        }
      }, 'image/jpeg', 0.95)
    },
    
    updateStats(predictions) {
      const newStats = { 
        total: predictions.length, 
        cat: 0, 
        dog: 0, 
        bird: 0, 
        rabbit: 0, 
        hamster: 0 
      }
      
      predictions.forEach(pred => {
        const className = pred.class.toLowerCase()
        if (className in newStats) {
          newStats[className]++
        }
      })
      
      this.stats = newStats
    },
    
    drawDetections(ctx, predictions, width, height) {
      ctx.clearRect(0, 0, width, height)
      ctx.drawImage(this.$refs.videoElement, 0, 0, width, height)
      
      predictions.forEach(prediction => {
        const x = prediction.x - prediction.width / 2
        const y = prediction.y - prediction.height / 2
        const w = prediction.width
        const h = prediction.height
        const className = prediction.class.toLowerCase()
        const confidence = (prediction.confidence * 100).toFixed(1)
        const color = this.classColors[className] || '#FFFFFF'
        
        ctx.strokeStyle = color
        ctx.lineWidth = 3
        ctx.strokeRect(x, y, w, h)
        
        const label = `${prediction.class} ${confidence}%`
        ctx.font = 'bold 16px Arial'
        const textWidth = ctx.measureText(label).width
        
        ctx.fillStyle = color
        ctx.fillRect(x, y - 24, textWidth + 10, 24)
        
        ctx.fillStyle = '#000000'
        ctx.fillText(label, x + 5, y - 8)
      })
    }
  },
  beforeUnmount() {
    this.stopCamera()
  }
}
</script>

<style scoped>
.app-container {
  min-height: 100vh;
  background: #0a1f2e;
}

/* Navigation */
.navbar {
  background: #2d5f5df2;
  backdrop-filter: blur(10px);
  border-bottom: 1px rgba(255, 255, 255, 0.2) solid;
}

.nav-content {
  max-width: 1400px;
  margin: 0 auto;
  padding: 1rem 1.5rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.nav-left {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.logo {
  background: linear-gradient(135deg, #2d5f5d, #1e8e82);
  padding: 0.5rem;
  border-radius: 0.5rem;
  color: white;
}

.title-section h1 {
  font-size: 1.5rem;
  font-weight: bold;
  color: white;
  margin: 0;
}

.title-section p {
  font-size: 0.875rem;
  color: #d1d5db;
  margin: 0;
}

/* Main Content */
.main-content {
  max-width: 1400px;
  margin: 0 auto;
  padding: 2rem 1.5rem;
}

.content-grid {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 1.5rem;
}

@media (max-width: 1024px) {
  .content-grid {
    grid-template-columns: 1fr;
  }
}

/* Cards */
.card {
  background: #7a9ca5;
  backdrop-filter: blur(10px);
  border-radius: 1rem;
  border: 1px solid rgba(255, 255, 255, 0.2);
  overflow: hidden;
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.3);
}

.card-header {
  background: #2d5f5d;
  padding: 1rem 1.5rem;
}

.card-header h2 {
  color: white;
  font-size: 1.25rem;
  font-weight: bold;
  margin: 0;
}

.card-header-small {
  padding: 1rem 1.5rem;
  border-bottom: 1px solid rgba(0, 0, 0, 0.1);
}

.card-header-small h3 {
  color: #000;
  font-size: 1.125rem;
  font-weight: bold;
  margin: 0;
}

.card-body {
  padding: 1.5rem;
}

/* Error Message */
.error-message {
  background: rgba(239, 68, 68, 0.2);
  border: 1px solid #ef4444;
  color: #fecaca;
  padding: 1rem;
  border-radius: 0.5rem;
  margin-bottom: 1rem;
}

/* Video Container */
.video-container {
  position: relative;
  background: black;
  border-radius: 0.75rem;
  overflow: hidden;
  aspect-ratio: 16/9;
}

.placeholder {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: #9ca3af;
}

.placeholder svg {
  margin-bottom: 1rem;
}

.placeholder-text {
  font-size: 1.125rem;
  margin: 0;
}

.placeholder-subtext {
  font-size: 0.875rem;
  color: #6b7280;
  margin: 0.5rem 0 0 0;
}

video, canvas {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
}

/* Controls */
.controls {
  margin-top: 1.5rem;
  display: flex;
  justify-content: center;
  gap: 1rem;
}

.btn {
  padding: 0.75rem 2rem;
  border-radius: 0.75rem;
  border: none;
  font-weight: 600;
  font-size: 1rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  transition: all 0.2s;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.2);
}

.btn:hover {
  transform: scale(1.05);
}

.btn-start {
  background: linear-gradient(135deg, #10b981, #059669);
  color: white;
}

.btn-stop {
  background: linear-gradient(135deg, #ef4444, #dc2626);
  color: white;
}

/* Stats Grid */
.stats-grid {
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.stat-card {
  background: rgba(45, 95, 93, 0.3);
  border-radius: 0.5rem;
  padding: 1rem;
  border-left: 4px solid;
}

.stat-card.total {
  border-color: #8b5cf6;
  background: rgba(139, 92, 246, 0.1);
}

.stat-label {
  color: #1e293b;
  font-size: 0.875rem;
  margin-bottom: 0.25rem;
}

.stat-value {
  color: #000;
  font-size: 2rem;
  font-weight: bold;
}

.stat-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.pet-info {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.color-indicator {
  width: 1rem;
  height: 1rem;
  border-radius: 50%;
}

.pet-name {
  color: #000;
  font-weight: 500;
}

.pet-count {
  color: #000;
  font-size: 1.5rem;
  font-weight: bold;
}

/* Info List */
.info-list {
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.info-item {
  display: flex;
  justify-content: space-between;
  font-size: 0.875rem;
  color: #1e293b;
}

.info-item strong {
  color: #000;
}

/* Legend */
.legend-list {
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  color: #000;
}

.legend-box {
  width: 1.5rem;
  height: 1.5rem;
  border-radius: 0.25rem;
  border: 2px solid;
}

/* Sidebar */
.sidebar {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}
</style>