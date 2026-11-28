
<script setup>
import { ref, computed } from 'vue'
import ProjectCard from '~/components/ProjectCard.vue'

// 作品資料
const projects = [
  {
    id: 'vcc',
    title: 'VCC',
    description: '虛擬電廠',
    number: '01',
    image: '/images/vcc-cover.jpg',

    // 以下資料可以自行填寫
    category: '',
    date: '',
    role: '',
    technologies: [],
    details: '',
    url: '',
  },
  {
    id: 'personal-website',
    title: 'Personal Website',
    description: '使用 Vue 與 Nuxt 製作的個人網站',
    number: '02',
    image: '/images/personal-website.jpg',

    // 以下資料可以自行填寫
    category: '',
    date: '',
    role: '',
    technologies: [],
    details: '',
    url: '',
  },
]

// 搜尋關鍵字
const keyword = ref('')

// 篩選作品
const filteredProjects = computed(() => {
  const searchText = keyword.value.trim().toLowerCase()

  // 搜尋欄為空時，顯示全部作品
  if (searchText === '') {
    return projects
  }

  return projects.filter((project) => {
    const title = project.title.toLowerCase()
    const description = project.description.toLowerCase()

    return (
      title.includes(searchText) ||
      description.includes(searchText)
    )
  })
})
</script>

<template>
  <NuxtPage />

  <main class="main-content">
    <section class="projects-section">

      <!-- 頁面標題 -->
      <div class="page-heading">
        <p class="eyebrow">MY PORTFOLIO</p>
        <h1 class="page-title">作品介紹</h1>
        <p class="page-description">
          這裡整理了我的作品與學習成果，
          記錄每一次實作與探索的過程。
        </p>
      </div>

      <!-- 搜尋區域 -->
      <div class="search-section">
        <label for="project-keyword" class="search-label">
          搜尋作品
        </label>

        <input
          id="project-keyword"
          v-model="keyword"
          type="search"
          class="search-input"
          placeholder="輸入作品名稱或說明"
        />

        <p class="result-count">
          符合的作品：{{ filteredProjects.length }} 件
        </p>
      </div>

      <!-- 作品列表 -->
      <div
        v-if="filteredProjects.length > 0"
        class="projects-grid"
      >
        <ProjectCard
          v-for="project in filteredProjects"
          :key="project.id"
          :project="project"
        />
      </div>

      <p v-else class="empty-message">
        找不到符合的作品，請試試其他關鍵字。
      </p>

    </section>
  </main>
</template>

<style scoped>
.main-content {
  display: flex;
  flex-direction: column;
  gap: 48px;
}

.projects-section {
  display: flex;
  flex-direction: column;
  gap: 30px;
}

/* 頁面標題 */
.page-heading {
  padding-bottom: 28px;
  border-bottom: 1px solid #e3e0d7;
}

.eyebrow {
  margin-bottom: 12px;
  color: #858a70;
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 2px;
}

.page-title {
  margin-bottom: 14px;
  color: #292b27;
  font-size: 2.5rem;
  font-weight: 700;
}

.page-description {
  color: #77796f;
  font-size: 1rem;
  line-height: 1.9;
}

/* 搜尋區域 */
.search-section {
  display: flex;
  flex-direction: column;
}

.search-label {
  margin-bottom: 10px;
  color: #343b30;
  font-size: 0.95rem;
  font-weight: 600;
}

.search-input {
  width: 100%;
  padding: 13px 16px;
  border: 1px solid #d9d7ce;
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.72);
  color: #292b27;
  font-size: 0.95rem;
  outline: none;
  transition: border-color 0.2s;
}

.search-input:focus {
  border-color: #899273;
}

.result-count {
  margin-top: 12px;
  color: #858a70;
  font-size: 0.85rem;
}

/* 作品排列 */
.projects-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 24px;
}

.empty-message {
  padding: 40px 0;
  color: #77796f;
  text-align: center;
  font-size: 0.95rem;
}

@media (max-width: 600px) {
  .main-content {
    gap: 36px;
  }

  .page-title {
    font-size: 2.1rem;
  }

  .projects-grid {
    grid-template-columns: 1fr;
    gap: 20px;
  }
}
</style>
