```vue
<template>
  <main class="project-detail">
    <NuxtLink to="/projects" class="back-link">
      ← 返回作品列表
    </NuxtLink>

    <!-- 專案標題 -->
    <header class="project-header">
      <p class="eyebrow">PROJECT 01 / CASE STUDY</p>
      <h1>VCC</h1>
      <p class="subtitle">Virtual Power Plant｜虛擬電廠數位孿生系統</p>

      <div class="project-meta">
        <div>
          <span>作品類型</span>
          <p>互動式能源管理與數位孿生系統</p>
        </div>
        <div>
          <span>製作時間</span>
          <p>2026 年</p>
        </div>
        <div>
          <span>負責內容</span>
          <p>系統開發、3D 場景建置、資料串接與介面設計</p>
        </div>
      </div>
    </header>

    <!-- 封面圖片 -->
    <div class="cover">
      <img
        src="/images/vcc-cover.jpg"
        alt="VCC 虛擬電廠數位孿生系統展示畫面"
      />
    </div>

    <!-- 01 作品介紹 -->
    <section class="content-section">
      <p class="section-number">01 / OVERVIEW</p>
      <h2>作品介紹</h2>
      <p class="section-text">
        VCC（Virtual Control Center）是一套以虛擬電廠為核心概念所開發的能源管理與數位孿生展示系統。

        本作品透過 Unity 建立 3D 虛擬場景，將儲能系統（ESS）、太陽能發電設備、電動車及無線充電模組等能源設備整合於同一個展示環境中。

        系統結合 Firebase 即時資料庫，將實際能源數據導入虛擬場景與監控介面，呈現設備運作狀態、能源變化及相關統計資訊。

        透過 3D 視覺化與即時數據監控，讓使用者能夠更直觀地理解不同能源設備之間的關係，以及能源系統的整體運作情形。
      </p>
    </section>

    <!-- 02 製作背景 -->
    <section class="content-section">
      <p class="section-number">02 / BACKGROUND</p>
      <h2>製作背景與動機</h2>
      <p class="section-text">
        隨著再生能源、儲能技術及電動車逐漸普及，能源系統中的設備種類與資料來源也日益增加。如何有效整合不同設備的資訊，並以直觀的方式呈現能源運作狀態，成為本作品的主要開發方向。

        傳統能源監控介面多以數值、表格及折線圖呈現資料，雖然能提供詳細資訊，但使用者較難直接理解各項設備在整體能源系統中的位置與關聯。

        因此，本作品嘗試結合 Unity 3D 視覺化技術與 Firebase 雲端資料庫，建立具有互動性的虛擬能源展示環境。

        希望透過數位孿生的呈現方式，將原本分散的能源資訊整合至同一個平台，提升能源資訊的可讀性，並作為未來能源管理與虛擬電廠相關應用的展示基礎。
      </p>
    </section>

    <!-- 03 主要功能 -->
    <section class="content-section">
      <p class="section-number">03 / FEATURES</p>
      <h2>主要功能</h2>
      <p class="section-text">
        本系統主要分為 3D 虛擬場景、能源設備監控及即時數據視覺化三個方向，將不同設備的資訊整合至同一個操作介面。
      </p>

      <div class="feature-placeholder">
        <h3>01. 3D 虛擬能源場景</h3>
        <p>
          使用 Unity 建立虛擬能源場域，整合儲能系統、太陽能板、電動車及無線充電模組等 3D 設備模型。

          透過場景配置與設備視覺化，呈現不同能源設備於虛擬環境中的位置及整體架構，讓使用者能夠以更直觀的方式認識能源系統。
        </p>
      </div>

      <div class="feature-placeholder">
        <h3>02. 儲能系統即時監控</h3>
        <p>
          透過 Firebase Realtime Database 串接能源管理系統（EMS）資料，讀取儲能系統的充放電功率、電池荷電狀態（SOC）、負載資訊及其他相關參數。

          使用即時折線圖呈現能源數據的變化，並整合異常狀態與相關監控資訊，協助使用者掌握儲能設備的運作情形。
        </p>
      </div>

      <div class="feature-placeholder">
        <h3>03. 太陽能發電數據視覺化</h3>
        <p>
          整合太陽能系統的發電資訊，包含日照強度、太陽能功率、電壓、電流及太陽能板溫度等數據。

          透過多組折線圖與溫度指示介面，呈現太陽能設備的運作變化，讓使用者能夠觀察發電量及設備狀態。
        </p>
      </div>

      <div class="feature-placeholder">
        <h3>04. 電動車與無線充電設備展示</h3>
        <p>
          在虛擬場景中整合電動車與無線充電模組，呈現電動車能源補充的應用情境。

          透過 3D 設備模型與互動式展示，擴充虛擬能源場域的設備類型，呈現未來電動車與能源管理系統整合的應用方向。
        </p>
      </div>
    </section>

    <!-- 04 製作過程 -->
    <section class="content-section">
      <p class="section-number">04 / PROCESS</p>
      <h2>製作過程與技術挑戰</h2>
      <p class="section-text">
        本作品從虛擬場景建置、資料庫串接到監控介面開發，逐步完成各項功能的整合。

        首先使用 Unity 建立 3D 能源場景，匯入並調整各項設備模型、材質及場景配置，使不同能源設備能夠呈現在同一個虛擬環境中。

        接著使用 C# 開發資料讀取與介面控制程式，透過 Firebase Realtime Database 取得能源資料，並將資料轉換成折線圖、數值資訊及設備狀態。

        在開發過程中，也針對即時資料更新、歷史資料讀取及圖表顯示進行調整，避免重複下載大量資料而造成系統效能負擔。

        最後將 Unity 專案建置為 WebGL，並部署至 IIS 網頁伺服器，使使用者能夠透過瀏覽器直接瀏覽虛擬能源場景與監控介面。

        此外，也針對不同裝置的瀏覽器相容性、WebGL 載入效率及記憶體使用進行測試與調整。
      </p>
    </section>

    <!-- 05 使用技術 -->
    <section class="content-section">
      <p class="section-number">05 / TECHNOLOGIES</p>
      <h2>使用技術</h2>
      <p class="section-text">
        本作品整合 3D 即時渲染、程式開發、雲端資料庫及網頁部署技術，完成虛擬場景與能源監控介面的整合。
      </p>

      <div class="technology-list">
        <span>Unity 6</span>
        <span>C#</span>
        <span>Firebase Realtime Database</span>
        <span>Unity WebGL</span>
        <span>TextMeshPro</span>
        <span>JSON</span>
        <span>HTML / CSS</span>
        <span>IIS</span>
      </div>
    </section>

    <!-- 06 成果展示 -->
    <section class="content-section">
      <p class="section-number">06 / RESULTS</p>
      <h2>作品成果</h2>
      <p class="section-text">
        最終完成一套整合 3D 虛擬能源場景與即時能源數據的展示系統。

        使用者能透過瀏覽器進入虛擬場域，查看不同能源設備的配置，並透過監控介面掌握儲能系統及太陽能設備的運作資訊。

        本作品將能源數據與 3D 場景結合，讓原本以數值及圖表為主的能源資訊，能夠以更具互動性及視覺化的方式呈現，也為後續擴充其他能源設備與管理功能奠定基礎。
      </p>
    </section>

    <!-- 結尾 -->
    <section class="project-ending">
      <p>THANK YOU FOR VIEWING</p>
      <NuxtLink to="/projects">
        回到所有作品 →
      </NuxtLink>
    </section>
  </main>
</template>

<style scoped>
.project-detail {
  max-width: 900px;
  margin: 0 auto;
  padding: 48px 24px 100px;
  color: #393a32;
}

.back-link {
  display: inline-block;
  margin-bottom: 64px;
  color: #77796b;
  text-decoration: none;
  font-size: 0.9rem;
}

.back-link:hover {
  color: #393a32;
}

.project-header {
  margin-bottom: 40px;
}

.eyebrow,
.section-number {
  color: #898b78;
  font-size: 0.75rem;
  letter-spacing: 0.16em;
}

.project-header h1 {
  margin: 16px 0 4px;
  font-family: Georgia, serif;
  font-size: clamp(3.5rem, 9vw, 6rem);
  font-weight: 400;
  letter-spacing: -0.05em;
}

.subtitle {
  color: #77796b;
  font-size: 1.1rem;
  line-height: 1.8;
}

.project-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 48px;
  margin-top: 42px;
  padding-top: 24px;
  border-top: 1px solid #deded4;
}

.project-meta span {
  color: #898b78;
  font-size: 0.8rem;
}

.project-meta p {
  margin-top: 8px;
  font-size: 0.95rem;
  line-height: 1.8;
}

.cover {
  overflow: hidden;
  margin-bottom: 90px;
  background: #e9e8df;
}

.cover img {
  display: block;
  width: 100%;
  height: auto;
  object-fit: cover;
}

.content-section {
  max-width: 720px;
  margin: 0 auto 76px;
}

.content-section h2 {
  margin: 14px 0 24px;
  font-size: 1.7rem;
  font-weight: 500;
}

.section-text {
  color: #73746b;
  font-size: 1rem;
  line-height: 2.1;
  white-space: pre-line;
}

.feature-placeholder {
  margin-top: 20px;
  padding: 24px;
  background: #eeeee7;
  color: #73746b;
  line-height: 1.8;
}

.feature-placeholder h3 {
  margin-bottom: 12px;
  color: #555747;
  font-size: 1.05rem;
  font-weight: 500;
}

.feature-placeholder p {
  font-size: 0.95rem;
  white-space: pre-line;
}

.technology-list {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 24px;
}

.technology-list span {
  padding: 9px 16px;
  border: 1px solid #d8d9ce;
  border-radius: 30px;
  color: #6e7161;
  font-size: 0.85rem;
}

.project-ending {
  margin-top: 100px;
  padding-top: 32px;
  border-top: 1px solid #deded4;
  text-align: center;
}

.project-ending p {
  margin-bottom: 18px;
  color: #898b78;
  font-size: 0.75rem;
  letter-spacing: 0.16em;
}

.project-ending a {
  color: #555747;
  text-decoration: none;
}

.project-ending a:hover {
  color: #898b78;
}

@media (max-width: 600px) {
  .project-detail {
    padding: 32px 20px 72px;
  }

  .back-link {
    margin-bottom: 48px;
  }

  .project-meta {
    gap: 24px;
  }

  .cover {
    margin-bottom: 64px;
  }

  .content-section {
    margin-bottom: 60px;
  }
}
</style>
```