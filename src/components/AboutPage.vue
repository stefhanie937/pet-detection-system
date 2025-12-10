<template>
  <div class="about-page">
    <div class="about-container">
      <!-- Header -->
      <div class="page-header">
        <h1>About</h1>
        <p>A friendly and intelligent way to monitor your pets.</p>
      </div>

      <!-- Project Overview -->
      <section class="section">
        <h2 class="section-title">Project Overview</h2>
        <div class="overview-grid">
          <div 
            v-for="(item, index) in overviewItems" 
            :key="index"
            class="overview-card"
          >
            <h3>{{ item.title }}</h3>
            <p>{{ item.desc }}</p>
          </div>
        </div>
      </section>

      <!-- Technical Details -->
      <div class="tech-grid">
        <div 
          v-for="(item, index) in techStats" 
          :key="index"
          class="tech-card"
        >
          <div class="tech-label">{{ item.label }}</div>
          <div class="tech-value">{{ item.value }}</div>
        </div>
      </div>

      <!-- FAQ and Team -->
      <div class="bottom-grid">
        <!-- Interactive FAQ -->
        <div class="faq-card">
          <h3>Frequently Asked Questions</h3>
          <div class="faq-list">
            <div 
              v-for="(faq, index) in faqs" 
              :key="index"
              class="faq-item"
              :class="{ 'faq-open': openFaq === index }"
            >
              <button 
                class="faq-question"
                @click="toggleFaq(index)"
              >
                <span>{{ faq.question }}</span>
                <span class="faq-icon">{{ openFaq === index ? '▲' : '▼' }}</span>
              </button>
              <div class="faq-answer" :class="{ 'show': openFaq === index }">
                <p>{{ faq.answer }}</p>
              </div>
            </div>
          </div>
        </div>

        <!-- Team Card -->
        <div class="team-card">
          <h3>Team Members</h3>
          <div class="team-list">
            <div 
              v-for="(member, index) in teamMembers" 
              :key="index"
              class="team-member"
            >
              <div class="member-avatar">{{ member.charAt(0) }}</div>
              <span>{{ member }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'AboutPage',
  data() {
    return {
      openFaq: null,
      overviewItems: [
        {
          title: 'Purpose',
          desc: 'Provides real-time recognition of pets to help owners keep track of activity and safety.'
        },
        {
          title: 'How It Works',
          desc: 'Powered by a trained neural network analyzing camera frames to detect known animals.'
        },
        {
          title: 'Who Uses It',
          desc: 'Designed for pet owners, veterinarians, shelters, and home monitoring systems.'
        }
      ],
      techStats: [
        { label: 'Model', value: 'YOLOv8n' },
        { label: 'Pet Types', value: '5' },
        { label: 'Dataset', value: '200k Images' },
        { label: 'Accuracy', value: '91%' }
      ],
      faqs: [
        {
          question: "What pets can the system detect?",
          answer: "Our system can detect 5 common pet types including dogs, cats, birds, rabbits, and hamsters. The YOLOv8n model is trained on 200,000 images to ensure accurate recognition across different breeds and sizes."
        },
        {
          question: "Do I need a high-quality camera?",
          answer: "No, our system works with standard webcams and most smartphone cameras. While higher resolution helps, the model is optimized to work efficiently with cameras of 720p or better."
        },
        {
          question: "Is my data stored?",
          answer: "No, all processing happens in real-time on your device. We don't store any video feeds or images. Your privacy and your pet's safety are our top priorities."
        },
        {
          question: "Can I add more pet types?",
          answer: "Currently, the system supports the 5 trained pet types. However, we're working on a custom training feature that will allow users to add their own pet categories in future updates."
        }
      ],
      teamMembers: [
        'Stefhanie Ann V. Batucan',
        'Nesfhe Nina S. Magsanay',
        'Shiloh P. Pacoy'
      ]
    }
  },
  methods: {
    toggleFaq(index) {
      this.openFaq = this.openFaq === index ? null : index;
    }
  }
}
</script>

<style scoped>
.about-page {
  min-height: 100vh;
  padding: 1rem;
  background: #0a1f2e;
}

.about-container {
  max-width: 87.5rem;
  margin: 0 auto;
  padding: 0 1rem;
}

.page-header {
  text-align: center;
  margin-bottom: 3rem;
  padding-top: 2rem;
}

.page-header h1 {
  font-size: clamp(2rem, 5vw, 2.5rem);
  font-weight: bold;
  color: white;
  margin-bottom: 0.5rem;
}

.page-header p {
  color: #9ca3af;
  font-size: clamp(0.875rem, 2vw, 1rem);
}

.section {
  margin-bottom: 3rem;
}

.section-title {
  color: white;
  font-size: clamp(1.25rem, 3vw, 1.5rem);
  font-weight: bold;
  margin-bottom: 1.5rem;
}

.overview-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(18rem, 100%), 1fr));
  gap: 1.5rem;
}

.overview-card {
  background: #7a9ca5;
  backdrop-filter: blur(16px);
  border-radius: 1rem;
  padding: 1.5rem;
  border: 1px solid rgba(255, 255, 255, 0.1);
  transition: transform 0.2s ease;
  cursor: default;
}

.overview-card:hover {
  transform: translateY(-4px);
}

.overview-card h3 {
  color: #000;
  font-size: 1.25rem;
  font-weight: bold;
  margin-bottom: 0.75rem;
}

.overview-card p {
  color: #000;
  line-height: 1.6;
  font-size: 0.9375rem;
}

.tech-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(10rem, 100%), 1fr));
  gap: 1rem;
  margin-bottom: 3rem;
}

.tech-card {
  background: #2d5f5d;
  backdrop-filter: blur(16px);
  border-radius: 1rem;
  padding: 1.5rem;
  border: 1px solid rgba(255, 255, 255, 0.1);
  text-align: center;
  transition: transform 0.2s ease;
}

.tech-card:hover {
  transform: scale(1.05);
}

.tech-label {
  color: #d1d5db;
  font-size: 0.875rem;
  margin-bottom: 0.5rem;
}

.tech-value {
  color: white;
  font-size: clamp(1.5rem, 4vw, 1.75rem);
  font-weight: bold;
}

.bottom-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(20rem, 100%), 1fr));
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.faq-card,
.team-card {
  background: #7a9ca5;
  backdrop-filter: blur(16px);
  border-radius: 1rem;
  padding: 1.5rem;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.faq-card h3,
.team-card h3 {
  color: #000;
  font-size: 1.25rem;
  font-weight: bold;
  margin-bottom: 1rem;
}

.faq-list {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.faq-item {
  background: rgba(255, 255, 255, 0.05);
  border-radius: 0.5rem;
  overflow: hidden;
  transition: all 0.3s ease;
}

.faq-item.faq-open {
  background: rgba(255, 255, 255, 0.15);
}

.faq-question {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1rem;
  background: transparent;
  border: none;
  cursor: pointer;
  color: #000;
  font-weight: 600;
  font-size: clamp(0.875rem, 2vw, 0.9375rem);
  text-align: left;
  gap: 0.75rem;
  font-family: inherit;
}

.faq-question:hover {
  background: rgba(255, 255, 255, 0.08);
}

.faq-icon {
  color: #d4af37;
  font-size: 1rem;
  flex-shrink: 0;
  transition: transform 0.3s ease;
}

.faq-answer {
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.3s ease;
}

.faq-answer.show {
  max-height: 500px;
}

.faq-answer p {
  padding: 0 1rem 1rem 1rem;
  color: #000;
  line-height: 1.6;
  font-size: clamp(0.8125rem, 1.8vw, 0.875rem);
  word-wrap: break-word;
  overflow-wrap: break-word;
}

.team-list {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.team-member {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.5rem;
  border-radius: 0.5rem;
  transition: background 0.2s ease;
  color: #000;
  font-weight: 600;
  font-size: 0.9375rem;
}

.team-member:hover {
  background: rgba(255, 255, 255, 0.1);
}

.member-avatar {
  width: 3rem;
  height: 3rem;
  background: linear-gradient(135deg, #d4af37, #7dd3c0);
  border-radius: 50%;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-weight: bold;
  font-size: 1.25rem;
}

@media (max-width: 768px) {
  .overview-grid,
  .bottom-grid {
    grid-template-columns: 1fr;
  }

  .tech-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .page-header {
    padding-top: 1rem;
    margin-bottom: 2rem;
  }

  .section {
    margin-bottom: 2rem;
  }

  .faq-question {
    padding: 0.875rem;
    gap: 0.5rem;
    align-items: flex-start;
  }

  .faq-question span:first-child {
    flex: 1;
    line-height: 1.4;
  }

  .faq-icon {
    font-size: 0.875rem;
    margin-top: 0.125rem;
  }

  .faq-answer p {
    padding: 0 0.875rem 0.875rem 0.875rem;
    line-height: 1.5;
  }

  .faq-card,
  .team-card {
    padding: 1.25rem;
  }
}

@media (max-width: 480px) {
  .about-page {
    padding: 0.75rem;
  }

  .about-container {
    padding: 0 0.5rem;
  }

  .faq-question {
    padding: 0.75rem;
  }

  .faq-answer p {
    padding: 0 0.75rem 0.75rem 0.75rem;
  }

  .tech-grid {
    grid-template-columns: 1fr;
  }

  .overview-card,
  .tech-card,
  .faq-card,
  .team-card {
    padding: 1rem;
  }

  .member-avatar {
    width: 2.5rem;
    height: 2.5rem;
    font-size: 1rem;
  }

  .team-member span {
    font-size: 0.875rem;
  }
}
</style>