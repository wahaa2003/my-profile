<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

defineProps({
  project: {
    type: Object,
    required: true,
  },
})

const isImageOpen = ref(false)

function openImage() {
  isImageOpen.value = true
}

function closeImage() {
  isImageOpen.value = false
}

function handleKeydown(event) {
  if (event.key === 'Escape') {
    closeImage()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})
</script>

<template>
  <article class="project-card">

    <!-- 作品編號 -->
    <div class="project-top">
      <span class="project-number">
        {{ project.number }}
      </span>

      <span class="project-category">
        {{ project.category || 'PROJECT' }}
      </span>
    </div>

    <!-- 作品圖片 -->
    <button type="button" class="image-button" @click="openImage" :aria-label="'放大查看 ' + project.title + ' 的圖片'">
      <img :src="project.image" :alt="project.title" class="project-image" />

      <span class="image-hint">點擊放大 ↗</span>
    </button>

    <NuxtLink :to="`/projects/${project.id}`" class="detail-link">
      查看作品介紹 →
    </NuxtLink>
    
    <!-- 圖片燈箱 -->
    <Teleport to="body">
      <div v-if="isImageOpen" class="image-overlay" @click.self="closeImage">
        <button type="button" class="close-button" aria-label="關閉圖片" @click="closeImage">
          ×
        </button>

        <img :src="project.image" :alt="project.title" class="expanded-image" />
      </div>
    </Teleport>

    <!-- 作品基本資訊 -->
    <div class="project-info">
      <h2 class="project-title">
        {{ project.title }}
      </h2>

      <p class="project-description">
        {{ project.description }}
      </p>
    </div>

    <!-- 作品詳細資料 -->
    <div v-if="project.date || project.role || project.technologies.length > 0 || project.details"
      class="project-details">
      <div v-if="project.date" class="detail-item">
        <span class="detail-label">製作時間</span>
        <p>{{ project.date }}</p>
      </div>

      <div v-if="project.role" class="detail-item">
        <span class="detail-label">負責內容</span>
        <p>{{ project.role }}</p>
      </div>

      <div v-if="project.technologies.length > 0" class="detail-item">
        <span class="detail-label">使用技術</span>

        <div class="technology-list">
          <span v-for="technology in project.technologies" :key="technology" class="technology-item">
            {{ technology }}
          </span>
        </div>
      </div>

      <div v-if="project.details" class="detail-item">
        <span class="detail-label">作品介紹</span>
        <p class="project-details-text">
          {{ project.details }}
        </p>
      </div>
    </div>

    <!-- 作品連結 -->
    <div class="project-bottom">
      <span>PROJECT INFORMATION</span>

      <a v-if="project.url" :href="project.url" target="_blank" rel="noopener noreferrer" class="project-link">
        查看作品 ↗
      </a>
    </div>

  </article>
</template>

<style scoped>
.project-card {
  display: flex;
  flex-direction: column;
  padding: 22px;
  border: 1px solid #e2dfd5;
  border-radius: 12px;
  background: rgba(255, 255, 255, 0.72);
  transition: transform 0.2s, box-shadow 0.2s;
}

.project-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 25px rgba(49, 52, 43, 0.07);
}

/* 作品編號 */
.project-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 18px;
}

.project-number {
  color: #8b9276;
  font-size: 0.85rem;
  font-weight: 700;
}

.project-category {
  color: #a0a195;
  font-size: 0.68rem;
  letter-spacing: 1.3px;
}

/* 作品圖片 */
.image-button {
  position: relative;
  display: block;
  width: 100%;
  padding: 0;
  overflow: hidden;
  border: none;
  border-radius: 8px;
  background: #eeede7;
  cursor: zoom-in;
}

.project-image {
  display: block;
  width: 100%;
  aspect-ratio: 2 / 1;
  object-fit: cover;
  transition: transform 0.3s;
}

.image-button:hover .project-image {
  transform: scale(1.04);
}

.image-hint {
  position: absolute;
  right: 10px;
  bottom: 10px;
  padding: 7px 11px;
  border-radius: 5px;
  background: rgba(41, 43, 39, 0.75);
  color: white;
  font-size: 0.72rem;
}

.detail-link {
  display: inline-block;
  margin-top: 20px;
  color: #77796b;
  font-size: 0.9rem;
  text-decoration: none;
}

.detail-link:hover {
  color: #393a32;
}


/* 圖片燈箱 */
.image-overlay {
  position: fixed;
  inset: 0;
  z-index: 9999;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 7vh 8vw;
  background: rgba(20, 21, 19, 0.82);
  cursor: zoom-out;
}

.expanded-image {
  display: block;
  max-width: 100%;
  max-height: 86vh;
  width: auto;
  height: auto;
  object-fit: contain;
  border-radius: 4px;
  box-shadow: 0 15px 50px rgba(0, 0, 0, 0.3);
  cursor: default;
}

/* 關閉按鈕 */
.close-button {
  position: absolute;
  top: 20px;
  right: 28px;
  display: flex;
  justify-content: center;
  align-items: center;
  width: 46px;
  height: 46px;
  border: none;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.15);
  color: white;
  font-size: 2rem;
  line-height: 1;
  cursor: pointer;
  transition: background 0.2s;
}

.close-button:hover {
  background: rgba(255, 255, 255, 0.3);
}

/* 作品基本資訊 */
.project-info {
  margin: 22px 0;
}

.project-title {
  margin-bottom: 8px;
  color: #343b30;
  font-size: 1.65rem;
  font-weight: 700;
}

.project-description {
  color: #77796f;
  font-size: 0.95rem;
  line-height: 1.8;
}

/* 詳細資料 */
.project-details {
  display: flex;
  flex-direction: column;
  gap: 18px;
  padding: 20px 0;
  border-top: 1px solid #e4e1d8;
}

.detail-item p {
  margin-top: 6px;
  color: #55584e;
  font-size: 0.9rem;
  line-height: 1.8;
  white-space: pre-line;
}

.detail-label {
  color: #858a70;
  font-size: 0.78rem;
  font-weight: 700;
}

.technology-list {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 10px;
}

.technology-item {
  padding: 6px 10px;
  border: 1px solid #d8dccb;
  border-radius: 5px;
  background: #f0f1e9;
  color: #59634a;
  font-size: 0.78rem;
}

.project-details-text {
  white-space: pre-line;
}

/* 底部 */
.project-bottom {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
  margin-top: auto;
  padding-top: 18px;
  border-top: 1px solid #e4e1d8;
}

.project-bottom>span {
  color: #a0a195;
  font-size: 0.65rem;
  letter-spacing: 1px;
}

.project-link {
  color: #737d5c;
  font-size: 0.85rem;
  font-weight: 600;
  text-decoration: none;
}

.project-link:hover {
  color: #343b30;
}

@media (max-width: 600px) {
  .project-card {
    padding: 18px;
  }

  .project-title {
    font-size: 1.45rem;
  }

  .image-overlay {
    padding: 60px 16px;
  }

  .expanded-image {
    max-width: 100%;
    max-height: 80vh;
  }

  .close-button {
    top: 12px;
    right: 14px;
  }
}
</style>
