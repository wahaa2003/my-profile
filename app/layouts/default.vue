
<template>
  <div class="site-shell">
    <div class="background-decoration decoration-one"></div>
    <div class="background-decoration decoration-two"></div>

    <div class="site-container">
      <header class="header">
        <NuxtLink to="/" class="site-brand">
          <span class="brand-mark">C.</span>
          <span class="brand-name">Chen's Portfolio</span>
        </NuxtLink>

        <nav class="navigation">
          <NuxtLink to="/" exact-active-class="active">
            首頁
          </NuxtLink>
          <NuxtLink to="/about" active-class="active">
            關於我
          </NuxtLink>
          <NuxtLink to="/projects" active-class="active">
            作品介紹
          </NuxtLink>
        </nav>
      </header>

      <main class="page-content">
        <slot />
      </main>

      <footer class="footer">
        <p>© 2026 Chen's Portfolio</p>
        <p>Personal Website</p>
      </footer>
    </div>
  </div>
</template>

<style scoped>
.site-shell {
  position: relative;
  min-height: 100vh;
  overflow: hidden;
  background: #f4f2ed;
  color: #292b27;
}

.site-container {
  position: relative;
  z-index: 1;
  width: 100%;
  max-width: 900px;
  margin: 0 auto;
  padding: 0 32px;
}

.background-decoration {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
  pointer-events: none;
}

.decoration-one {
  width: 380px;
  height: 380px;
  top: -150px;
  right: -100px;
  background: rgba(190, 193, 158, 0.3);
}

.decoration-two {
  width: 320px;
  height: 320px;
  top: 480px;
  left: -180px;
  background: rgba(216, 198, 173, 0.25);
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 24px;
  padding: 30px 0;
  border-bottom: 1px solid #deddd5;
}

.site-brand {
  display: flex;
  align-items: center;
  gap: 10px;
  color: #292b27;
  text-decoration: none;
}

.brand-mark {
  display: flex;
  justify-content: center;
  align-items: center;
  width: 38px;
  height: 38px;
  border-radius: 10px;
  background: #343b30;
  color: #fff;
  font-size: 18px;
  font-weight: 700;
}

.brand-name {
  font-size: 1rem;
  font-weight: 700;
  letter-spacing: 0.3px;
}

.navigation {
  display: flex;
  align-items: center;
  gap: 28px;
}

.navigation a {
  color: #77796f;
  font-size: 0.92rem;
  text-decoration: none;
  transition: color 0.2s;
}

.navigation a:hover,
.navigation a.active {
  color: #343b30;
}

.navigation a.active {
  font-weight: 700;
}

.page-content {
  padding: 48px 0 60px;
}

.footer {
  display: flex;
  justify-content: space-between;
  gap: 16px;
  padding: 22px 0 30px;
  border-top: 1px solid #deddd5;
  color: #85867d;
  font-size: 0.8rem;
}

.footer p {
  margin: 0;
}

@media (max-width: 600px) {
  .site-container {
    padding: 0 20px;
  }

  .header {
    align-items: flex-start;
    flex-direction: column;
    gap: 20px;
    padding: 24px 0;
  }

  .navigation {
    width: 100%;
    justify-content: space-between;
    gap: 12px;
  }

  .navigation a {
    font-size: 0.85rem;
  }

  .page-content {
    padding: 32px 0 44px;
  }

  .footer {
    flex-direction: column;
    gap: 8px;
  }
}
</style>
