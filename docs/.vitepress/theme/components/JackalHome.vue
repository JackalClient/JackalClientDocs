<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref } from 'vue'
import { withBase } from 'vitepress'

const mottos = [
  { en: 'Beyond the Known.', zh: '超越已知。' },
  { en: 'Relentless by Design.', zh: '生而不息。' },
  { en: 'Forge the Unknown.', zh: '铸造未知。' },
  { en: 'Made to Transcend.', zh: '生为超越。' },
  { en: 'Crafted to Perfection.', zh: '精雕至臻。' },
  { en: 'Precision in Every Detail.', zh: '精于每一处。' },
  { en: 'Nothing is Absolute.', zh: '万物皆非定数。' },
  { en: 'Excellence is Engineered.', zh: '卓越，源于匠造。' },
  { en: 'Acta Non Verba.', zh: '行胜于言。' },
  { en: 'Per Aspera Ad Astra.', zh: '踏荆棘以至星辰。' },
  { en: 'Never Settled.', zh: '永不止步。' },
  { en: 'Seek Beyond Limits.', zh: '探索无界。' }
] as const

const shortcuts = [
  {
    label: '快速开始',
    href: '/quick-start',
    paths: ['M14 4c2.1-.8 4.2-1 6-1-.1 3.2-1.3 6.4-3.7 8.8L12 16l-4-4 4.2-4.3C12.8 6.3 13.3 5.1 14 4Z', 'm8 9-4 1-2 5 6-1M15 16l-1 4-5 2 1-6M5 17l-2 4 4-2', 'M15.5 7.5h.01']
  },
  {
    label: '模块地图',
    href: '/module-map',
    paths: ['M3 3h6v6H3zM15 3h6v6h-6zM3 15h6v6H3zM15 15h6v6h-6z', 'M9 6h6M6 9v6M18 9v6M9 18h6']
  },
  {
    label: '命令手册',
    href: '/commands/',
    paths: ['M4 4h16a1 1 0 0 1 1 1v14a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1V5a1 1 0 0 1 1-1Z', 'm7 9 3 3-3 3M13 15h4']
  },
  {
    label: '专业版',
    href: '/pro',
    paths: ['m3 8 4-5h10l4 5-9 13L3 8Z', 'M3 8h18M7 3l5 18 5-18']
  },
  {
    label: '扩展与 SDK',
    href: '/extension-sdk',
    paths: ['m8 5-6 7 6 7M16 5l6 7-6 7M14 3l-4 18']
  },
  {
    label: '常见问题',
    href: '/faq',
    paths: ['M22 12a10 10 0 1 1-20 0 10 10 0 0 1 20 0Z', 'M9.1 8.8a3 3 0 0 1 5.8 1c0 2-2.9 2.5-2.9 4.2M12 17h.01']
  },
  {
    label: '问题反馈',
    href: '/bug-report',
    paths: ['M8 9h8v7a4 4 0 0 1-8 0V9ZM9 9V7a3 3 0 0 1 6 0v2', 'm9 4-2-2M15 4l2-2M8 11l-4-2M16 11l4-2M8 15H3M16 15h5M8.5 18.5 5 22M15.5 18.5 19 22M12 10v9']
  },
  {
    label: '下载',
    href: 'https://www.wormwake.com/jackalclient/download',
    paths: ['M12 3v12m-5-5 5 5 5-5', 'M4 16v4a1 1 0 0 0 1 1h14a1 1 0 0 0 1-1-1v-4']
  }
] as const

const month = ref(new Date().getMonth())
const language = ref<'en' | 'zh'>('en')
const motto = computed(() => mottos[month.value][language.value])
const words = computed(() => {
  let index = 0
  return motto.value.split(' ').map((word) => {
    const letters = Array.from(word, (letter) => ({ letter, index: index++ }))
    index += 1
    return letters
  })
})
let languageTimer: ReturnType<typeof setTimeout> | undefined
let monthTimer: ReturnType<typeof setInterval> | undefined

onMounted(() => {
  month.value = new Date().getMonth()
  languageTimer = setTimeout(() => { language.value = 'zh' }, 5000)
  monthTimer = setInterval(() => { month.value = new Date().getMonth() }, 60_000)
})

onUnmounted(() => {
  clearTimeout(languageTimer)
  clearInterval(monthTimer)
})
</script>

<template>
  <section class="jc-home" aria-label="JackalClient">
    <div class="jc-home__backdrop" aria-hidden="true">
      <img :src="withBase('/gui-dropdown-2.jpg')" alt="" fetchpriority="high" decoding="async" />
    </div>

    <div class="jc-home__center" aria-live="polite" aria-atomic="true">
      <Transition name="jc-home-copy" mode="out-in">
        <div :key="`${month}-${language}`" class="jc-home__statement" :lang="language === 'en' ? 'en' : 'zh-CN'">
          <h1 class="jc-home__title" :aria-label="motto">
            <span aria-hidden="true">
              <template v-for="(word, wordIndex) in words" :key="wordIndex">
                <span class="jc-home__word"><span
                  v-for="character in word"
                  :key="character.index"
                  class="jc-home__letter"
                  :style="{ '--jc-letter-index': character.index }"
                >{{ character.letter }}</span></span>{{ wordIndex < words.length - 1 ? ' ' : '' }}
              </template>
            </span>
          </h1>
          <p class="jc-home__tagline">
            {{ language === 'en' ? 'The best client to dominate your Windows.' : '驾驭 Windows 的最佳客户端。' }}
          </p>
        </div>
      </Transition>
    </div>

    <nav class="jc-home__shortcuts" aria-label="文档与下载">
      <a
        v-for="shortcut in shortcuts"
        :key="shortcut.href"
        class="jc-home__shortcut"
        :href="withBase(shortcut.href)"
        :aria-label="shortcut.label"
        :target="shortcut.href.startsWith('https:') ? '_blank' : undefined"
        :rel="shortcut.href.startsWith('https:') ? 'noopener noreferrer' : undefined"
      >
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.55" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false">
          <path v-for="(path, index) in shortcut.paths" :key="index" :d="path" />
        </svg>
        <span class="jc-home__shortcut-label" aria-hidden="true"><span>{{ shortcut.label }}</span></span>
      </a>
    </nav>
  </section>
</template>

<style>
@font-face {
  font-family: 'Jackal Product Sans';
  src: local('Product Sans Bold'), url('/product-sans-bold.ttf') format('truetype');
  font-style: normal;
  font-weight: 700;
  font-display: swap;
}

.jc-home-page {
  --jc-home-orange: #f19a50;
  --jc-home-ease: cubic-bezier(0.215, 0.61, 0.355, 1);
  --jc-home-chrome-delay: 1800ms;
  --vp-c-bg: #000;
  --vp-c-bg-alt: #0c0c0c;
  --vp-c-bg-soft: #141414;
  --vp-c-text-1: #f5f5f5;
  --vp-c-text-2: #b8b8b8;
  --vp-c-text-3: #929292;
  --vp-c-divider: rgb(255 255 255 / 12%);
  --vp-nav-bg-color: transparent;
  color: #f5f5f5;
  background: #000;
}

.jc-home-page .VPContent.is-home {
  padding-top: 0;
}

.jc-home-page .VPHome {
  margin-bottom: 0;
}

.jc-home-page .VPNav {
  position: fixed;
  inset: 0 0 auto;
  animation: jc-home-chrome-in 650ms ease var(--jc-home-chrome-delay) both;
}

.jc-home-page .VPNavBar,
.jc-home-page .VPNavBar .content-body {
  background: transparent;
}

.jc-home-page .VPNavBar .divider,
.jc-home-page .jc-arraylist {
  display: none;
}

@keyframes jc-home-chrome-in {
  from { opacity: 0; visibility: hidden; }
  to { opacity: 1; visibility: visible; }
}

@media (prefers-reduced-motion: reduce) {
  .jc-home-page .VPNav {
    animation: none;
  }
}
</style>

<style scoped>
.jc-home {
  position: relative;
  display: grid;
  grid-template-rows: minmax(0, 1fr) auto;
  isolation: isolate;
  min-height: 100svh;
  padding: 88px 32px max(48px, 7svh);
  overflow: clip;
  background: #000;
}

.jc-home__backdrop,
.jc-home__backdrop::after,
.jc-home__backdrop img {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}

.jc-home__backdrop {
  z-index: -1;
}

.jc-home__backdrop img {
  object-fit: cover;
  object-position: center;
  opacity: 0.4;
}

.jc-home__backdrop::after {
  content: '';
  background:
    radial-gradient(ellipse 65% 70% at 50% 45%, transparent 8%, rgb(0 0 0 / 46%) 45%, rgb(0 0 0 / 90%) 78%, #000 100%),
    linear-gradient(180deg, rgb(0 0 0 / 25%), transparent 30%, rgb(0 0 0 / 20%) 65%, #000);
}

.jc-home__center {
  display: grid;
  place-items: center;
  min-width: 0;
  padding: 48px 0 80px;
  text-align: center;
}

.jc-home__statement {
  width: 100%;
  max-width: 1400px;
}

.jc-home__title {
  margin: 0;
  color: #f5f5f5;
  font-family: 'Jackal Product Sans', 'Microsoft YaHei', sans-serif;
  font-size: clamp(48px, 7.4vw, 116px);
  font-weight: 700;
  letter-spacing: -0.035em;
  line-height: 1.16;
  text-wrap: balance;
}

.jc-home__word {
  display: inline-block;
  white-space: nowrap;
}

.jc-home__letter {
  display: inline-block;
  animation: jc-home-letter-in 900ms var(--jc-home-ease) calc(var(--jc-letter-index) * 28ms) both;
}

.jc-home__statement:lang(zh-CN) .jc-home__title {
  font-size: clamp(36px, 6.2vw, 100px);
  font-weight: 700;
  letter-spacing: 0.06em;
  line-height: 1.4;
}

.jc-home__statement:lang(zh-CN) .jc-home__word {
  display: inline;
  white-space: normal;
}

.jc-home__tagline {
  margin: 28px 0 0;
  color: var(--jc-home-orange);
  font-family: Georgia, 'Times New Roman', 'Songti SC', SimSun, serif;
  font-size: clamp(13px, 1.15vw, 16px);
  font-style: italic;
  font-weight: 400;
  letter-spacing: 0.035em;
  line-height: 1.8;
  animation: jc-home-chrome-in 650ms ease var(--jc-home-chrome-delay) both;
}

.jc-home__statement:lang(zh-CN) .jc-home__tagline {
  letter-spacing: 0.22em;
  animation-delay: 1150ms;
}

.jc-home__shortcuts {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 16px;
  min-height: 48px;
  animation: jc-home-chrome-in 650ms ease var(--jc-home-chrome-delay) both;
}

.jc-home__shortcut {
  display: flex;
  flex: 0 0 auto;
  align-items: center;
  justify-content: center;
  min-width: 48px;
  min-height: 48px;
  padding: 12px;
  border-radius: 4px;
  color: #f5f5f5;
  text-decoration: none;
  -webkit-tap-highlight-color: transparent;
  transition: color 180ms ease;
}

.jc-home__shortcut svg {
  flex: 0 0 auto;
  width: 24px;
  height: 24px;
}

.jc-home__shortcut-label {
  display: grid;
  grid-template-columns: 0fr;
  opacity: 0;
  transition: grid-template-columns 360ms var(--jc-home-ease), opacity 200ms ease;
}

.jc-home__shortcut-label > span {
  min-width: 0;
  overflow: hidden;
  font-size: 14px;
  line-height: 24px;
  white-space: nowrap;
}

.jc-home__shortcut-label > span::before {
  content: '';
  display: inline-block;
  width: 12px;
}

.jc-home__shortcut:focus-visible {
  outline: 1px solid var(--jc-home-orange);
  outline-offset: 4px;
  color: var(--jc-home-orange);
}

.jc-home__shortcut:focus-visible .jc-home__shortcut-label {
  grid-template-columns: 1fr;
  opacity: 1;
}

.jc-home__shortcut:active {
  color: var(--jc-home-orange);
}

.jc-home-copy-leave-active {
  transition: opacity 420ms ease, filter 420ms ease, transform 420ms var(--jc-home-ease);
}

.jc-home-copy-leave-to {
  opacity: 0;
  filter: blur(12px);
  transform: translateY(-8px);
}

@keyframes jc-home-letter-in {
  from {
    opacity: 0;
    filter: blur(12px);
    transform: translateY(0.65em);
  }
  to {
    opacity: 1;
    filter: blur(0);
    transform: translateY(0);
  }
}

@media (hover: hover) and (pointer: fine) {
  .jc-home__shortcut:hover {
    color: var(--jc-home-orange);
  }

  .jc-home__shortcut:hover .jc-home__shortcut-label {
    grid-template-columns: 1fr;
    opacity: 1;
  }
}

@media (max-width: 767px), (hover: none) {
  .jc-home {
    padding: 72px 16px max(28px, env(safe-area-inset-bottom));
  }

  .jc-home__center {
    padding: 36px 0 56px;
  }

  .jc-home__title {
    font-size: clamp(36px, 8.5vw, 64px);
    letter-spacing: -0.045em;
  }

  .jc-home__tagline {
    margin-top: 24px;
    letter-spacing: 0.045em;
  }

  .jc-home__shortcuts {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 16px 4px;
    width: min(100%, 420px);
    justify-self: center;
  }

  .jc-home__shortcut {
    flex-direction: column;
    gap: 8px;
    min-width: 0;
    padding: 8px 0;
  }

  .jc-home__shortcut-label {
    grid-template-columns: 1fr;
    opacity: 1;
  }

  .jc-home__shortcut-label > span {
    font-size: 11px;
    line-height: 1.4;
  }

  .jc-home__shortcut-label > span::before {
    display: none;
  }
}

@media (max-height: 500px) and (min-width: 768px) {
  .jc-home {
    padding-top: 72px;
    padding-bottom: 24px;
  }

  .jc-home__center {
    padding: 24px 0 40px;
  }

  .jc-home__title {
    font-size: clamp(40px, 6vw, 76px);
  }
}

@media (prefers-reduced-motion: reduce) {
  .jc-home__letter,
  .jc-home__tagline,
  .jc-home__shortcuts {
    animation: none;
  }

  .jc-home__shortcut,
  .jc-home__shortcut-label,
  .jc-home-copy-leave-active {
    transition: none;
  }
}
</style>
