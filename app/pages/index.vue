<script setup>
import { ref } from 'vue'

const displayName = 'Chen'
const introduction = 'CYCU student'

// 介紹展開與收起
const isExpanded = ref(false)

function toggleIntroduction() {
  isExpanded.value = !isExpanded.value
}

// 精選作品
const featuredProjects = [
  {
    id: 'vcc',
    title: 'VCC',
    description: '虛擬電廠',
    number: '01',
    image: '/images/vcc-cover.jpg',
  },
  {
    id: 'personal-website',
    title: 'Personal Website',
    description: '使用 Vue 與 Nuxt 製作的個人網站',
    number: '02',
    image: '/images/personal-website.jpg',
  },
]

// 目前正在學習的技能
const skills = [
  'Website Architecture and Design',
]
</script>

<template>
  <main class="main-content">

    <!-- 個人介紹 -->
    <section class="hero-section">
      <p class="eyebrow">WELCOME TO MY PORTFOLIO</p>

      <h1 class="hero-title">
        Hi, I'm <span>{{ displayName }}.</span>
      </h1>

      <p class="hero-subtitle">
        {{ introduction }}
      </p>

      <div class="hero-line"></div>

      <p class="hero-description">
        歡迎來到我的個人網站。這裡展示我的個人介紹、
        目前的學習方向，以及網站開發相關作品。
      </p>

      <p v-if="isExpanded" class="hero-description expanded-text">
        I am currently learning Vue and developing my personal website.
        I hope to improve my website development skills.
      </p>

      <button
        type="button"
        class="read-button"
        @click="toggleIntroduction"
      >
        {{ isExpanded ? '收起介紹' : '閱讀更多' }}
        <span>{{ isExpanded ? '−' : '+' }}</span>
      </button>

      <div class="hero-number">01 / PORTFOLIO</div>
    </section>

    <!-- 精選作品 -->
    <section class="content-section">
      <div class="section-heading">
        <div>
          <p class="eyebrow">SELECTED WORK</p>
          <h2 class="section-title">精選作品</h2>
        </div>

        <NuxtLink to="/projects" class="section-link">
          查看全部作品 ↗
        </NuxtLink>
      </div>

      <div class="projects-grid">
        <article
          v-for="project in featuredProjects"
          :key="project.id"
          class="project-card"
        >
          <div class="project-top">
            <span class="project-number">{{ project.number }}</span>
            <span class="project-category">PROJECT</span>
          </div>

          <img
            :src="project.image"
            :alt="project.title"
            class="project-image"
          />

          <div class="project-info">
            <h3>{{ project.title }}</h3>
            <p>{{ project.description }}</p>
          </div>

          <div class="project-bottom">
            <span>FEATURED WORK</span>
            <span class="project-arrow">↗</span>
          </div>
        </article>
      </div>
    </section>

    <!-- 技能與學習方向 -->
    <section class="content-section learning-section">
      <div>
        <p class="eyebrow">LEARNING JOURNEY</p>
        <h2 class="section-title">技能與學習方向</h2>
      </div>

      <div class="learning-content">
        <p class="learning-description">
          目前持續學習網站架構與設計，
          並透過實際作品練習網站開發。
        </p>

        <div class="skills-list">
          <span
            v-for="skill in skills"
            :key="skill"
            class="skill-item"
          >
            {{ skill }}
          </span>
        </div>

        <NuxtLink to="/about" class="learning-link">
          了解更多關於我 ↗
        </NuxtLink>
      </div>
    </section>

  </main>
</template>

<style scoped>
.main-content {
  display: flex;
  flex-direction: column;
  gap: 72px;
}

.hero-section {
  position: relative;
  padding: 52px 44px;
  overflow: hidden;
  border: 1px solid #e3e0d7;
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.72);
  box-shadow: 0 12px 35px rgba(49, 52, 43, 0.04);
}

.eyebrow {
  margin-bottom: 14px;
  color: #858a70;
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 2px;
}

.hero-title {
  margin-bottom: 10px;
  color: #292b27;
  font-size: 3.2rem;
  font-weight: 700;
  letter-spacing: -1.5px;
}

.hero-title span {
  color: #737d5c;
}

.hero-subtitle {
  color: #77796f;
  font-size: 1.1rem;
}

.hero-line {
  width: 48px;
  height: 3px;
  margin: 30px 0;
  border-radius: 3px;
  background: #899273;
}

.hero-description {
  max-width: 560px;
  color: #55584e;
  font-size: 1rem;
  line-height: 1.9;
}

.expanded-text {
  margin-top: 12px;
}

.read-button {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  margin-top: 24px;
  padding: 11px 18px;
  border: 1px solid #454c3d;
  border-radius: 6px;
  background: #454c3d;
  color: white;
  font-size: 0.9rem;
  cursor: pointer;
  transition: background 0.2s;
}

.read-button:hover {
  background: #626d52;
}

.read-button span {
  font-size: 1.1rem;
}

.hero-number {
  position: absolute;
  right: 38px;
  bottom: 34px;
  color: #b1b2a7;
  font-size: 0.7rem;
  letter-spacing: 1.5px;
}

.content-section {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.section-heading {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  gap: 20px;
}

.section-title {
  margin: 0;
  color: #292b27;
  font-size: 1.65rem;
  font-weight: 700;
}

.section-link,
.learning-link {
  color: #727b5d;
  font-size: 0.9rem;
  font-weight: 600;
  text-decoration: none;
  transition: color 0.2s;
}

.section-link:hover,
.learning-link:hover {
  color: #343b30;
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 18px;
}

.project-card {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  min-height: 230px;
  padding: 24px;
  border: 1px solid #e2dfd5;
  border-radius: 12px;
  background: rgba(255, 255, 255, 0.72);
  transition: transform 0.2s, box-shadow 0.2s;
}

.project-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 25px rgba(49, 52, 43, 0.07);
}

/* 作品圖片 */
.project-image {
  width: 100%;
  aspect-ratio: 2 / 0.9;
  margin-top: 22px;
  border-radius: 8px;
  object-fit: cover;
}

.project-top,
.project-bottom {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.project-number {
  color: #8b9276;
  font-size: 0.85rem;
  font-weight: 700;
}

.project-category,
.project-bottom span:first-child {
  color: #a0a195;
  font-size: 0.68rem;
  letter-spacing: 1.3px;
}

.project-info {
  margin: 28px 0;
}

.project-info h3 {
  margin-bottom: 8px;
  color: #343b30;
  font-size: 1.8rem;
}

.project-info p {
  color: #77796f;
  font-size: 0.95rem;
}

.project-arrow {
  color: #737d5c;
  font-size: 1.2rem;
}

.learning-section {
  padding: 32px;
  border: 1px solid #e2dfd5;
  border-radius: 12px;
  background: rgba(255, 255, 255, 0.55);
}

.learning-content {
  padding-top: 18px;
  border-top: 1px solid #e4e1d8;
}

.learning-description {
  margin-bottom: 20px;
  color: #55584e;
  font-size: 0.98rem;
  line-height: 1.9;
}

.skills-list {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 24px;
}

.skill-item {
  padding: 10px 15px;
  border: 1px solid #d8dccb;
  border-radius: 6px;
  background: #f0f1e9;
  color: #59634a;
  font-size: 0.85rem;
}

@media (max-width: 600px) {
  .main-content {
    gap: 48px;
  }

  .hero-section {
    padding: 34px 24px 58px;
  }

  .hero-title {
    font-size: 2.4rem;
  }

  .hero-number {
    right: 22px;
    bottom: 22px;
  }

  .section-heading {
    align-items: flex-start;
    flex-direction: column;
    gap: 12px;
  }

  .projects-grid {
    grid-template-columns: 1fr;
  }

  .learning-section {
    padding: 24px;
  }
}
</style>