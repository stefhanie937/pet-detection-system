<template>
  <div class="detection-grid">
    <!-- Camera Section -->
    <div class="camera-section">
      <div class="card">
        <div class="card-header">
          <h2>🎥 Feed</h2>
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
              :ref="el => videoRef = el"
              autoplay
              playsinline
              muted
              v-show="isStreaming"
              class="live-video"
            ></video>
            
            <canvas
              :ref="el => canvasRef = el"
              v-show="isStreaming"
              class="live-canvas"
            ></canvas>
          </div>

          <!-- Controls -->
          <div class="controls">
            <button
              v-if="!isStreaming"
              @click="$emit('startCamera')"
              class="btn btn-start"
            >
              <span>▶</span>
              Start Camera
            </button>
            <button
              v-else
              @click="$emit('stopCamera')"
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
    <div class="sidebar-stats">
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
            v-for="pet in ['cat', 'dog', 'bird', 'rabbit', 'hamster']"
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
              <span class="pet-count">{{ stats[pet] || 0 }}</span>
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
</template>

<script>
export default {
  name: 'DetectionPage',
  props: {
    isStreaming: Boolean,
    error: String,
    videoRef: Object,
    canvasRef: Object,
    stats: Object,
    classColors: Object
  },
  methods: {
    capitalize(str) {
      return str.charAt(0).toUpperCase() + str.slice(1)
    }
  }
}
</script>

<style scoped>
.detection-grid {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 1.5rem;
  background: #0a1f2e;
  min-height: 100vh;
  padding: 1rem;
}

@media (max-width: 1024px) {
  .detection-grid {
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

.live-video, .live-canvas {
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
.sidebar-stats {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}
</style>