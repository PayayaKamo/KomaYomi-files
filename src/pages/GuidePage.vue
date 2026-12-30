<script setup lang="ts">
/** 使用指南 —— /guide：说明 .mnproj 与 KomaYomi 各端的关系及常见疑问 */
import { KOMAYOMI_LINKS } from '../data/titles'
import DemoProjectLinks from '../components/ui/DemoProjectLinks.vue'

const platforms = [
  {
    name: '在线版',
    url: KOMAYOMI_LINKS.reader,
    text: '在浏览器里打开工程、手动切格、写笔记。可下载工程副本，也能导出 HTML、PNG 和生词表 CSV。',
  },
  {
    name: '桌面版',
    url: KOMAYOMI_LINKS.desktop,
    text: '可从图片文件夹创建工程、自动切格、调整格框。保存时可写回已链接的工程，也可另存副本。',
  },
  {
    name: 'Android / iOS',
    url: KOMAYOMI_LINKS.mobile,
    text: '导入后可离线逐格阅读、并排或叠加对照，在本机副本里编辑笔记和图钉。Android 可安装 APK，iPhone 和 iPad 需用 Mac 构建并签名。',
  },
  {
    name: '鸿蒙 NEXT',
    url: `${KOMAYOMI_LINKS.mobile}/tree/main/harmony`,
    text: '仅支持含图片的打包工程。可离线对照阅读、查看已有笔记和图钉，暂不支持编辑或导出工程。预览版 HAP 需开发签名才能在真机运行。',
  },
]

const faqs = [
  {
    q: '为什么下载按钮显示「准备中」？',
    a: '这部作品的单独工程包尚未上架。可在本页下载「三话试读」的示例工程。详情页的卷话目录供查阅，实际可读的章节以「包内收录」为准。',
  },
  {
    q: '在线版换工程前，怎么保留笔记？',
    a: '在线版在当前浏览器中只保留一个工作区。先保存本页，再选「文件 → 另存为工程…」，勾选「包含图片（打包模式）」并下载 .mnproj。清除网站数据前也请先下载副本。',
  },
  {
    q: '手机上的笔记能带回电脑吗？',
    a: 'Android 和 iOS 主分支源码版可在工程目录点「导出工程副本」，选打包工程，把含图片和已保存笔记的 .mnproj 传回电脑。Mobile v0.3.0 不支持导出，卸载应用或移除工程前请另行备份重要笔记。',
  },
  {
    q: '如何继续上次阅读？',
    a: '在同一设备上打开原来的工程，点「继续阅读」。在线版请使用同一浏览器的原工作区。阅读位置、书签和复习进度保存在本机，不随工程副本转移。',
  },
  {
    q: '封面和页面素材来自哪里？',
    a: '封面取自示例工程内的页面图。作品内容版权归原作者与出版社所有。',
  },
]
</script>

<template>
  <div class="guide-page">
    <header class="page-header">
      <h1 class="page-title">使用指南</h1>
      <p class="page-lead">第一次试读，可以直接打开在线版。想在手机或平板上离线读，先下载示例工程。</p>
    </header>

    <DemoProjectLinks />

    <section class="section">
      <h2 class="section-title">什么是 .mnproj</h2>
      <p class="body-text">
        .mnproj 是 KomaYomi 的工程文件，记录页序、分格和笔记。打包工程自带图片，适合跨设备阅读。
        引用工程还需要原图文件夹，打开时按提示选择该目录。
      </p>
    </section>

    <section class="section">
      <h2 class="section-title">选择你的平台</h2>
      <div class="platform-grid">
        <a
          v-for="p in platforms"
          :key="p.name"
          class="platform-card"
          :href="p.url"
          target="_blank"
          rel="noopener noreferrer"
        >
          <h3 class="platform-name">{{ p.name }} <span aria-hidden="true">↗</span></h3>
          <p class="platform-text">{{ p.text }}</p>
        </a>
      </div>
      <p class="body-text version-note">
        Mobile v0.3.0 可以继续上次阅读。切换选页布局、添加书签和复习需要从主分支构建。
        Android 和 iOS 源码版还可导出工程副本。
        <a
          :href="`${KOMAYOMI_LINKS.docs}zh/guide/mobile.html#install`"
          target="_blank"
          rel="noopener noreferrer"
        >查看移动端安装说明 ↗</a>
      </p>
    </section>

    <section class="section">
      <h2 class="section-title">下载后怎么读</h2>
      <ol class="steps">
        <li class="step">保留下载的 .mnproj 文件原样，无需解压。要在手机或平板上读，请先把文件传到设备上。</li>
        <li class="step">桌面版从「文件」菜单打开工程，移动版在书库点「打开工程…」。在线版选「打开工程」，选中文件后点「在此浏览器中打开」。</li>
        <li class="step">选择卷、话和页面。先看一种语言的原版，再切到对照阅读核对译文。移动端可读已有分格，需要调整格框时请用桌面版或在线版。</li>
      </ol>
      <RouterLink to="/store" class="back-link">回到作品商店</RouterLink>
    </section>

    <section class="section">
      <h2 class="section-title">常见问题</h2>
      <dl class="faq-list">
        <div v-for="f in faqs" :key="f.q" class="faq">
          <dt class="faq-q">{{ f.q }}</dt>
          <dd class="faq-a">{{ f.a }}</dd>
        </div>
      </dl>
    </section>
  </div>
</template>

<style scoped>
.guide-page {
  padding: 18px var(--body-gutter) 60px;
  max-width: 900px;
}

.page-title {
  font: var(--text-page-title);
  color: var(--text-primary);
}

.page-lead {
  font: var(--text-body);
  color: var(--text-secondary);
  margin-top: 8px;
}

.section {
  padding-top: 30px;
}

.section-title {
  font: 700 22px/1.2 var(--font-family);
  color: var(--text-primary);
  margin-bottom: 12px;
}

.body-text {
  font: var(--text-body);
  color: var(--text-secondary);
  line-height: 1.7;
  max-width: 720px;
}

.version-note {
  margin-top: 12px;
  font-size: 14px;
}

.version-note a {
  color: var(--key-color);
}

.platform-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 280px), 1fr));
  gap: 12px;
}

.platform-card {
  display: block;
  padding: 18px;
  border-radius: var(--radius-large);
  background: var(--bg-card);
  transition: background 0.15s ease;
}

.platform-card:hover {
  background: var(--bg-elevated);
}

.platform-name {
  font: var(--text-headline);
  color: var(--text-primary);
  margin-bottom: 6px;
}

.platform-name span {
  color: var(--key-color);
}

.platform-text {
  font: var(--text-footnote);
  color: var(--text-secondary);
  line-height: 1.5;
}

.steps {
  display: flex;
  flex-direction: column;
  gap: 10px;
  list-style: none;
  counter-reset: step;
}

.step {
  position: relative;
  padding: 12px 16px 12px 44px;
  border-radius: 12px;
  background: var(--bg-card);
  font: var(--text-body);
  color: var(--text-primary);
  line-height: 1.5;
  counter-increment: step;
}

.step::before {
  content: counter(step);
  position: absolute;
  left: 14px;
  top: 12px;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: rgba(10, 132, 255, 0.15);
  color: var(--key-color);
  font: 700 12px/20px var(--font-family);
  text-align: center;
}

.back-link {
  display: inline-block;
  margin-top: 16px;
  font: var(--text-headline);
  color: var(--key-color);
}

.faq-list {
  border-radius: var(--radius-large);
  background: var(--bg-card);
  padding: 4px 18px;
}

.faq {
  padding: 14px 0;
}

.faq + .faq {
  border-top: 0.5px solid var(--bg-elevated);
}

.faq-q {
  font: 600 15px/1.4 var(--font-family);
  color: var(--text-primary);
}

.faq-a {
  margin: 4px 0 0;
  font: var(--text-footnote);
  color: var(--text-secondary);
  line-height: 1.55;
}
</style>
