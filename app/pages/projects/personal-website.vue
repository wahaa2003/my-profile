
<template>
  <main class="main-content">
    <article class="project-detail">
      <NuxtLink to="/projects" class="back-link">
        ← 返回作品列表
      </NuxtLink>

      <header class="project-header">
        <p class="eyebrow">PROJECT 02 · PERSONAL WEBSITE</p>
        <h1 class="project-title">Personal Website</h1>
        <p class="project-subtitle">
          從 Vue 到 Nuxt，打造自己的作品展示空間。
        </p>
        <div class="project-tags">
          <span>Vue</span>
          <span>Nuxt</span>
          <span>Web Design</span>
        </div>
      </header>

      <div class="cover-image">
        <img
          src="/images/personal-website.jpg"
          alt="Personal Website 網站作品"
        />
      </div>

      <section class="content-section">
        <p class="section-number">01 / OVERVIEW</p>
        <h2>作品概述</h2>
        <p>
          這是一個以 Vue 與 Nuxt 製作的個人網站，
          用來整理自己的作品、呈現學習成果，
          也記錄自己在網站設計與開發過程中的成長。
        </p>
        <p>
          我希望網站不只是放置作品的地方，
          也能讓瀏覽者透過不同頁面，逐步認識作品的內容、
          製作方式，以及背後的想法。
        </p>
      </section>

      <section class="content-section">
        <p class="section-number">02 / MOTIVATION</p>
        <h2>製作動機</h2>
        <p>
          在學習網站開發的過程中，我希望能將學到的知識
          實際運用在一個完整的作品上，而不是只停留在
          單一功能或課堂練習。
        </p>
        <p>
          因此，我決定製作一個屬於自己的網站，
          將作品與個人介紹集中整理，讓內容有清楚的架構，
          也讓自己能持續更新與累積成果。
        </p>
      </section>

      <section class="content-section">
        <p class="section-number">03 / DEVELOPMENT</p>
        <h2>製作過程</h2>
        <p>
          網站的製作從原本使用 Vue 建立頁面開始，
          再進一步學習 Nuxt 的專案架構與頁面管理方式。
          透過實際修改與測試，逐步將原本的內容整理成
          多個具有不同用途的頁面。
        </p>

        <div class="process-list">
          <div class="process-item">
            <span class="process-number">01</span>
            <div>
              <h3>整理網站內容</h3>
              <p>
                規劃首頁、關於我與作品介紹等頁面，
                讓網站內容有清楚的分類與瀏覽順序。
              </p>
            </div>
          </div>

          <div class="process-item">
            <span class="process-number">02</span>
            <div>
              <h3>建立頁面與元件</h3>
              <p>
                使用 Nuxt 的頁面架構管理不同頁面，
                並將作品卡片等重複使用的內容拆分成元件。
              </p>
            </div>
          </div>

          <div class="process-item">
            <span class="process-number">03</span>
            <div>
              <h3>加入互動功能</h3>
              <p>
                加入作品搜尋、圖片放大檢視與作品詳細介紹頁面，
                讓瀏覽者能更方便地查看網站內容。
              </p>
            </div>
          </div>

          <div class="process-item">
            <span class="process-number">04</span>
            <div>
              <h3>調整視覺與版面</h3>
              <p>
                反覆調整頁面寬度、間距、圖片與整體配色，
                讓網站維持一致的視覺風格，
                同時保留內容閱讀上的舒適度。
              </p>
            </div>
          </div>
        </div>
      </section>

      <section class="content-section">
        <p class="section-number">04 / FEATURES</p>
        <h2>網站功能</h2>

        <div class="feature-grid">
          <div class="feature-item">
            <span class="feature-index">01</span>
            <h3>作品搜尋</h3>
            <p>
              可以依照作品名稱或說明搜尋，
              快速找到想查看的內容。
            </p>
          </div>

          <div class="feature-item">
            <span class="feature-index">02</span>
            <h3>圖片檢視</h3>
            <p>
              點擊作品圖片即可在網站中放大檢視，
              並能透過關閉按鈕或鍵盤操作返回。
            </p>
          </div>

          <div class="feature-item">
            <span class="feature-index">03</span>
            <h3>作品詳細頁面</h3>
            <p>
              每個作品都有獨立介紹頁面，
              能進一步呈現作品背景與相關內容。
            </p>
          </div>

          <div class="feature-item">
            <span class="feature-index">04</span>
            <h3>共用網站版型</h3>
            <p>
              使用共用版型整理網站導覽與頁尾，
              讓不同頁面維持一致的瀏覽體驗。
            </p>
          </div>
        </div>
      </section>

      <section class="content-section">
        <p class="section-number">05 / REFLECTION</p>
        <h2>學習與收穫</h2>
        <p>
          這次製作讓我不再只是單獨練習 Vue 的語法，
          而是開始思考如何將不同功能整合成一個完整的網站。
        </p>
        <p>
          從頁面規劃、元件拆分，到搜尋功能與頁面導覽，
          每個部分都需要實際操作、測試並調整。
          過程中也讓我更熟悉 Vue 與 Nuxt 的使用方式，
          理解網站不只是畫面呈現，
          還需要考慮內容組織與使用者的瀏覽體驗。
        </p>
        <p>
          目前這個網站也是持續累積中的作品，
          未來會隨著新的學習與實作成果，
          持續補充內容與調整功能。
        </p>
      </section>

      <footer class="project-footer">
        <p>THANK YOU FOR VIEWING</p>
        <h2>探索更多作品</h2>
        <NuxtLink to="/projects" class="more-link">
          返回作品列表 →
        </NuxtLink>
      </footer>
    </article>
  </main>
</template>

<style scoped>
.main-content {
  width: 100%;
  padding: 56px 24px 100px;
}

.project-detail {
  max-width: 900px;
  margin: 0 auto;
}

.back-link {
  display: inline-block;
  margin-bottom: 52px;
  color: #777064;
  text-decoration: none;
  font-size: 14px;
  transition: color 0.2s;
}

.back-link:hover {
  color: #a87950;
}

.project-header {
  margin-bottom: 42px;
}

.eyebrow,
.section-number {
  color: #a87950;
  font-size: 12px;
  letter-spacing: 2px;
  font-weight: 600;
}

.project-title {
  margin: 16px 0 12px;
  color: #302d28;
  font-size: clamp(36px, 6vw, 58px);
  font-weight: 500;
  letter-spacing: -1.5px;
}

.project-subtitle {
  color: #777064;
  font-size: 17px;
  line-height: 1.8;
}

.project-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-top: 24px;
}

.project-tags span {
  padding: 7px 13px;
  border: 1px solid #ded8ce;
  border-radius: 30px;
  color: #777064;
  font-size: 12px;
}

.cover-image {
  width: 100%;
  margin-bottom: 80px;
  overflow: hidden;
  border-radius: 4px;
  background: #eee9e0;
}

.cover-image img {
  display: block;
  width: 100%;
  height: auto;
  object-fit: cover;
}

.content-section {
  margin-bottom: 76px;
}

.section-number {
  margin-bottom: 14px;
}

.content-section h2 {
  margin-bottom: 24px;
  color: #302d28;
  font-size: 28px;
  font-weight: 500;
}

.content-section > p:not(.section-number) {
  margin-bottom: 16px;
  color: #716b61;
  font-size: 15px;
  line-height: 2.1;
}

.process-list {
  margin-top: 36px;
  border-top: 1px solid #e5dfd5;
}

.process-item {
  display: grid;
  grid-template-columns: 70px 1fr;
  gap: 20px;
  padding: 26px 0;
  border-bottom: 1px solid #e5dfd5;
}

.process-number,
.feature-index {
  color: #a87950;
  font-size: 13px;
  letter-spacing: 1px;
}

.process-item h3,
.feature-item h3 {
  margin-bottom: 9px;
  color: #39352f;
  font-size: 17px;
  font-weight: 500;
}

.process-item p,
.feature-item p {
  color: #777064;
  font-size: 14px;
  line-height: 1.9;
}

.feature-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 0 36px;
  margin-top: 30px;
}

.feature-item {
  padding: 26px 0;
  border-top: 1px solid #e5dfd5;
}

.feature-index {
  display: block;
  margin-bottom: 18px;
}

.project-footer {
  margin-top: 90px;
  padding: 52px 0;
  border-top: 1px solid #ded8ce;
  text-align: center;
}

.project-footer > p {
  margin-bottom: 14px;
  color: #a87950;
  font-size: 11px;
  letter-spacing: 2px;
}

.project-footer h2 {
  margin-bottom: 22px;
  color: #302d28;
  font-size: 27px;
  font-weight: 500;
}

.more-link {
  display: inline-block;
  color: #777064;
  font-size: 14px;
  text-decoration: none;
  transition: color 0.2s;
}

.more-link:hover {
  color: #a87950;
}

@media (max-width: 600px) {
  .main-content {
    padding: 36px 20px 70px;
  }

  .back-link {
    margin-bottom: 38px;
  }

  .cover-image {
    margin-bottom: 56px;
  }

  .content-section {
    margin-bottom: 56px;
  }

  .content-section h2 {
    font-size: 24px;
  }

  .process-item {
    grid-template-columns: 42px 1fr;
    gap: 12px;
  }

  .feature-grid {
    grid-template-columns: 1fr;
    gap: 0;
  }

  .project-footer {
    margin-top: 60px;
  }
}
</style>
