<script setup lang="ts">
import { KOMAYOMI_LINKS } from '../../data/titles'
</script>

<template>
  <aside class="demo" aria-label="三话试读">
    <div class="intro">
      <h2>三话试读 <span>30 页 · 日中英对照</span></h2>
      <p>三部作品各选一话，合在一个工程里。也可以进入在线版，选择「打开演示工程」。</p>
    </div>
    <div class="actions">
      <a class="download" :href="KOMAYOMI_LINKS.demo" download="demo-project.mnproj">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <path d="M12 3v12m-5-5 5 5 5-5M4 16v3a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2v-3" />
        </svg>
        下载示例工程<span>65.4 MiB</span>
      </a>
      <a :href="KOMAYOMI_LINKS.reader" target="_blank" rel="noopener noreferrer">
        打开在线版 <span aria-hidden="true">↗</span>
      </a>
    </div>
  </aside>
</template>

<style scoped>
.demo {
  display: flex;
  align-items: center;
  gap: 12px 24px;
  flex-wrap: wrap;
  margin-top: 16px;
  background: var(--bg-card);
  border-radius: var(--radius-large);
  padding: 16px 18px;
}
.intro {
  flex: 1 1 320px;
  min-width: 0;
}
h2 {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  gap: 4px 10px;
  font: 700 17px/1.35 var(--font-family);
}
h2 span, p {
  color: #b5b5bc;
  font: var(--text-footnote);
  line-height: 1.55;
}
p { margin-top: 4px; }
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  min-width: 0;
}
a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex: 1 0 auto;
  max-width: 100%;
  gap: 6px;
  padding: 10px 14px;
  min-height: 44px;
  border-radius: var(--radius-button);
  background: var(--bg-elevated);
  color: #72baff;
  font: 600 14px/1.3 var(--font-family);
}
.download {
  background: #0665cf;
  color: #fff;
}
.download span { font: 500 12px/1.2 var(--font-family); }
svg { width: 17px; height: 17px; }
a:hover { filter: brightness(1.12); }
a:focus-visible { outline: 2px solid #fff; outline-offset: 3px; }
</style>
