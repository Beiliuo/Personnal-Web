<template>
  <div class="app-shell" :style="cursorStyle">
    <div class="cursor-capture" aria-hidden="true"></div>
    <div class="cursor-core" aria-hidden="true"></div>

    <header class="topbar">
      <a class="brand" href="#home" aria-label="回到首页">
        <span class="brand-mark">BNU</span>
        <span>北京师范大学</span>
      </a>
      <nav class="nav">
        <a href="#home">首页</a>
        <a href="#about">概况</a>
        <a href="#heritage">校训</a>
        <a href="#academics">学术</a>
        <a href="#campus">校园</a>
      </nav>
    </header>

    <main class="page">
      <section class="hero" id="home" :style="{ '--hero-image': `url(${heroImage})` }">
        <div class="hero-media" aria-hidden="true"></div>
        <div class="hero-content">
          <p class="eyebrow">Established in 1902</p>

          <div ref="titleStackRef" class="title-stack">
            <div class="title-layer title-layer--en">
              <h1 class="hero-title">BEIJING NORMAL UNIVERSITY</h1>
            </div>
            <div class="title-layer title-layer--cn">
              <h1 class="hero-title">北京师范大学</h1>
            </div>
          </div>

          <p class="subcopy">
            以教师教育、教育科学和文理基础学科为主要特色，连接百年师范传统与面向未来的综合研究。
          </p>

          <div class="hero-facts" aria-label="学校关键事实">
            <div>
              <strong>1902</strong>
              <span>源起京师大学堂师范馆</span>
            </div>
            <div>
              <strong>2</strong>
              <span>北京校区与珠海校区</span>
            </div>
            <div>
              <strong>34K+</strong>
              <span>全日制学生</span>
            </div>
          </div>
        </div>
      </section>

      <section class="intro-band" aria-label="学校定位">
        <p>
          北师大是教育部直属重点大学，1923 年更名为北京师范大学，成为中国历史上第一所师范大学。
          今天的北师大以育人、治学、服务社会为主线，延续“学为人师、行为世范”的精神气质。
        </p>
      </section>

      <section
        v-for="panel in panels"
        :key="panel.id"
        class="panel flip-panel"
        :class="{ flipped: flippedPanels.has(panel.id) }"
        :id="panel.id"
        @mouseenter="flipOn(panel.id)"
      >
        <div class="flip-card-inner">
          <div class="flip-card-front">
            <p>{{ panel.kicker }}</p>
            <h2>{{ panel.title }}</h2>
          </div>
          <div class="flip-card-back">
            <h2>{{ panel.title }}</h2>
            <p>{{ panel.body }}</p>
          </div>
          <div class="wipe-line"></div>
        </div>
      </section>

      <footer
        class="panel footer flip-panel"
        :class="{ flipped: flippedPanels.has('contact') }"
        id="contact"
        @mouseenter="flipOn('contact')"
      >
        <div class="flip-card-inner">
          <div class="flip-card-front">
            <p>Official</p>
            <h2>了解更多</h2>
          </div>
          <div class="flip-card-back">
            <h2>联系与访问</h2>
            <p>
              地址：北京市海淀区新街口外大街 19 号。更多招生、院系、科研和校园资讯可访问北京师范大学官网。
            </p>
            <a href="https://www.bnu.edu.cn/" target="_blank" rel="noreferrer">访问 BNU 官网</a>
          </div>
          <div class="wipe-line"></div>
        </div>
      </footer>
    </main>
  </div>
</template>

<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import heroImage from './assets/bnu-campus-hero.png'

const panels = [
  {
    id: 'about',
    kicker: 'Profile',
    title: '学校概况',
    body: '北京师范大学是一所以教师教育、教育科学和文理基础学科为主要特色的综合性、研究型大学。百余年来，学校从师范教育出发，持续参与中国现代教育与学术体系建设。',
  },
  {
    id: 'heritage',
    kicker: 'Motto',
    title: '学为人师 行为世范',
    body: '校训强调知识、人格与行动的统一：既要以学问启发他人，也要以品行成为表率。这也是北师大介绍页中最重要的精神锚点。',
  },
  {
    id: 'academics',
    kicker: 'Academics',
    title: '学术特色',
    body: '学校现有多个学部、学院、研究院和书院，围绕教育学、心理学、中文、历史、数学、地理等方向形成鲜明优势，并持续推进跨学科研究。',
  },
  {
    id: 'campus',
    kicker: 'Campus',
    title: '京珠两地',
    body: '北师大由北京校区和珠海校区共同构成，校园生活连接课堂、图书馆、实验室、艺术文化与国际交流，面向来自不同地区的学生与学者。',
  },
]

const cursorX = ref(window.innerWidth / 2)
const cursorY = ref(window.innerHeight / 2)
const maskX = ref(window.innerWidth / 2)
const maskY = ref(window.innerHeight / 2)
const titleStackRef = ref(null)
const flippedPanels = ref(new Set())

const flipOn = (id) => {
  if (flippedPanels.value.has(id)) return
  const next = new Set(flippedPanels.value)
  next.add(id)
  flippedPanels.value = next
}

let cleanup = () => {}

const cursorStyle = computed(() => ({
  '--cursor-x': `${cursorX.value}px`,
  '--cursor-y': `${cursorY.value}px`,
  '--mask-x': `${maskX.value}px`,
  '--mask-y': `${maskY.value}px`,
}))

onMounted(() => {
  const update = (clientX, clientY) => {
    cursorX.value = clientX
    cursorY.value = clientY

    const rect = titleStackRef.value?.getBoundingClientRect()
    if (rect) {
      maskX.value = clientX - rect.left
      maskY.value = clientY - rect.top
    }
  }

  const onMove = (event) => {
    update(event.clientX, event.clientY)
  }

  document.addEventListener('mousemove', onMove, { passive: true })
  document.body.style.cursor = 'none'

  const touchSet = (event) => {
    const point = event.touches?.[0]
    if (!point) return
    update(point.clientX, point.clientY)
  }

  document.addEventListener('touchmove', touchSet, { passive: true })

  cleanup = () => {
    document.removeEventListener('mousemove', onMove)
    document.removeEventListener('touchmove', touchSet)
  }
})

onBeforeUnmount(() => cleanup())
</script>
