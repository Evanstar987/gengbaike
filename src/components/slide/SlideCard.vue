<template>
  <div ref="cardRef" id="SlideCard" class="slide-card">
    <!-- Background shapes -->
    <div class="bg-shapes">
      <div class="shape shape-1"></div>
      <div class="shape shape-2"></div>
      <div class="shape shape-3"></div>
      <div class="shape shape-4"></div>
    </div>

    <!-- Header -->
    <div class="header">
      <div class="header-icon">🏀</div>
      <div class="header-text">
        <div class="header-title">牢大百科</div>
        <div class="header-sub">Kobe Bryant · 梗文化考古</div>
      </div>
    </div>

    <!-- AI Generator (Card 1 area) -->
    <div class="ai-box">
      <div class="ai-badge">
        <svg
          width="14"
          height="14"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
        >
          <path d="M12 2l2.4 7.2h7.6l-6 4.8 2.4 7.2-6-4.8-6 4.8 2.4-7.2-6-4.8h7.6z" />
        </svg>
        AI 短视频生成
      </div>
      <div class="ai-input-row">
        <input
          v-model="aiPrompt"
          class="ai-input"
          placeholder="输入任意主题，生成短视频..."
          @keyup.enter="generateAI"
        />
        <button class="ai-btn" :disabled="aiLoading" @click.stop="generateAI">
          <span v-if="!aiLoading">生成</span>
          <span v-else class="ai-spin">⏳</span>
        </button>
      </div>
      <div v-if="aiResult" class="ai-result">
        <div class="ai-result-header">
          <svg
            width="12"
            height="12"
            viewBox="0 0 24 24"
            fill="none"
            stroke="#ff2d55"
            stroke-width="2"
          >
            <path d="M12 2l2.4 7.2h7.6l-6 4.8 2.4 7.2-6-4.8-6 4.8 2.4-7.2-6-4.8h7.6z" />
          </svg>
          生成结果
        </div>
        <p class="ai-result-text">{{ aiResult }}</p>
        <div class="ai-video-wrapper">
          <video
            ref="aiVideoRef"
            class="ai-video"
            src="/videos/牢大2.mp4"
            loop
            playsinline
            webkit-playsinline
            controls
          ></video>
        </div>
      </div>
    </div>

    <!-- Swipeable Cards -->
    <div class="cards-swipe" ref="swipeRef" @scroll="onScroll">
      <div class="cards-track">
        <div v-for="(page, i) in pages" :key="i" class="card-page">
          <div class="info-card" :class="'card-style-' + (i % 5)">
            <div class="card-glyph" :class="'glyph-' + (i % 5)"></div>
            <div class="card-num">{{ i + 1 }}</div>
            <h3 class="card-title">{{ page.title }}</h3>
            <div class="card-sections">
              <div v-for="(sec, j) in page.sections" :key="j" class="card-sec">
                <div class="card-sec-badge">{{ sec.heading }}</div>
                <p class="card-sec-body">{{ sec.body }}</p>
              </div>
            </div>
            <div v-if="page.summary" class="card-summary">
              <svg class="sum-icon" viewBox="0 0 24 24" width="12" height="12">
                <path
                  fill="currentColor"
                  d="M16 1H4c-1.1 0-2 .9-2 2v14h2V3h12V1zm3 4H8c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h11c1.1 0 2-.9 2-2V7c0-1.1-.9-2-2-2zm0 16H8V7h11v14z"
                />
              </svg>
              {{ page.summary }}
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Dots -->
    <div class="dots">
      <span
        v-for="i in pages.length"
        :key="i"
        class="dot"
        :class="{ active: i - 1 === cur }"
        @click="go(i - 1)"
      ></span>
    </div>
  </div>
</template>

<script lang="ts">
import { defineComponent, ref, onMounted, onBeforeUnmount, nextTick } from 'vue'

interface Section {
  heading: string
  body: string
}

interface Page {
  title: string
  sections: Section[]
  summary: string
}

export default defineComponent({
  name: 'SlideCard',
  setup() {
    const cardRef = ref<HTMLElement | null>(null)
    const swipeRef = ref<HTMLElement | null>(null)
    const aiPrompt = ref('')
    const aiLoading = ref(false)
    const aiResult = ref('')
    const cur = ref(0)

    const blockEvent = (e: Event) => {
      e.stopImmediatePropagation()
    }

    const onScroll = () => {
      const el = swipeRef.value
      if (!el) return
      const w = el.clientWidth
      if (!w) return
      cur.value = Math.round(el.scrollLeft / w)
    }

    const go = (i: number) => {
      const el = swipeRef.value
      if (!el) return
      const w = el.clientWidth
      el.scrollTo({ left: i * w, behavior: 'smooth' })
    }

    const aiVideoRef = ref<HTMLVideoElement | null>(null)

    const generateAI = async () => {
      const p = aiPrompt.value.trim()
      if (!p || aiLoading.value) return
      aiLoading.value = true
      aiResult.value = ''

      // 搜索任意内容都生成视频，使用本地牢大2视频
      setTimeout(() => {
        aiResult.value = `🎬 已为"${p}"生成短视频`
        aiLoading.value = false
        nextTick(() => {
          if (aiVideoRef.value) {
            aiVideoRef.value.play()
          }
        })
      }, 600)
    }

    onMounted(() => {
      const el = cardRef.value
      if (!el) return
      el.addEventListener('pointerdown', blockEvent, true)
      el.addEventListener('pointermove', blockEvent, true)
      el.addEventListener('pointerup', blockEvent, true)
      el.addEventListener('pointercancel', blockEvent, true)
    })

    onBeforeUnmount(() => {
      const el = cardRef.value
      if (!el) return
      el.removeEventListener('pointerdown', blockEvent, true)
      el.removeEventListener('pointermove', blockEvent, true)
      el.removeEventListener('pointerup', blockEvent, true)
      el.removeEventListener('pointercancel', blockEvent, true)
    })

    const pages: Page[] = [
      {
        title: '梗的源头——从"老大"到"牢大"',
        sections: [
          { heading: '起源', body: '科比·布莱恩特的粉丝常称他为"老大"，意为球队领袖、精神支柱。' },
          {
            heading: '转折点',
            body: '2003年科比卷入"鹰郡性侵案"，虽最终和解免于牢狱，但"差点坐牢"成为黑粉攻击点。'
          },
          {
            heading: '谐音造梗',
            body: '黑粉将"老大"改为"牢大"，暗讽"监狱里的老大"，带贬义与调侃。'
          }
        ],
        summary: '"牢大"最初是科比黑称，讽刺他"差点进去"。'
      },
      {
        title: '坠机后，梗变了味',
        sections: [
          { heading: '事件', body: '2020年1月26日，科比因直升机坠毁去世。' },
          {
            heading: '地狱笑话兴起',
            body: '部分网友不顾悲剧继续玩梗，衍生出"打复活赛"、"耐摔王"、"棺材里仰卧起坐"等恶搞用语。'
          },
          {
            heading: '新含义',
            body: '"牢大"开始泛指已逝但被过度缅怀的人，解构"牢牢记住，死者为大"。'
          }
        ],
        summary: '科比去世后，"牢大"成了"已故名人地狱笑话专用代号"。'
      },
      {
        title: '出圈使用——"牢X"成万能前缀',
        sections: [
          {
            heading: '游戏圈',
            body: '角色强度低、玩起来坐牢 → "牢九门"；长期输、上不了分 → "牢玩家"。'
          },
          {
            heading: '动漫圈',
            body: '角色死亡或下线 → "牢师"（如五条悟被封印）；"牢大"可直接指代任何死掉角色。'
          },
          {
            heading: '现实网络',
            body: '网红退网、翻车、坐牢 → "牢XX"，任何"已死、被困、很惨"的人或角色都可套用。'
          }
        ],
        summary: '现在任何"已死、被困、很惨"的人或角色，都可以叫"牢X"。'
      },
      {
        title: '配套名场面——BGM & 经典台词',
        sections: [
          {
            heading: '必配BGM',
            body: '《See You Again》悼念标配；《Panama》反差搞笑；《Moscow》配合"牢大别肘"。'
          },
          { heading: '经典台词', body: '"牢大，别肘！""复活赛打了吗？几比几？""牢大又坠机了"' },
          { heading: 'P图模板', body: '科比的脸被P到各种角色上——"牢大版耶稣"、"牢大版奥特曼"等。' }
        ],
        summary: '玩"牢大"梗，BGM和固定句式才是灵魂。'
      },
      {
        title: '注意事项——玩梗有风险',
        sections: [
          {
            heading: '对科比家人及球迷',
            body: '这是冒犯性黑称，并非所有人能接受。正经纪念科比时绝对不能用。'
          },
          {
            heading: '地狱笑话界限',
            body: '小圈子内部调侃勉强可以；公开平台、逝者纪念日极易引发骂战。'
          },
          {
            heading: '不建议场景',
            body: '官方媒体、学校、工作群；对不熟悉梗的长辈；用于任何其他真实遇难者。'
          },
          { heading: '安全建议', body: '只在"懂梗且不介意冒犯"的网友间使用，并做好被骂的准备。' }
        ],
        summary: '玩梗要分场合，尊重是底线，"牢大"不是礼貌用语。'
      }
    ]

    return {
      cardRef,
      swipeRef,
      aiPrompt,
      aiLoading,
      aiResult,
      aiVideoRef,
      generateAI,
      pages,
      cur,
      onScroll,
      go
    }
  }
})
</script>

<style scoped>
.slide-card {
  width: 100%;
  height: 100%;
  background: #08080c;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  touch-action: pan-x pan-y;
  position: relative;
  user-select: none;
  -webkit-user-select: none;
  font-family: -apple-system, BlinkMacSystemFont, 'PingFang SC', sans-serif;
}

/* ========== Background Shapes ========== */
.bg-shapes {
  position: absolute;
  inset: 0;
  pointer-events: none;
  overflow: hidden;
}

.shape {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
  opacity: 0.07;
}

.shape-1 {
  width: 260px;
  height: 260px;
  background: #ff2d55;
  top: -80px;
  left: -60px;
}

.shape-2 {
  width: 200px;
  height: 200px;
  background: #ff9500;
  bottom: 10%;
  right: -50px;
}

.shape-3 {
  width: 180px;
  height: 180px;
  background: #5e5ce6;
  top: 45%;
  left: 30%;
}

.shape-4 {
  width: 140px;
  height: 140px;
  background: #30d158;
  top: 20%;
  right: 15%;
}

/* ========== Header ========== */
.header {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 70px 20px 0;
  flex-shrink: 0;
  z-index: 1;
}

.header-icon {
  font-size: 38px;
  filter: drop-shadow(0 0 12px rgba(255, 45, 85, 0.45));
}

.header-title {
  font-size: 26px;
  font-weight: 900;
  color: #fff;
  letter-spacing: 0.8px;
  text-shadow:
    0 0 24px rgba(255, 45, 85, 0.35),
    0 0 60px rgba(255, 45, 85, 0.12);
}

.header-sub {
  font-size: 12px;
  color: rgba(255, 255, 255, 0.5);
  margin-top: 4px;
  letter-spacing: 0.4px;
}

/* ========== AI Box ========== */
.ai-box {
  margin: 16px 16px 0;
  padding: 16px;
  background: linear-gradient(135deg, rgba(255, 45, 85, 0.12), rgba(94, 92, 230, 0.1));
  border: 1px solid rgba(255, 45, 85, 0.2);
  border-radius: 16px;
  flex-shrink: 0;
  z-index: 1;
  backdrop-filter: blur(12px);
  box-shadow:
    0 4px 24px rgba(255, 45, 85, 0.08),
    0 0 40px rgba(255, 45, 85, 0.03);
}

.ai-badge {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: 12px;
  font-weight: 700;
  color: #ff2d55;
  margin-bottom: 10px;
  background: rgba(255, 45, 85, 0.12);
  padding: 4px 10px;
  border-radius: 20px;
}

.ai-input-row {
  display: flex;
  gap: 8px;
}

.ai-input {
  flex: 1;
  height: 40px;
  background: rgba(255, 255, 255, 0.06);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 12px;
  padding: 0 14px;
  font-size: 13px;
  color: #fff;
  outline: none;
  transition:
    border 0.2s,
    box-shadow 0.2s;
}

.ai-input::placeholder {
  color: rgba(255, 255, 255, 0.25);
}

.ai-input:focus {
  border-color: rgba(255, 45, 85, 0.45);
  box-shadow: 0 0 16px rgba(255, 45, 85, 0.1);
}

.ai-btn {
  width: 64px;
  height: 40px;
  background: linear-gradient(135deg, #ff2d55, #ff5e7a);
  border: none;
  border-radius: 12px;
  color: #fff;
  font-size: 14px;
  font-weight: 700;
  cursor: pointer;
  transition:
    opacity 0.2s,
    transform 0.15s;
  flex-shrink: 0;
}

.ai-btn:hover {
  opacity: 0.9;
  box-shadow: 0 0 16px rgba(255, 45, 85, 0.3);
}
.ai-btn:active {
  opacity: 0.75;
  transform: scale(0.96);
}

.ai-spin {
  display: inline-block;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

.ai-result {
  margin-top: 10px;
  padding: 10px 12px;
  background: rgba(255, 255, 255, 0.03);
  border-radius: 10px;
  border-left: 3px solid #ff2d55;
}

.ai-result-header {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 11px;
  font-weight: 700;
  color: #ff2d55;
  margin-bottom: 4px;
}

.ai-result-text {
  font-size: 12px;
  line-height: 1.6;
  color: rgba(255, 255, 255, 0.65);
  margin: 0;
}

.ai-video-wrapper {
  margin-top: 10px;
  border-radius: 10px;
  overflow: hidden;
  background: #000;
  aspect-ratio: 9 / 16;
  max-height: 60vh;
}

.ai-video {
  width: 100%;
  height: 100%;
  object-fit: contain;
  display: block;
}

/* ========== Cards Swipe ========== */
.cards-swipe {
  flex: 1;
  min-height: 0;
  overflow-x: auto;
  overflow-y: hidden;
  scroll-snap-type: x mandatory;
  scroll-behavior: smooth;
  -webkit-overflow-scrolling: touch;
  z-index: 1;
  scrollbar-width: none;
  touch-action: pan-x;
}

.cards-swipe::-webkit-scrollbar {
  display: none;
}

.cards-track {
  display: flex;
  height: 100%;
  min-height: 0;
}

/* Each page snaps full-width, card sits narrower inside */
.card-page {
  scroll-snap-align: start;
  flex: 0 0 100%;
  width: 100%;
  display: flex;
  justify-content: center;
  min-height: 0;
}

.card-page .info-card {
  width: 90%;
  overflow-y: auto;
  scrollbar-width: none;
  box-sizing: border-box;
  max-height: 100%;
  -webkit-overflow-scrolling: touch;
  overscroll-behavior: contain;
  touch-action: pan-y;
}

.card-page .info-card::-webkit-scrollbar {
  display: none;
}

/* ========== Dots ========== */
.dots {
  display: flex;
  justify-content: center;
  gap: 10px;
  padding: 12px 0 16px;
  z-index: 1;
  flex-shrink: 0;
}

.dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  border: 2px solid rgba(255, 255, 255, 0.3);
  background: transparent;
  transition: all 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
  cursor: pointer;
}

.dot.active {
  background: #ff2d55;
  border-color: #ff2d55;
  transform: scale(1.4);
  box-shadow: 0 0 10px rgba(255, 45, 85, 0.45);
}

/* ========== Info Cards ========== */
.info-card {
  position: relative;
  border-radius: 18px;
  padding: 18px 16px 16px;
  border: 1px solid rgba(255, 255, 255, 0.08);
  overflow: hidden;
  transition: box-shadow 0.4s ease;
}

/* Card color variants */
.card-style-0 {
  background: linear-gradient(
    160deg,
    rgba(255, 45, 85, 0.14),
    rgba(255, 45, 85, 0.03) 60%,
    rgba(0, 0, 0, 0.2)
  );
  border-color: rgba(255, 45, 85, 0.2);
  box-shadow:
    0 2px 20px rgba(255, 45, 85, 0.08),
    inset 0 1px 0 rgba(255, 255, 255, 0.02);
}

.card-style-1 {
  background: linear-gradient(
    160deg,
    rgba(255, 149, 0, 0.14),
    rgba(255, 149, 0, 0.03) 60%,
    rgba(0, 0, 0, 0.2)
  );
  border-color: rgba(255, 149, 0, 0.2);
  box-shadow:
    0 2px 20px rgba(255, 149, 0, 0.08),
    inset 0 1px 0 rgba(255, 255, 255, 0.02);
}

.card-style-2 {
  background: linear-gradient(
    160deg,
    rgba(94, 92, 230, 0.14),
    rgba(94, 92, 230, 0.03) 60%,
    rgba(0, 0, 0, 0.2)
  );
  border-color: rgba(94, 92, 230, 0.2);
  box-shadow:
    0 2px 20px rgba(94, 92, 230, 0.08),
    inset 0 1px 0 rgba(255, 255, 255, 0.02);
}

.card-style-3 {
  background: linear-gradient(
    160deg,
    rgba(48, 209, 88, 0.14),
    rgba(48, 209, 88, 0.03) 60%,
    rgba(0, 0, 0, 0.2)
  );
  border-color: rgba(48, 209, 88, 0.2);
  box-shadow:
    0 2px 20px rgba(48, 209, 88, 0.08),
    inset 0 1px 0 rgba(255, 255, 255, 0.02);
}

.card-style-4 {
  background: linear-gradient(
    160deg,
    rgba(255, 200, 40, 0.14),
    rgba(255, 200, 40, 0.03) 60%,
    rgba(0, 0, 0, 0.2)
  );
  border-color: rgba(255, 200, 40, 0.2);
  box-shadow:
    0 2px 20px rgba(255, 200, 40, 0.08),
    inset 0 1px 0 rgba(255, 255, 255, 0.02);
}

/* Decorative glyph in corner of each card */
.card-glyph {
  position: absolute;
  top: -30px;
  right: -30px;
  width: 100px;
  height: 100px;
  border-radius: 50%;
  opacity: 0.08;
  pointer-events: none;
  filter: blur(1px);
}

.glyph-0 {
  background: #ff2d55;
}
.glyph-1 {
  background: #ff9500;
}
.glyph-2 {
  background: #5e5ce6;
}
.glyph-3 {
  background: #30d158;
}
.glyph-4 {
  background: #ffc828;
}

.card-num {
  position: absolute;
  top: 8px;
  right: 14px;
  font-size: 48px;
  font-weight: 900;
  color: rgba(255, 255, 255, 0.04);
  pointer-events: none;
  line-height: 1;
  letter-spacing: -1px;
  text-shadow: 0 0 30px rgba(255, 255, 255, 0.03);
}

.card-title {
  font-size: 18px;
  font-weight: 800;
  color: #fff;
  margin: 0 0 16px 0;
  letter-spacing: 0.4px;
  position: relative;
}

.card-sections {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.card-sec {
  position: relative;
  padding: 10px 12px;
  background: rgba(255, 255, 255, 0.03);
  border-radius: 10px;
  border: 1px solid rgba(255, 255, 255, 0.04);
}

.card-sec-badge {
  display: inline-block;
  font-size: 11px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.8px;
  margin-bottom: 5px;
  padding: 2px 8px;
  border-radius: 8px;
}

/* Per-card badge colors */
.card-style-0 .card-sec-badge {
  color: #ff5e7a;
  background: rgba(255, 45, 85, 0.12);
}
.card-style-1 .card-sec-badge {
  color: #ffb340;
  background: rgba(255, 149, 0, 0.12);
}
.card-style-2 .card-sec-badge {
  color: #8e8cff;
  background: rgba(94, 92, 230, 0.12);
}
.card-style-3 .card-sec-badge {
  color: #5edb78;
  background: rgba(48, 209, 88, 0.12);
}
.card-style-4 .card-sec-badge {
  color: #ffd84d;
  background: rgba(255, 200, 40, 0.12);
}

.card-sec-body {
  font-size: 14px;
  line-height: 1.7;
  color: rgba(255, 255, 255, 0.7);
  margin: 0;
}

.card-summary {
  display: flex;
  align-items: flex-start;
  gap: 8px;
  margin-top: 14px;
  padding: 10px 12px;
  font-size: 13px;
  line-height: 1.55;
  color: rgba(255, 255, 255, 0.5);
  background: rgba(255, 255, 255, 0.03);
  border-radius: 10px;
  border-left: 3px solid;
}

.card-style-0 .card-summary {
  border-left-color: rgba(255, 45, 85, 0.4);
}
.card-style-1 .card-summary {
  border-left-color: rgba(255, 149, 0, 0.4);
}
.card-style-2 .card-summary {
  border-left-color: rgba(94, 92, 230, 0.4);
}
.card-style-3 .card-summary {
  border-left-color: rgba(48, 209, 88, 0.4);
}
.card-style-4 .card-summary {
  border-left-color: rgba(255, 200, 40, 0.4);
}

.sum-icon {
  flex-shrink: 0;
  margin-top: 2px;
  opacity: 0.4;
}
</style>
