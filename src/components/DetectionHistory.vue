<template>
  <div class="history-page">
    <div class="history-container">
      <!-- Header -->
      <div class="page-header">
        <h1>Detection History</h1>
        <p>Review all recorded pet detections</p>
      </div>

      <!-- Summary Cards -->
      <div class="summary-grid">
        <div class="summary-card">
          <div class="summary-label">Total Detections</div>
          <div class="summary-value">{{ totalDetections }}</div>
        </div>

        <div class="summary-card">
          <div class="summary-label">Most Common Pet</div>
          <div class="summary-value">{{ mostCommonPet }}</div>
        </div>

        <div class="summary-card">
          <div class="summary-label">Avg Confidence</div>
          <div class="summary-value">{{ avgConfidence }}%</div>
        </div>

        <div class="summary-card">
          <div class="summary-label">Today's Detections</div>
          <div class="summary-value">{{ todayDetections }}</div>
        </div>
      </div>

      <!-- Filters -->
      <div class="filters-card">
        <h3>Filters</h3>
        <div class="filters-grid">
          <select v-model="selectedPet" class="filter-select">
            <option value="">All Pets</option>
            <option value="Cat">Cat</option>
            <option value="Dog">Dog</option>
            <option value="Bird">Bird</option>
            <option value="Rabbit">Rabbit</option>
            <option value="Hamster">Hamster</option>
          </select>

          <input 
            v-model="selectedDate" 
            type="date" 
            class="filter-input" 
            placeholder="Select date" 
          />

          <select v-model="selectedConfidence" class="filter-select">
            <option value="">All Confidence Levels</option>
            <option value="90">Above 90%</option>
            <option value="80">Above 80%</option>
            <option value="70">Above 70%</option>
          </select>
        </div>

        <div class="filter-buttons">
          <button @click="exportCSV" class="btn btn-export">Export CSV</button>
          <button @click="refreshData" class="btn btn-refresh">Refresh</button>
          <button @click="clearFilters" class="btn btn-clear">Clear Filters</button>
        </div>
      </div>

      <!-- History Table -->
      <div class="table-card">
        <div class="table-header">
          <h3>History Table ({{ filteredData.length }} records)</h3>
        </div>
        <div class="table-wrapper">
          <table class="history-table">
            <thead>
              <tr>
                <th>Date & Time</th>
                <th>Type</th>
                <th>Confidence Score</th>
                <th>Thumbnail</th>
              </tr>
            </thead>
            <tbody>
              <tr v-if="filteredData.length === 0">
                <td colspan="4" class="no-data">
                  {{ historyData.length === 0 ? 'No detections recorded yet. Start detecting pets on the Detection page!' : 'No detections match your filters' }}
                </td>
              </tr>
              <tr v-for="(item, index) in filteredData" :key="index">
                <td>{{ formatDate(item.timestamp) }}</td>
                <td>
                  <span class="pet-badge" :class="`pet-${item.petType.toLowerCase()}`">
                    {{ item.petType }}
                  </span>
                </td>
                <td>
                  <span class="confidence-badge" :class="getConfidenceClass(item.confidence)">
                    {{ item.confidence }}%
                  </span>
                </td>
                <td>
                  <div 
                    class="thumbnail" 
                    :title="item.petType"
                    :style="{ background: getThumbnailGradient(item.petType) }"
                  ></div>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'DetectionHistory',
  data() {
    return {
      historyData: [],
      selectedPet: '',
      selectedDate: '',
      selectedConfidence: '',
      pollingInterval: null
    }
  },
  computed: {
    totalDetections() {
      return this.historyData.length
    },
    mostCommonPet() {
      if (this.historyData.length === 0) return 'N/A'
      const petCounts = {}
      this.historyData.forEach(item => {
        petCounts[item.petType] = (petCounts[item.petType] || 0) + 1
      })
      return Object.keys(petCounts).reduce((a, b) => 
        petCounts[a] > petCounts[b] ? a : b
      )
    },
    avgConfidence() {
      if (this.historyData.length === 0) return 0
      const sum = this.historyData.reduce((acc, item) => 
        acc + parseFloat(item.confidence), 0
      )
      return Math.round(sum / this.historyData.length)
    },
    todayDetections() {
      const today = new Date().toDateString()
      return this.historyData.filter(item => 
        new Date(item.timestamp).toDateString() === today
      ).length
    },
    filteredData() {
      return this.historyData.filter(item => {
        const petMatch = !this.selectedPet || item.petType === this.selectedPet
        const dateMatch = !this.selectedDate || 
          new Date(item.timestamp).toISOString().split('T')[0] === this.selectedDate
        const confidenceMatch = !this.selectedConfidence || 
          parseFloat(item.confidence) >= parseInt(this.selectedConfidence)
        return petMatch && dateMatch && confidenceMatch
      })
    }
  },
  mounted() {
    this.loadDetectionHistory()
    // Poll for updates every 2 seconds to sync with detection page
    this.pollingInterval = setInterval(() => {
      this.loadDetectionHistory()
    }, 2000)
  },
  beforeUnmount() {
    if (this.pollingInterval) {
      clearInterval(this.pollingInterval)
    }
  },
  methods: {
    loadDetectionHistory() {
      // Load detection history from localStorage
      try {
        const stored = localStorage.getItem('petDetectionHistory')
        if (stored) {
          this.historyData = JSON.parse(stored)
          // Sort by timestamp, newest first
          this.historyData.sort((a, b) => 
            new Date(b.timestamp) - new Date(a.timestamp)
          )
        }
      } catch (error) {
        console.error('Error loading detection history:', error)
      }
    },
    formatDate(timestamp) {
      const date = new Date(timestamp)
      return date.toLocaleString('en-US', {
        year: 'numeric',
        month: '2-digit',
        day: '2-digit',
        hour: '2-digit',
        minute: '2-digit',
        second: '2-digit',
        hour12: true
      })
    },
    getConfidenceClass(confidence) {
      const value = parseFloat(confidence)
      if (value >= 95) return 'confidence-high'
      if (value >= 85) return 'confidence-medium'
      return 'confidence-low'
    },
    getThumbnailGradient(petType) {
      const gradients = {
        'Cat': 'linear-gradient(135deg, #fbbf24, #f59e0b)',
        'Dog': 'linear-gradient(135deg, #8b5cf6, #7c3aed)',
        'Bird': 'linear-gradient(135deg, #06b6d4, #0891b2)',
        'Rabbit': 'linear-gradient(135deg, #ec4899, #db2777)',
        'Hamster': 'linear-gradient(135deg, #f97316, #ea580c)'
      }
      return gradients[petType] || 'linear-gradient(135deg, #d4af37, #7dd3c0)'
    },
    exportCSV() {
      if (this.filteredData.length === 0) {
        alert('No data to export')
        return
      }
      
      const headers = ['Date & Time', 'Pet Type', 'Confidence Score']
      const csv = [
        headers.join(','),
        ...this.filteredData.map(item => 
          [
            `"${this.formatDate(item.timestamp)}"`,
            item.petType,
            `${item.confidence}%`
          ].join(',')
        )
      ].join('\n')
      
      const blob = new Blob([csv], { type: 'text/csv' })
      const url = window.URL.createObjectURL(blob)
      const a = document.createElement('a')
      a.href = url
      a.download = `pet-detection-history-${new Date().toISOString().split('T')[0]}.csv`
      a.click()
      window.URL.revokeObjectURL(url)
    },
    refreshData() {
      this.loadDetectionHistory()
      console.log('Data refreshed successfully')
    },
    clearFilters() {
      this.selectedPet = ''
      this.selectedDate = ''
      this.selectedConfidence = ''
    }
  }
}
</script>

<style scoped>
.history-page {
  min-height: 100vh;
  padding: 1rem;
  background: #0a1f2e;
}

.history-container {
  max-width: 87.5rem;
  margin: 0 auto;
  padding: 0 1rem;
}

.page-header {
  text-align: center;
  margin-bottom: 2rem;
}

.page-header h1 {
  font-size: 2.5rem;
  font-weight: bold;
  color: white;
  margin-bottom: 0.5rem;
}

.page-header p {
  color: #9ca3af;
  font-size: 1rem;
}

.summary-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(15rem, 1fr));
  gap: 1rem;
  margin-bottom: 2rem;
}

.summary-card {
  background: #7a9ca5;
  backdrop-filter: blur(16px);
  border-radius: 1rem;
  padding: 1.5rem;
  border: 1px solid rgba(255, 255, 255, 0.1);
  transition: transform 0.2s;
}

.summary-card:hover {
  transform: translateY(-4px);
}

.summary-label {
  color: #1e293b;
  font-size: 0.875rem;
  margin-bottom: 0.5rem;
  font-weight: 500;
}

.summary-value {
  color: #000;
  font-size: 2.5rem;
  font-weight: bold;
}

.filters-card {
  background: #7a9ca5;
  backdrop-filter: blur(16px);
  border-radius: 1rem;
  padding: 1.5rem;
  border: 1px solid rgba(255, 255, 255, 0.1);
  margin-bottom: 2rem;
}

.filters-card h3 {
  color: #000;
  font-size: 1.25rem;
  font-weight: bold;
  margin-bottom: 1rem;
}

.filters-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(15rem, 1fr));
  gap: 1rem;
  margin-bottom: 1rem;
}

.filter-select,
.filter-input {
  background: #2d5f5d;
  color: white;
  padding: 0.75rem 1rem;
  border-radius: 0.5rem;
  border: none;
  font-size: 0.9375rem;
  transition: background 0.2s;
  cursor: pointer;
}

.filter-select:hover,
.filter-input:hover {
  background: #366b69;
}

.filter-select:focus,
.filter-input:focus {
  outline: 2px solid #10b981;
  outline-offset: 2px;
}

.filter-input::placeholder {
  color: rgba(255, 255, 255, 0.6);
}

.filter-input::-webkit-calendar-picker-indicator {
  filter: invert(1);
}

.filter-buttons {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.btn {
  padding: 0.5rem 1.5rem;
  border-radius: 0.5rem;
  border: none;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
  font-size: 0.9375rem;
}

.btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
}

.btn:active {
  transform: translateY(0);
}

.btn-export {
  background: #f59e0b;
  color: #000;
}

.btn-refresh {
  background: #10b981;
  color: white;
}

.btn-clear {
  background: #ef4444;
  color: white;
}

.table-card {
  background: #7a9ca5;
  backdrop-filter: blur(16px);
  border-radius: 1rem;
  border: 1px solid rgba(255, 255, 255, 0.1);
  overflow: hidden;
}

.table-header {
  padding: 1rem 1.5rem;
  border-bottom: 1px solid rgba(0, 0, 0, 0.1);
}

.table-header h3 {
  color: #000;
  font-size: 1.25rem;
  font-weight: bold;
}

.table-wrapper {
  overflow-x: auto;
}

.history-table {
  width: 100%;
  border-collapse: collapse;
}

.history-table thead tr {
  background: #2d5f5d;
}

.history-table th {
  padding: 1rem 1.5rem;
  text-align: left;
  color: #d1d5db;
  font-weight: 600;
  font-size: 0.875rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.history-table tbody tr {
  border-top: 1px solid rgba(0, 0, 0, 0.1);
  transition: background 0.2s;
}

.history-table tbody tr:hover {
  background: rgba(0, 0, 0, 0.05);
}

.history-table td {
  padding: 1rem 1.5rem;
  color: #000;
  font-size: 0.9375rem;
}

.no-data {
  text-align: center;
  color: #64748b;
  font-style: italic;
  padding: 2rem !important;
}

.pet-badge {
  display: inline-block;
  padding: 0.25rem 0.75rem;
  border-radius: 1rem;
  font-size: 0.875rem;
  font-weight: 600;
}

.pet-cat {
  background: #fbbf24;
  color: #000;
}

.pet-dog {
  background: #8b5cf6;
  color: white;
}

.pet-bird {
  background: #06b6d4;
  color: white;
}

.pet-rabbit {
  background: #ec4899;
  color: white;
}

.pet-hamster {
  background: #f97316;
  color: white;
}

.confidence-badge {
  display: inline-block;
  padding: 0.25rem 0.75rem;
  border-radius: 1rem;
  font-size: 0.875rem;
  font-weight: 600;
}

.confidence-high {
  background: #10b981;
  color: white;
}

.confidence-medium {
  background: #f59e0b;
  color: #000;
}

.confidence-low {
  background: #ef4444;
  color: white;
}

.thumbnail {
  width: 3rem;
  height: 3rem;
  border-radius: 0.5rem;
  transition: transform 0.2s;
  cursor: pointer;
}

.thumbnail:hover {
  transform: scale(1.1);
}

@media (max-width: 768px) {
  .page-header h1 {
    font-size: 2rem;
  }

  .page-header p {
    font-size: 0.9375rem;
  }

  .summary-value {
    font-size: 2rem;
  }

  .filters-grid {
    grid-template-columns: 1fr;
  }

  .filter-buttons {
    flex-direction: column;
  }

  .btn {
    width: 100%;
  }

  .history-table th,
  .history-table td {
    padding: 0.75rem 1rem;
    font-size: 0.875rem;
  }

  .thumbnail {
    width: 2.5rem;
    height: 2.5rem;
  }
}

@media (max-width: 480px) {
  .history-page {
    padding: 0.5rem;
  }

  .page-header h1 {
    font-size: 1.75rem;
  }

  .summary-grid {
    grid-template-columns: 1fr;
  }

  .summary-value {
    font-size: 1.75rem;
  }

  .history-table {
    font-size: 0.8125rem;
  }

  .history-table th,
  .history-table td {
    padding: 0.5rem 0.75rem;
  }
}
</style>