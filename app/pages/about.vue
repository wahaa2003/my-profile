
<template>
  <main class="main-content">

    <!-- 自我介紹 -->
    <section class="intro-section">
      <p class="eyebrow">ABOUT ME</p>

      <h1 class="page-title">關於我</h1>

      <p class="intro-text">
        你好，我是 Chen，目前就讀於中原大學（CYCU）。
        我正在學習網站開發相關技術，並透過實際製作網站，
        累積網頁設計與開發的經驗。
      </p>

      <p class="intro-text">
        這個個人網站是我整理學習成果與展示作品的地方。
        從頁面設計、內容安排到功能實作，
        希望能在不斷練習的過程中，逐步提升自己的網站開發能力。
      </p>
    </section>

    <!-- 學習方向 -->
    <section class="content-section" id="skills">
      <div class="section-heading">
        <p class="eyebrow">LEARNING JOURNEY</p>
        <h2 class="section-title">目前正在學習的技能</h2>
      </div>

      <div class="learning-content">
        <h3 class="learning-title">
          Website Architecture and Design
        </h3>

        <p class="section-text">
          目前的學習方向以網站架構與設計為主，
          從網頁的結構安排、版面配置到實際功能，
          逐步了解一個網站是如何建立與運作的。
        </p>

        <p class="section-text">
          目前也正在學習 Vue 與 Nuxt，
          並將所學應用在個人網站的製作上，
          透過實際操作熟悉網站開發的流程。
        </p>
      </div>
    </section>

    <!-- 學習興趣 -->
    <section class="content-section interest-section" id="interests">
      <div>
        <p class="eyebrow">INTERESTS</p>
        <h2 class="section-title">學習興趣</h2>
      </div>

      <div class="interest-content">
        <p class="section-text">
          目前尚未特別設定其他學習興趣，
          現階段主要將重心放在網站架構、設計與開發的學習上。
        </p>
      </div>
    </section>

  </main>
</template>

<style scoped>
.main-content {
  display: flex;
  flex-direction: column;
  gap: 48px;
}

/* 共用文字樣式 */
.eyebrow {
  margin-bottom: 12px;
  color: #858a70;
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 2px;
}

/* 自我介紹 */
.intro-section {
  padding: 12px 0 34px;
  border-bottom: 1px solid #e3e0d7;
}

.page-title {
  margin-bottom: 24px;
  color: #292b27;
  font-size: 2.5rem;
  font-weight: 700;
}

.intro-text {
  max-width: 855px;
  margin-bottom: 16px;
  color: #55584e;
  font-size: 1rem;
  line-height: 2;
}

/* 內容區塊 */
.content-section {
  display: flex;
  flex-direction: column;
  gap: 22px;
}

.section-heading {
  display: flex;
  flex-direction: column;
}

.section-title {
  margin: 0;
  color: #292b27;
  font-size: 1.55rem;
  font-weight: 700;
}

/* 學習方向 */
.learning-content {
  padding: 28px 30px;
  border: 1px solid #e2dfd5;
  border-radius: 12px;
  background: rgba(255, 255, 255, 0.55);
}

.learning-title {
  margin-bottom: 18px;
  color: #737d5c;
  font-size: 1.25rem;
  font-weight: 700;
}

.section-text {
  margin-bottom: 14px;
  color: #55584e;
  font-size: 0.98rem;
  line-height: 1.9;
}

.section-text:last-child {
  margin-bottom: 0;
}

/* 學習興趣 */
.interest-section {
  padding-top: 30px;
  border-top: 1px solid #e3e0d7;
}

.interest-content {
  max-width: 680px;
}

@media (max-width: 600px) {
  .main-content {
    gap: 36px;
  }

  .page-title {
    font-size: 2.1rem;
  }

  .intro-text {
    font-size: 0.95rem;
  }

  .learning-content {
    padding: 22px 20px;
  }

  .section-title {
    font-size: 1.4rem;
  }
}
</style>
