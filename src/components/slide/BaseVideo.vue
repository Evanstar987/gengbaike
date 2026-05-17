<template>
  <div class="video-wrapper" ref="videoWrapper" :class="positionName">
    <Loading v-if="state.loading" style="position: absolute" />
    <!--    <video :src="item.video + '?v=123'"-->
    <video
      :poster="poster"
      ref="videoEl"
      :muted="state.isMuted"
      preload="true"
      loop
      x5-video-player-type="h5-page"
      :x5-video-player-fullscreen="false"
      :webkit-playsinline="true"
      :x5-playsinline="true"
      :playsinline="true"
      :fullscreen="false"
      :autoplay="isPlay"
    >
      <source
        v-for="(urlItem, index) in playSources"
        :key="index"
        :src="urlItem"
        type="video/mp4"
      />
      <p>您的浏览器不支持 video 标签。</p>
    </video>
    <Icon icon="fluent:play-28-filled" class="pause-icon" v-if="!isPlaying" />
    <div class="float">
      <template v-if="isLive">
        <div class="living">点击进入直播间</div>
        <ItemDesc :is-live="true" v-model:item="state.localItem" :position="position" />
      </template>
      <template v-else>
        <div :style="{ opacity: state.isMove ? 0 : 1 }" class="normal">
          <template v-if="!state.commentVisible">
            <ItemToolbar v-model:item="state.localItem" />
            <ItemDesc v-model:item="state.localItem" />
          </template>
          <div
            v-if="state.ld.isRelevant && state.ld.cardVisible && !state.commentVisible"
            class="ld-smart-card"
            @click.stop
            @pointerdown.stop
            @pointermove.stop
            @pointerup.stop
            @touchstart.stop
            @touchmove.stop
            @touchend.stop
          >
            <div class="ld-smart-top">
              <div class="ld-smart-title">《孩子们，我考考你！》</div>
              <div class="ld-chip">懂你卡片</div>
            </div>
            <div class="ld-smart-desc">
              检测到一名疑似MAN的用户，即将掉落牢大梗测试入场券。点击进入段位评估，查看是否具备“先天曼巴圣体”资质。
            </div>
            <div class="ld-smart-btns">
              <button class="ld-btn primary" type="button" @click.stop="openLd('loading')">
                我要答题
              </button>
              <button class="ld-btn" type="button" @click.stop="openLd('preview')">就想看看</button>
            </div>
          </div>
          <div v-if="isMy" class="comment-status">
            <div class="comment">
              <div class="type-comment">
                <img src="../../assets/img/icon/head-image.jpeg" alt="" class="avatar" />
                <div class="right">
                  <p>
                    <span class="name">zzzzz</span>
                    <span class="time">2020-01-20</span>
                  </p>
                  <p class="text">北京</p>
                </div>
              </div>
              <transition-group name="comment-status" tag="div" class="loveds">
                <div class="type-loved" :key="i" v-for="i in state.test">
                  <img src="../../assets/img/icon/head-image.jpeg" alt="" class="avatar" />
                  <img src="../../assets/img/icon/love.svg" alt="" class="loved" />
                </div>
              </transition-group>
            </div>
          </div>
        </div>
        <div
          class="progress"
          :class="progressClass"
          ref="progressEl"
          @click="null"
          @touchstart="touchstart"
          @touchmove="touchmove"
          @touchend="touchend"
        >
          <div class="time" v-if="state.isMove">
            <span class="currentTime">{{ _duration(state.currentTime) }}</span>
            <span class="duration"> / {{ _duration(state.duration) }}</span>
          </div>
          <template v-if="state.duration > 15 || state.isMove || !isPlaying">
            <div class="bg"></div>
            <div class="progress-line" :style="durationStyle"></div>
            <div class="point"></div>
          </template>
        </div>
      </template>
    </div>

    <Teleport to="#app">
      <FromBottomDialog
        page-id="app"
        v-model="state.ld.drawerVisible"
        tag="ld-quiz"
        mode="dark"
        maskMode="dark"
        :show-heng-gang="false"
        height="calc(var(--vh, 1vh) * 78)"
        border-radius="18rem 18rem 0 0"
        @cancel="closeLd"
      >
        <template v-slot:header>
          <div class="ld-titlebar" @click.stop>
            <div class="ld-titlebar-left">
              <div class="ld-dot purple"></div>
              <div class="ld-dot gold"></div>
              <div class="ld-dot gray"></div>
            </div>
            <div class="ld-titlebar-text">牢不可破の段位认证中心</div>
            <button class="ld-close" type="button" @click.stop="closeLd">✕</button>
          </div>
        </template>

        <div class="ld-pane" @click.stop>
          <template v-if="state.ld.stage === 'loading'">
            <div class="ld-big">
              <div class="ld-big-title ld-3d">《你的“狱友力”是多少？牢大梗知识段位测试！》</div>
              <div class="ld-slogan">孩子们，我回来了！点击1，测测你是不是真正的Man！</div>
            </div>
            <div class="ld-snow">
              <div class="ld-snow-text">复活赛加载中...</div>
            </div>
            <div class="ld-sub">
              在中文互联网抽象文化中，牢大不仅是科比的黑称，更成了一种数字生命。无论你是新入狱的“牢小鬼”，还是满级肘击战神，进来测测就知道！
            </div>
            <button class="ld-cta" type="button" @click.stop="startQuiz">扣1复活，开始测试</button>
          </template>

          <template v-else-if="state.ld.stage === 'quiz'">
            <div class="ld-quiz-top">
              <div class="ld-mini">第 {{ state.ld.qIndex + 1 }}/5 题</div>
              <div class="ld-mini">当前分数：{{ state.ld.score }}</div>
            </div>
            <div class="ld-progress">
              <div class="ld-bar" :style="{ width: (state.ld.qIndex / 5) * 100 + '%' }"></div>
            </div>
            <div class="ld-q">{{ currentQ.q }}</div>
            <div class="ld-tip" v-if="currentQ.tip">{{ currentQ.tip }}</div>
            <div class="ld-opts">
              <button
                v-for="(opt, i) in currentQ.options"
                :key="i"
                type="button"
                class="ld-opt"
                :class="optClass(i)"
                @click.stop="choose(i)"
              >
                {{ opt }}
              </button>
            </div>
            <div class="ld-explain" v-if="state.ld.explainVisible">{{ currentQ.explain }}</div>
            <button
              class="ld-cta"
              type="button"
              :disabled="!state.ld.canNext"
              @click.stop="nextStep"
            >
              {{ state.ld.qIndex === 4 ? '生成成绩海报' : '下一题' }}
            </button>
          </template>

          <template v-else>
            <div class="ld-result-head">
              <div class="ld-result-skin">{{ state.ld.skinTitle }}</div>
              <div class="ld-no">执法官编号：{{ state.ld.no }}</div>
            </div>

            <div class="ld-wanted">
              <div class="ld-avatar">
                <canvas ref="ldCanvas" width="64" height="64"></canvas>
              </div>
              <div class="ld-stats">
                <div class="ld-rank">{{ state.ld.rankText }}</div>
                <div class="ld-score">得分：{{ state.ld.score }}/100</div>
                <div class="ld-desc">{{ state.ld.rankDesc }}</div>
                <div class="ld-mini">分享语：扣1查询我的牢大执法官编号！</div>
                <div class="ld-mini">时间彩蛋：{{ state.ld.timeSlogan }}</div>
              </div>
            </div>

            <div class="ld-picks">
              <button
                type="button"
                class="ld-pick"
                :class="{ on: state.ld.avatar === 'kobe' }"
                @click.stop="setAvatar('kobe')"
              >
                像素牢大
              </button>
              <button
                type="button"
                class="ld-pick"
                :class="{ on: state.ld.avatar === 'tea' }"
                @click.stop="setAvatar('tea')"
              >
                冰红茶瓶贴
              </button>
              <button
                type="button"
                class="ld-pick"
                :class="{ on: state.ld.avatar === 'rotor' }"
                @click.stop="setAvatar('rotor')"
              >
                螺旋桨贴纸
              </button>
            </div>

            <div class="ld-actions">
              <button class="ld-btn2 primary" type="button" @click.stop="savePoster">
                保存海报
              </button>
              <button class="ld-btn2" type="button" @click.stop="sharePoster">分享</button>
              <button class="ld-btn2" type="button" @click.stop="ugcJump">我在抖音爆笑二创</button>
              <button class="ld-btn2" type="button" @click.stop="restart">再测一次</button>
            </div>
          </template>
        </div>
      </FromBottomDialog>
    </Teleport>
  </div>
</template>

<script setup lang="ts">
import { _checkImgUrl, _copy, _duration, _storageGet, _storageSet, _stopPropagation } from '@/utils'
import Loading from '../Loading.vue'
import ItemToolbar from './ItemToolbar.vue'
import ItemDesc from './ItemDesc.vue'
import bus, { EVENT_KEY } from '../../utils/bus'
import { SlideItemPlayStatus } from '@/utils/const_var'
import { computed, nextTick, onMounted, onUnmounted, provide, reactive, watch } from 'vue'
import { Icon } from '@iconify/vue'
import { _css } from '@/utils/dom'
import FromBottomDialog from '@/components/dialog/FromBottomDialog.vue'

defineOptions({
  name: 'BaseVideo'
})

const props = defineProps({
  item: {
    type: Object,
    default: () => {
      return {}
    }
  },
  position: {
    type: Object,
    default: () => {
      return {}
    }
  },
  //用于第一条数据，自动播放，如果都用事件去触发播放，有延迟
  isPlay: {
    type: Boolean,
    default: () => {
      return true
    }
  },
  isMy: {
    type: Boolean,
    default: () => {
      return false
    }
  },
  isLive: {
    type: Boolean,
    default: () => {
      return false
    }
  }
})

provide(
  'isPlaying',
  computed(() => isPlaying)
)
provide(
  'isMuted',
  computed(() => state.isMuted)
)
provide(
  'position',
  computed(() => props.position)
)
provide(
  'item',
  computed(() => props.item)
)

const videoEl = $ref<HTMLVideoElement>()
const progressEl = $ref<HTMLDivElement>()
const ldCanvas = $ref<HTMLCanvasElement>()
let ldShowTimer: any = null
let state = reactive({
  loading: false,
  paused: false,
  isMuted: window.isMuted,
  status: props.isPlay ? SlideItemPlayStatus.Play : SlideItemPlayStatus.Pause,
  duration: 0,
  step: 0,
  currentTime: -1,
  playX: 0,
  start: { x: 0 },
  last: { x: 0, time: 0 },
  height: 0,
  width: 0,
  isMove: false,
  ignoreWaiting: false, //忽略waiting事件。因为改变进度会触发waiting事件，烦的一批
  test: [1, 2],
  localItem: props.item,
  progressBarRect: {
    height: 0,
    width: 0
  },
  videoScreenHeight: 0,
  commentVisible: false,
  ld: {
    isRelevant: false,
    cardVisible: false,
    drawerVisible: false,
    stage: 'loading',
    qIndex: 0,
    score: 0,
    canNext: false,
    explainVisible: false,
    chosenIndex: -1,
    avatar: 'kobe',
    no: '',
    skinTitle: '',
    rankText: '',
    rankDesc: '',
    timeSlogan: '',
    profileTip: ''
  }
})
const poster = $computed(() => {
  return _checkImgUrl(props.item.video.poster ?? props.item.video.cover.url_list[0])
})
const playSources = computed(() => {
  const localUrl =
    (state.localItem as any)?.video?.local_url ??
    (state.localItem as any)?.video?.localUrl ??
    (state.localItem as any)?.local_video
  if (typeof localUrl === 'string' && localUrl.trim().length) {
    return [localUrl.trim()]
  }

  const urlList = (state.localItem as any)?.video?.play_addr?.url_list
  if (Array.isArray(urlList) && urlList.length) {
    return urlList
  }

  const fallback = (props.item as any)?.video?.play_addr?.url_list
  return Array.isArray(fallback) ? fallback : []
})
const durationStyle = $computed(() => {
  return { width: state.playX + 'px' }
})
const isPlaying = $computed(() => {
  return state.status === SlideItemPlayStatus.Play
})
const positionName = $computed(() => {
  return 'item-' + Object.values(props.position).join('-')
})
const progressClass = $computed(() => {
  if (state.isMove) {
    return 'move'
  } else {
    return isPlaying ? '' : 'stop'
  }
})

const ldQuestions = [
  {
    id: 'q1',
    q: '下列哪一位运动员是“牢大”梗的最初起源人物？',
    options: ['A. 詹姆斯', 'B. 奥尼尔', 'C. 科比·布莱恩特', 'D. 库里'],
    correct: 2,
    explain:
      '牢大源于科比的黑称。科比被称为“老大”，但因鹰郡事件差点坐牢，被黑粉演变为“牢大”（在牢里也是老大）。',
    fx: 'elbow'
  },
  {
    id: 'q2',
    q: '“牢大”梗的大范围出圈，最初源于哪一个极具抽象艺术感的二创形象？',
    options: [
      'A. 冰红茶配色球衣',
      'B. 《洛洛历险记》中的直升机角色“龙卷风”',
      'C. 贵州科比大姐夫的篮球模仿秀',
      'D. 《See You Again》BGM 变调'
    ],
    correct: 1,
    explain:
      '21年下半年，有人将科比死因与《洛洛历险记》直升机角色龙卷风结合，诞生了火出圈的“闪电旋风劈”梗图，这才是万恶之源。',
    fx: ''
  },
  {
    id: 'q3',
    q: '牢大抽象宇宙中，哪件东西与他进行了强绑定，甚至出现了联名恶搞包装？',
    options: ['A. 雪碧', 'B. 神户牛肉', 'C. 康师傅冰红茶', 'D. 佳得乐'],
    correct: 2,
    explain:
      '网友把湖人球衣P成了冰红茶包装，因毫无违和感而爆火；并由 Kobe 引申出“神户=牛排=烤肉”等抽象等式。',
    fx: ''
  },
  {
    id: 'q4',
    q: '粉丝们想要呼吁牢大回归、甚至击退职场PUA或催婚亲戚，应该高呼哪一句密语？',
    options: ['A. 沙克也干了！', 'B. 曼巴 out！', 'C. 传奇机长！', 'D. 孩子们，我回来了！'],
    correct: 3,
    explain:
      '每当有人失踪或消失，“复出”时弹幕就会刷“想你了，牢大”。而本人回归时，常以扮演者顶着科比头像说出“孩子们，我回来了”作为标准仪式。',
    fx: ''
  },
  {
    id: 'q5',
    q: '如果网友嫌弃你连牢大的黑称和事件都搞不清楚，想让你去补课，你大概率会被刷什么快闪词汇？',
    options: ['A. 牢字辈考核未过，开除籍贯', 'B. 肘击准备', 'C. 云南曼巴', 'D. 你也想起舞吗？'],
    correct: 0,
    explain: '此题为趣味送分题：正确答案是 A，目的是为了生成专属称号做铺垫。',
    fx: ''
  }
]

const currentQ = computed(() => {
  const q = ldQuestions[state.ld.qIndex]
  const tip = state.ld.profileTip && state.ld.qIndex === 3 ? state.ld.profileTip : ''
  return { ...q, tip }
})

function ensureProfileTip() {
  const key = 'ld:likedTags'
  let tags = _storageGet(key, null)
  if (!Array.isArray(tags) || tags.length !== 5) {
    const pool = ['贵州科比', '大姐夫', '职场PUA', '催婚亲戚', '洛洛历险记', '冰红茶']
    const picked: string[] = []
    while (picked.length < 5) {
      const t = pool[Math.floor(Math.random() * pool.length)]
      if (!picked.includes(t)) picked.push(t)
    }
    tags = picked
    _storageSet(key, tags)
  }
  if (tags.includes('贵州科比') || tags.includes('大姐夫')) {
    state.ld.profileTip = '检测到你关注贵州科比，特此降低 Q4 难度'
    return
  }
  if (tags.includes('职场PUA') || tags.includes('催婚亲戚')) {
    state.ld.profileTip = '检测到你被职场/亲戚围攻，建议优先解锁“复活赛密语”'
    return
  }
  state.ld.profileTip = '检测到你近期刷到抽象二创，建议直接开冲 5 题拿证'
}

function timeSlogan() {
  const h = new Date().getHours()
  if (h >= 11 && h <= 13) return '早中晚都要牢控自己'
  if (h >= 23 || h < 5) return '又在熬夜准备打复活赛'
  return '孩子们，我回来了！'
}

function rankByScore(score: number) {
  if (score <= 0)
    return {
      rank: '曼巴实习生',
      title: '入狱未满',
      desc: '建议左转去刷视频补课，再肘击空气玩抽象。'
    }
  if (score === 20)
    return {
      rank: '牢小鬼',
      title: '知道点皮毛',
      desc: '继续在互联网充当气氛组，下次别刷《See You Again》了。'
    }
  if (score >= 40 && score <= 60)
    return {
      rank: '冰红茶品鉴师',
      title: '牢字辈考核通过',
      desc: '每天掌握各种地狱配图，小心机长在你耳边吹“我复活塞高”。'
    }
  if (score === 80)
    return {
      rank: '先天曼巴圣体',
      title: '狱中战神',
      desc: '全网牢大叫你一声大！曼巴精神由你肘击传承。'
    }
  return {
    rank: '数字生命复活者',
    title: '灵魂融合',
    desc: '经过两次死亡，牢大在此刻与你灵魂融合，你已彻底化身互联网抽象符号。'
  }
}

async function playElbow() {
  const AudioCtx = (window as any).AudioContext || (window as any).webkitAudioContext
  if (!AudioCtx) return
  const ctx = new AudioCtx()
  if (ctx.state === 'suspended') await ctx.resume()
  const o = ctx.createOscillator()
  const g = ctx.createGain()
  o.type = 'square'
  o.frequency.setValueAtTime(110, ctx.currentTime)
  o.frequency.exponentialRampToValueAtTime(55, ctx.currentTime + 0.06)
  g.gain.setValueAtTime(0.001, ctx.currentTime)
  g.gain.exponentialRampToValueAtTime(0.22, ctx.currentTime + 0.01)
  g.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.12)
  o.connect(g).connect(ctx.destination)
  o.start()
  o.stop(ctx.currentTime + 0.13)
}

function drawAvatar(type: string) {
  if (!ldCanvas) return
  const c = ldCanvas.getContext('2d')
  if (!c) return
  const w = ldCanvas.width
  const h = ldCanvas.height
  c.clearRect(0, 0, w, h)
  const pix = (x: number, y: number, s: number, col: string) => {
    c.fillStyle = col
    c.fillRect(x, y, s, s)
  }
  if (type === 'kobe') {
    for (let y = 0; y < h; y += 1) {
      for (let x = 0; x < w; x += 1) {
        const v = (Math.sin((x + y) * 0.35) + 1) * 0.5
        pix(x, y, 1, `rgba(20,18,40,${0.25 + v * 0.15})`)
      }
    }
    for (let y = 12; y < 54; y += 1) for (let x = 12; x < 54; x += 1) pix(x, y, 1, '#b57a4e')
    for (let y = 16; y < 20; y += 1) for (let x = 14; x < 52; x += 1) pix(x, y, 1, '#5b2cff')
    for (let y = 22; y < 26; y += 1) for (let x = 20; x < 26; x += 1) pix(x, y, 1, '#111125')
    for (let y = 22; y < 26; y += 1) for (let x = 40; x < 46; x += 1) pix(x, y, 1, '#111125')
    for (let y = 34; y < 38; y += 1) for (let x = 28; x < 36; x += 1) pix(x, y, 1, '#7a4a2c')
    for (let y = 44; y < 48; y += 1) for (let x = 24; x < 44; x += 1) pix(x, y, 1, '#3b1a10')
    for (let y = 10; y < 16; y += 1) for (let x = 18; x < 22; x += 1) pix(x, y, 1, '#ffcc54')
    return
  }
  if (type === 'tea') {
    c.fillStyle = 'rgba(0,0,0,.18)'
    c.fillRect(0, 0, w, h)
    c.fillStyle = '#1b132a'
    c.fillRect(18, 10, 28, 50)
    c.fillStyle = '#ffcc54'
    c.fillRect(18, 20, 28, 26)
    c.fillStyle = '#7b3cff'
    c.fillRect(18, 46, 28, 14)
    c.fillStyle = '#0b0b14'
    c.fillRect(22, 23, 20, 9)
    c.fillRect(22, 35, 20, 6)
    c.fillStyle = '#ffffff'
    c.font = '8px ui-monospace, monospace'
    c.fillText('冰红茶', 22, 30)
    return
  }
  c.fillStyle = 'rgba(0,0,0,.18)'
  c.fillRect(0, 0, w, h)
  c.translate(w / 2, h / 2)
  c.strokeStyle = '#ffcc54'
  c.lineWidth = 3
  c.beginPath()
  c.arc(0, 0, 10, 0, Math.PI * 2)
  c.stroke()
  c.strokeStyle = '#7b3cff'
  c.lineWidth = 4
  for (let i = 0; i < 4; i += 1) {
    c.beginPath()
    c.moveTo(0, 0)
    c.lineTo(0, -26)
    c.stroke()
    c.rotate(Math.PI / 2)
  }
  c.setTransform(1, 0, 0, 1, 0, 0)
}

function resetLdUi() {
  clearTimeout(ldShowTimer)
  ldShowTimer = null
  state.ld.cardVisible = false
  state.ld.drawerVisible = false
  state.ld.stage = 'loading'
  state.ld.qIndex = 0
  state.ld.score = 0
  state.ld.canNext = false
  state.ld.explainVisible = false
  state.ld.chosenIndex = -1
  state.ld.avatar = 'kobe'
  state.ld.no = ''
  state.ld.skinTitle = ''
  state.ld.rankText = ''
  state.ld.rankDesc = ''
  state.ld.timeSlogan = ''
}

function computeNo(score: number) {
  const seed =
    (_storageGet('ld:seed', '') || '').toString() || Math.random().toString(36).slice(2, 10)
  if (!_storageGet('ld:seed', '')) _storageSet('ld:seed', seed)
  const base = Math.floor(((parseInt(seed.slice(0, 6), 36) || 0) + score * 97) % 999999)
  return `MAN-${String(base).padStart(6, '0')}`
}

function openLd(mode: 'loading' | 'preview') {
  pause()
  state.ld.drawerVisible = true
  ensureProfileTip()
  if (mode === 'preview') {
    state.ld.stage = 'result'
    state.ld.score = 60
    state.ld.no = computeNo(state.ld.score)
    state.ld.timeSlogan = timeSlogan()
    const r = rankByScore(state.ld.score)
    state.ld.skinTitle = '牢大专区通缉令'
    state.ld.rankText = `${r.rank} · ${r.title}`
    state.ld.rankDesc = r.desc
    nextTick(() => drawAvatar(state.ld.avatar))
    return
  }
  state.ld.stage = 'loading'
}

function closeLd() {
  state.ld.drawerVisible = false
}

function startQuiz() {
  state.ld.stage = 'quiz'
  state.ld.qIndex = 0
  state.ld.score = 0
  state.ld.canNext = false
  state.ld.explainVisible = false
  state.ld.chosenIndex = -1
  ensureProfileTip()
}

function optClass(i: number) {
  if (state.ld.chosenIndex === -1) return ''
  if (i === currentQ.value.correct) return 'correct'
  if (i === state.ld.chosenIndex && i !== currentQ.value.correct) return 'wrong'
  return 'dim'
}

async function choose(i: number) {
  if (state.ld.chosenIndex !== -1) return
  state.ld.chosenIndex = i
  const correct = i === currentQ.value.correct
  if (correct) state.ld.score += 20
  state.ld.explainVisible = true
  state.ld.canNext = true
  if (currentQ.value.fx === 'elbow' && correct) await playElbow()
}

function nextStep() {
  if (!state.ld.canNext) return
  if (state.ld.qIndex < 4) {
    state.ld.qIndex += 1
    state.ld.canNext = false
    state.ld.explainVisible = false
    state.ld.chosenIndex = -1
    return
  }
  state.ld.stage = 'result'
  state.ld.no = computeNo(state.ld.score)
  state.ld.timeSlogan = timeSlogan()
  const skin = state.ld.score >= 40 ? '牢大专区通缉令' : '复活赛资格证'
  state.ld.skinTitle = skin
  const r = rankByScore(state.ld.score)
  state.ld.rankText = `${r.rank} · ${r.title}`
  state.ld.rankDesc = r.desc
  nextTick(() => drawAvatar(state.ld.avatar))
}

function setAvatar(type: 'kobe' | 'tea' | 'rotor') {
  state.ld.avatar = type
  drawAvatar(type)
}

function savePoster() {
  const out = document.createElement('canvas')
  out.width = 1080
  out.height = 1920
  const c = out.getContext('2d')
  if (!c) return
  const g = c.createLinearGradient(0, 0, 0, out.height)
  g.addColorStop(0, '#06040c')
  g.addColorStop(1, '#110820')
  c.fillStyle = g
  c.fillRect(0, 0, out.width, out.height)
  const g2 = c.createRadialGradient(260, 360, 0, 260, 360, 820)
  g2.addColorStop(0, 'rgba(123,60,255,.30)')
  g2.addColorStop(1, 'rgba(123,60,255,0)')
  c.fillStyle = g2
  c.fillRect(0, 0, out.width, out.height)
  const g3 = c.createRadialGradient(860, 500, 0, 860, 500, 860)
  g3.addColorStop(0, 'rgba(255,204,84,.24)')
  g3.addColorStop(1, 'rgba(255,204,84,0)')
  c.fillStyle = g3
  c.fillRect(0, 0, out.width, out.height)

  c.fillStyle = 'rgba(0,0,0,.25)'
  c.fillRect(90, 230, 900, 1180)
  c.strokeStyle = 'rgba(255,255,255,.18)'
  c.lineWidth = 6
  c.strokeRect(90, 230, 900, 1180)

  c.fillStyle = 'rgba(255,255,255,.92)'
  c.font = '900 54px ui-monospace, monospace'
  c.fillText(state.ld.skinTitle, 140, 320)
  c.font = '700 30px ui-monospace, monospace'
  c.fillStyle = 'rgba(255,255,255,.78)'
  c.fillText(`执法官编号：${state.ld.no}`, 140, 370)

  const av = document.createElement('canvas')
  av.width = 160
  av.height = 160
  const avCtx = av.getContext('2d')
  if (avCtx) {
    const tmp = ldCanvas
    if (tmp) {
      avCtx.imageSmoothingEnabled = false
      avCtx.drawImage(tmp, 0, 0, av.width, av.height)
    } else {
      drawAvatar(state.ld.avatar)
      avCtx.imageSmoothingEnabled = false
      avCtx.drawImage(ldCanvas, 0, 0, av.width, av.height)
    }
  }
  c.imageSmoothingEnabled = false
  c.drawImage(av, 140, 420, 300, 300)
  c.imageSmoothingEnabled = true

  c.fillStyle = 'rgba(255,255,255,.92)'
  c.font = '900 44px ui-sans-serif, system-ui'
  c.fillText(state.ld.rankText, 140, 780)
  c.fillStyle = 'rgba(255,255,255,.82)'
  c.font = '800 34px ui-sans-serif, system-ui'
  c.fillText(`得分：${state.ld.score}/100`, 140, 840)
  c.fillStyle = 'rgba(255,255,255,.76)'
  c.font = '700 30px ui-sans-serif, system-ui'
  const lines: string[] = []
  let cur = ''
  for (const ch of state.ld.rankDesc) {
    cur += ch
    if (cur.length >= 18) {
      lines.push(cur)
      cur = ''
    }
  }
  if (cur) lines.push(cur)
  lines.slice(0, 3).forEach((ln, i) => c.fillText(ln, 140, 900 + i * 46))

  c.fillStyle = 'rgba(255,204,84,.90)'
  c.font = '900 32px ui-monospace, monospace'
  c.fillText('扣1查询我的牢大执法官编号！', 140, 1290)
  c.fillStyle = 'rgba(255,255,255,.62)'
  c.font = '700 28px ui-monospace, monospace'
  c.fillText(state.ld.timeSlogan, 140, 1340)

  const a = document.createElement('a')
  a.href = out.toDataURL('image/png')
  a.download = `牢大_${state.ld.no}_${state.ld.score}.png`
  a.click()
}

function sharePoster() {
  const msg = `扣1查询我的牢大执法官编号！${state.ld.no}（${state.ld.score}/100，${state.ld.rankText}）`
  _copy(msg)
}

function ugcJump() {
  const msg = `作为 ${state.ld.rankText.split(' · ')[0]} 我有一个冰红茶想和机长谈谈`
  _copy(msg)
}

function restart() {
  state.ld.stage = 'loading'
  state.ld.qIndex = 0
  state.ld.score = 0
  state.ld.canNext = false
  state.ld.explainVisible = false
  state.ld.chosenIndex = -1
  state.ld.avatar = 'kobe'
  state.ld.no = ''
  state.ld.skinTitle = ''
  state.ld.rankText = ''
  state.ld.rankDesc = ''
  state.ld.timeSlogan = ''
}

onMounted(() => {
  // console.log('video', this.localItem.aweme_id)
  // console.log(this.commentVisible)
  state.height = document.body.clientHeight
  state.width = document.body.clientWidth
  videoEl.currentTime = 0
  let fun = (e) => {
    state.currentTime = Math.ceil(e.target.currentTime)
    state.playX = (state.currentTime - 1) * state.step
  }
  videoEl.addEventListener('loadedmetadata', () => {
    state.videoScreenHeight = videoEl.videoHeight / (videoEl.videoWidth / state.width)
    state.duration = videoEl.duration
    state.progressBarRect = progressEl.getBoundingClientRect()
    state.step = state.progressBarRect.width / Math.floor(state.duration)
    videoEl.addEventListener('timeupdate', fun)
  })

  let eventTester = (e, t: string) => {
    videoEl.addEventListener(
      e,
      () => {
        // console.log('eventTester', e, state.item.aweme_id)
        if (e === 'playing') state.loading = false
        if (e === 'waiting') {
          if (!state.paused && !state.ignoreWaiting) {
            state.loading = true
          }
        }
        let s = false
        if (s) {
          console.log(e, t)
        }
      },
      false
    )
  }

  // eventTester("loadstart", '客户端开始请求数据'); //客户端开始请求数据
  // eventTester("abort", '客户端主动终止下载（不是因为错误引起）'); //客户端主动终止下载（不是因为错误引起）
  // eventTester("loadstart", '客户端开始请求数据'); //客户端开始请求数据
  // eventTester("progress", '客户端正在请求数据'); //客户端正在请求数据
  // // eventTester("suspend", '延迟下载'); //延迟下载
  // eventTester("abort", '客户端主动终止下载（不是因为错误引起），'); //客户端主动终止下载（不是因为错误引起），
  // eventTester("error", '请求数据时遇到错误'); //请求数据时遇到错误
  // eventTester("stalled", '网速失速'); //网速失速
  // eventTester("play", 'play()和autoplay开始播放时触发'); //play()和autoplay开始播放时触发
  // eventTester("pause", 'pause()触发'); //pause()触发
  // eventTester("loadedmetadata", '成功获取资源长度'); //成功获取资源长度
  // eventTester("loadeddata"); //
  eventTester('waiting', '等待数据，并非错误') //等待数据，并非错误
  eventTester('playing', '开始回放') //开始回放
  // eventTester("canplay", '/可以播放，但中途可能因为加载而暂停'); //可以播放，但中途可能因为加载而暂停
  // eventTester("canplaythrough", '可以播放，歌曲全部加载完毕'); //可以播放，歌曲全部加载完毕
  // eventTester("seeking", '寻找中'); //寻找中
  // eventTester("seeked", '寻找完毕'); //寻找完毕
  // // eventTester("timeupdate",'播放时间改变'); //播放时间改变
  // eventTester("ended", '播放结束'); //播放结束
  // eventTester("ratechange", '播放速率改变'); //播放速率改变
  // eventTester("durationchange", '资源长度改变'); //资源长度改变
  // eventTester("volumechange", '音量改变'); //音量改变

  // console.log('mounted')
  // bus.off('singleClickBroadcast')
  bus.on(EVENT_KEY.SINGLE_CLICK_BROADCAST, click)
  bus.on(EVENT_KEY.DIALOG_MOVE, onDialogMove)
  bus.on(EVENT_KEY.DIALOG_END, onDialogEnd)
  bus.on(EVENT_KEY.OPEN_COMMENTS, onOpenComments)
  bus.on(EVENT_KEY.CLOSE_COMMENTS, onCloseComments)
  bus.on(EVENT_KEY.OPEN_SUB_TYPE, onOpenSubType)
  bus.on(EVENT_KEY.CLOSE_SUB_TYPE, onCloseSubType)

  bus.on(EVENT_KEY.REMOVE_MUTED, removeMuted)
})

onUnmounted(() => {
  // console.log('unmounted')
  bus.off(EVENT_KEY.SINGLE_CLICK_BROADCAST, click)
  bus.off(EVENT_KEY.DIALOG_MOVE, onDialogMove)
  bus.off(EVENT_KEY.DIALOG_END, onDialogEnd)
  bus.off(EVENT_KEY.OPEN_COMMENTS, onOpenComments)
  bus.off(EVENT_KEY.CLOSE_COMMENTS, onCloseComments)
  bus.off(EVENT_KEY.OPEN_SUB_TYPE, onOpenSubType)
  bus.off(EVENT_KEY.CLOSE_SUB_TYPE, onCloseSubType)
  bus.off(EVENT_KEY.REMOVE_MUTED, removeMuted)
  clearTimeout(ldShowTimer)
})

watch(
  () => props.item?.aweme_id,
  () => {
    resetLdUi()
    const t = `${props.item?.desc || ''} ${props.item?.author?.nickname || ''} ${props.item?.music?.title || ''}`
    state.ld.isRelevant = /牢大|科比|kobe|曼巴/i.test(String(t))
  },
  { immediate: true }
)

watch(
  () => props.isPlay,
  (newVal, oldVal) => {
    if (newVal === oldVal) return
    if (!newVal) {
      resetLdUi()
      return
    }
    resetLdUi()
    const t = `${props.item?.desc || ''} ${props.item?.author?.nickname || ''} ${props.item?.music?.title || ''}`
    state.ld.isRelevant = /牢大|科比|kobe|曼巴/i.test(String(t))
    if (state.ld.isRelevant) {
      ldShowTimer = setTimeout(() => {
        if (props.isPlay && !state.commentVisible && !state.ld.drawerVisible) {
          state.ld.cardVisible = true
        }
      }, 3000)
    }
  },
  { immediate: true }
)

function removeMuted() {
  state.isMuted = false
}

function onOpenSubType() {
  state.commentVisible = true
}

function onCloseSubType() {
  state.commentVisible = false
}

function onDialogMove({ tag, e }) {
  if (state.commentVisible && tag === 'comment') {
    _css(videoEl, 'transition-duration', `0ms`)
    _css(videoEl, 'height', `calc(var(--vh, 1vh) * 30 + ${e}px)`)
  }
}

function onDialogEnd({ tag, isClose }) {
  if (state.commentVisible && tag === 'comment') {
    console.log('isClose', isClose)
    _css(videoEl, 'transition-duration', `300ms`)
    if (isClose) {
      state.commentVisible = false
      _css(videoEl, 'height', '100%')
    } else {
      _css(videoEl, 'height', 'calc(var(--vh, 1vh) * 30)')
    }
  }
}

function onOpenComments(id) {
  if (id === props.item.aweme_id) {
    _css(videoEl, 'transition-duration', `300ms`)
    _css(videoEl, 'height', 'calc(var(--vh, 1vh) * 30)')
    state.commentVisible = true
  }
}

function onCloseComments() {
  if (state.commentVisible) {
    _css(videoEl, 'transition-duration', `300ms`)
    _css(videoEl, 'height', '100%')
    state.commentVisible = false
  }
}

function click({ uniqueId, index, type }) {
  if (props.position.uniqueId === uniqueId && props.position.index === index) {
    if (type === EVENT_KEY.ITEM_TOGGLE) {
      if (props.isLive) {
        pause()
        bus.emit(EVENT_KEY.NAV, {
          path: '/home/live',
          query: { id: props.item.aweme_id }
        })
      } else {
        if (state.status === SlideItemPlayStatus.Play) {
          pause()
        } else {
          play()
        }
      }
    }
    if (type === EVENT_KEY.ITEM_STOP) {
      videoEl.currentTime = 0
      state.ignoreWaiting = true
      pause()
      resetLdUi()
      setTimeout(() => (state.ignoreWaiting = false), 300)
    }
    if (type === EVENT_KEY.ITEM_PLAY) {
      videoEl.currentTime = 0
      state.ignoreWaiting = true
      play()
      resetLdUi()
      const t = `${props.item?.desc || ''} ${props.item?.author?.nickname || ''} ${props.item?.music?.title || ''}`
      state.ld.isRelevant = /牢大|科比|kobe|曼巴/i.test(String(t))
      if (state.ld.isRelevant) {
        ldShowTimer = setTimeout(() => {
          if (isPlaying && !state.commentVisible && !state.ld.drawerVisible) {
            state.ld.cardVisible = true
          }
        }, 3000)
      }
      setTimeout(() => (state.ignoreWaiting = false), 300)
    }
  }
}

function play() {
  state.status = SlideItemPlayStatus.Play
  videoEl.volume = 1
  videoEl.play()
}

function pause() {
  state.status = SlideItemPlayStatus.Pause
  videoEl.pause()
}

function touchstart(e) {
  _stopPropagation(e)
  state.start.x = e.touches[0].pageX
  state.last.x = state.playX
  state.last.time = state.currentTime
}

function touchmove(e) {
  // console.log('move',e)
  _stopPropagation(e)
  state.isMove = true
  pause()
  let dx = e.touches[0].pageX - state.start.x
  state.playX = state.last.x + dx
  state.currentTime = state.last.time + Math.ceil(Math.ceil(dx) / state.step)
  if (state.currentTime <= 0) state.currentTime = 0
  if (state.currentTime >= state.duration) state.currentTime = state.duration
}

function touchend(e) {
  // console.log('end', e)
  _stopPropagation(e)
  if (isPlaying) return
  setTimeout(() => (state.isMove = false), 1000)
  videoEl.currentTime = state.currentTime
  play()
}
</script>

<style scoped lang="less">
.video-wrapper {
  position: relative;
  font-size: 14rem;
  width: 100%;
  height: 100%;
  text-align: center;

  video {
    max-width: 100%;
    height: 100%;
    transition:
      height,
      margin-top 0.3s;
    //background: black;
    /*position: absolute;*/
  }

  .float {
    position: absolute;
    left: 0;
    top: 0;
    height: 100%;
    width: 100%;

    .normal {
      position: absolute;
      bottom: 0;
      width: 100%;
      transition: all 0.3s;

      .comment-status {
        display: flex;
        align-items: center;

        .comment {
          .type-comment {
            display: flex;
            background: rgb(130, 21, 44);
            border-radius: 50px;
            padding: 3px;
            margin-bottom: 20px;

            .avatar {
              width: 36px;
              height: 36px;
              border-radius: 50%;
            }

            .right {
              margin: 0 10px;
              color: var(--second-text-color);

              .name {
                margin-right: 10px;
              }

              .text {
                color: white;
              }
            }
          }

          .loveds {
          }

          .type-loved {
            width: 40px;
            height: 40px;
            position: relative;
            margin-bottom: 20px;
            animation: test 1s;
            animation-delay: 0.5s;

            .avatar {
              width: 36px;
              height: 36px;
              border-radius: 50%;
            }

            .loved {
              position: absolute;
              bottom: 0;
              left: 20px;
              width: 10px;
              height: 10px;
              background: red;
              padding: 3px;
              border-radius: 50%;
              border: 2px solid white;
            }
          }

          @keyframes test {
            from {
              display: block;
              transform: translate3d(0, 0, 0);
            }
            to {
              display: none;
              transform: translate3d(0, -60px, 0);
            }
          }
        }
      }
    }

    .progress {
      z-index: 10;
      @w: 90%;
      position: absolute;
      bottom: -1rem;
      height: 10rem;
      left: calc((100% - @w) / 2);
      width: @w;
      display: flex;
      align-items: flex-end;
      margin-bottom: 2rem;

      .time {
        position: absolute;
        z-index: 9;
        font-size: 24px;
        bottom: 50px;
        left: 0;
        right: 0;
        color: white;
        text-align: center;

        .duration {
          color: darkgray;
        }
      }

      @radius: 10rem;

      @h: 2rem;
      @tr: height 0.3s;

      .bg {
        transition: @tr;
        position: absolute;
        width: 100%;
        height: @h;
        background: #4f4f4f;
        border-radius: @radius;
      }

      @p: 50px;

      .progress-line {
        transition: @tr;
        height: calc(@h + 0.5rem);
        width: @p;
        border-radius: @radius 0 0 @radius;
        background: #777777;
        z-index: 1;
      }

      .point {
        transition: all 0.2s;
        width: @h+2;
        height: @h+2;
        border-radius: 50%;
        background: gray;
        z-index: 2;
        transform: translate(-1rem, 1rem);
      }
    }

    & .move {
      @h: 10rem;

      .bg {
        height: @h;
        background: var(--active-main-bg);
      }

      .progress-line {
        height: @h;
        background: var(--second-text-color);
      }

      .point {
        width: @h+2;
        height: @h+2;
        background: white;
      }
    }

    & .stop {
      @h: 4rem;

      .bg {
        height: @h;
      }

      .progress-line {
        height: @h;
        background: white;
      }

      .point {
        width: @h+2;
        height: @h+2;
        background: white;
      }
    }
  }
}

.living {
  position: absolute;
  left: 50%;
  font-size: 18rem;
  border-radius: 50rem;
  border: 1px solid #e0e0e0;
  padding: 15rem 20rem;
  line-height: 1;
  color: white;
  top: 70%;
  transform: translate(-50%, -50%);
}

.ld-smart-card {
  position: absolute;
  left: 12rem;
  right: 12rem;
  bottom: 16rem;
  padding: 12rem;
  border-radius: 16rem;
  border: 1px solid rgba(255, 255, 255, 0.16);
  background: linear-gradient(180deg, rgba(16, 10, 30, 0.92), rgba(8, 6, 16, 0.9));
  box-shadow: 0 22px 70px rgba(0, 0, 0, 0.65);
  backdrop-filter: blur(10px);
  z-index: 12;

  .ld-smart-top {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    gap: 10rem;

    .ld-smart-title {
      font-weight: 900;
      font-size: 14rem;
      letter-spacing: 0.3rem;
    }

    .ld-chip {
      flex: 0 0 auto;
      padding: 6rem 10rem;
      border-radius: 999rem;
      border: 1px solid rgba(123, 60, 255, 0.35);
      background: rgba(123, 60, 255, 0.12);
      color: rgba(240, 232, 255, 0.96);
      font-size: 11rem;
      font-weight: 800;
      letter-spacing: 0.2rem;
    }
  }

  .ld-smart-desc {
    margin-top: 7rem;
    font-size: 12rem;
    line-height: 1.35;
    color: rgba(255, 255, 255, 0.76);
  }

  .ld-smart-btns {
    margin-top: 10rem;
    display: flex;
    gap: 10rem;

    .ld-btn {
      flex: 1 1 auto;
      height: 38rem;
      border-radius: 14rem;
      border: 1px solid rgba(255, 255, 255, 0.16);
      background: rgba(0, 0, 0, 0.16);
      color: rgba(255, 255, 255, 0.9);
      font-size: 13rem;
      font-weight: 900;
      cursor: pointer;
    }

    .ld-btn.primary {
      border-color: rgba(255, 204, 84, 0.34);
      background: linear-gradient(135deg, rgba(255, 204, 84, 0.22), rgba(123, 60, 255, 0.14));
    }
  }
}

.ld-titlebar {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10rem;
  padding: 12rem 12rem 10rem;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  background:
    linear-gradient(90deg, rgba(123, 60, 255, 0.16), rgba(255, 204, 84, 0.1)), rgba(0, 0, 0, 0.14);

  .ld-titlebar-left {
    display: flex;
    gap: 6rem;
    align-items: center;
  }

  .ld-dot {
    width: 10rem;
    height: 10rem;
    border-radius: 999rem;
    border: 1px solid rgba(255, 255, 255, 0.18);
    background: rgba(255, 255, 255, 0.08);
  }
  .ld-dot.purple {
    background: rgba(123, 60, 255, 0.65);
  }
  .ld-dot.gold {
    background: rgba(255, 204, 84, 0.7);
  }
  .ld-dot.gray {
    background: rgba(255, 255, 255, 0.18);
  }

  .ld-titlebar-text {
    flex: 1 1 auto;
    text-align: center;
    font-family:
      ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, 'Liberation Mono', 'Courier New',
      monospace;
    font-weight: 900;
    font-size: 12rem;
    letter-spacing: 0.6rem;
    color: rgba(255, 255, 255, 0.9);
  }

  .ld-close {
    width: 34rem;
    height: 34rem;
    border-radius: 12rem;
    border: 1px solid rgba(255, 255, 255, 0.14);
    background: rgba(255, 255, 255, 0.06);
    color: rgba(255, 255, 255, 0.9);
    cursor: pointer;
  }
}

.ld-pane {
  padding: 12rem;
  display: flex;
  flex-direction: column;
  gap: 12rem;
  color: rgba(255, 255, 255, 0.92);

  .ld-big {
    display: flex;
    flex-direction: column;
    gap: 8rem;
  }

  .ld-big-title {
    font-size: 16rem;
    font-weight: 980;
    line-height: 1.15;
  }

  .ld-3d {
    color: rgba(255, 238, 200, 0.98);
    text-shadow:
      0 1px 0 rgba(0, 0, 0, 0.35),
      0 2px 0 rgba(0, 0, 0, 0.35),
      0 3px 0 rgba(0, 0, 0, 0.35),
      0 4px 0 rgba(0, 0, 0, 0.35),
      0 8px 20px rgba(0, 0, 0, 0.55),
      0 0 16px rgba(255, 204, 84, 0.2);
  }

  .ld-slogan {
    font-size: 12rem;
    color: rgba(255, 255, 255, 0.78);
    line-height: 1.4;
  }

  .ld-sub {
    font-size: 12rem;
    color: rgba(255, 255, 255, 0.76);
    line-height: 1.45;
  }

  .ld-cta {
    height: 42rem;
    border-radius: 14rem;
    border: 1px solid rgba(255, 204, 84, 0.28);
    background: rgba(255, 204, 84, 0.1);
    color: rgba(255, 255, 255, 0.92);
    font-weight: 900;
    font-size: 13rem;
    cursor: pointer;
  }
  .ld-cta:disabled {
    opacity: 0.55;
    cursor: not-allowed;
  }

  .ld-snow {
    border-radius: 16rem;
    border: 1px solid rgba(255, 255, 255, 0.12);
    background: rgba(0, 0, 0, 0.18);
    overflow: hidden;
    position: relative;
    height: 160rem;
  }
  .ld-snow::before {
    content: '';
    position: absolute;
    inset: -40%;
    background:
      repeating-radial-gradient(
        circle at 20% 30%,
        rgba(255, 255, 255, 0.22) 0 1px,
        transparent 2px 7px
      ),
      repeating-radial-gradient(
        circle at 60% 60%,
        rgba(255, 255, 255, 0.18) 0 1px,
        transparent 2px 8px
      ),
      repeating-radial-gradient(
        circle at 85% 25%,
        rgba(255, 255, 255, 0.14) 0 1px,
        transparent 2px 9px
      );
    opacity: 0.65;
    filter: contrast(140%);
    animation: ldSnow 880ms steps(2, end) infinite;
  }
  .ld-snow::after {
    content: '';
    position: absolute;
    inset: 0;
    background:
      linear-gradient(180deg, rgba(255, 255, 255, 0.08), transparent 38%, rgba(0, 0, 0, 0.22)),
      radial-gradient(900px 300px at 50% 110%, rgba(123, 60, 255, 0.18), transparent 60%);
    mix-blend-mode: overlay;
    pointer-events: none;
  }
  .ld-snow-text {
    position: absolute;
    left: 12rem;
    bottom: 10rem;
    font-size: 12rem;
    color: rgba(255, 255, 255, 0.76);
    font-family: ui-monospace, monospace;
    letter-spacing: 0.3rem;
  }

  @keyframes ldSnow {
    0% {
      transform: translate3d(-2%, -2%, 0);
    }
    50% {
      transform: translate3d(2%, 1.6%, 0);
    }
    100% {
      transform: translate3d(-1%, 2%, 0);
    }
  }

  .ld-quiz-top {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 10rem;
  }
  .ld-mini {
    font-size: 11rem;
    color: rgba(255, 255, 255, 0.7);
  }
  .ld-progress {
    height: 10rem;
    border-radius: 999rem;
    border: 1px solid rgba(255, 255, 255, 0.12);
    background: rgba(0, 0, 0, 0.2);
    overflow: hidden;
  }
  .ld-bar {
    height: 100%;
    background: linear-gradient(90deg, rgba(123, 60, 255, 0.9), rgba(255, 204, 84, 0.88));
    transition: width 280ms ease;
  }
  .ld-q {
    font-weight: 920;
    font-size: 14rem;
    line-height: 1.25;
  }
  .ld-tip {
    border-radius: 16rem;
    border: 1px solid rgba(255, 255, 255, 0.12);
    background: rgba(0, 0, 0, 0.16);
    padding: 10rem;
    color: rgba(255, 255, 255, 0.8);
    font-size: 12rem;
    line-height: 1.45;
  }
  .ld-opts {
    display: flex;
    flex-direction: column;
    gap: 10rem;
  }
  .ld-opt {
    width: 100%;
    text-align: left;
    padding: 12rem;
    border-radius: 16rem;
    border: 1px solid rgba(255, 255, 255, 0.14);
    background: rgba(0, 0, 0, 0.18);
    cursor: pointer;
    font-weight: 900;
    color: rgba(255, 255, 255, 0.9);
  }
  .ld-opt.correct {
    border-color: rgba(73, 255, 154, 0.3);
    background: rgba(73, 255, 154, 0.1);
  }
  .ld-opt.wrong {
    border-color: rgba(255, 77, 125, 0.28);
    background: rgba(255, 77, 125, 0.1);
  }
  .ld-opt.dim {
    opacity: 0.75;
  }
  .ld-explain {
    border-radius: 16rem;
    border: 1px solid rgba(255, 255, 255, 0.12);
    background: rgba(0, 0, 0, 0.16);
    padding: 10rem;
    color: rgba(255, 255, 255, 0.8);
    font-size: 12rem;
    line-height: 1.45;
  }

  .ld-result-head {
    display: flex;
    justify-content: space-between;
    align-items: flex-end;
    gap: 10rem;
  }
  .ld-result-skin {
    font-weight: 980;
    letter-spacing: 0.6rem;
    font-size: 14rem;
    font-family: ui-monospace, monospace;
  }
  .ld-no {
    font-size: 11rem;
    color: rgba(255, 255, 255, 0.8);
    border: 1px solid rgba(255, 255, 255, 0.14);
    padding: 6rem 8rem;
    border-radius: 12rem;
    background: rgba(0, 0, 0, 0.16);
  }
  .ld-wanted {
    border-radius: 18rem;
    border: 1px solid rgba(255, 255, 255, 0.14);
    background:
      radial-gradient(900px 340px at 20% 20%, rgba(123, 60, 255, 0.18), transparent 60%),
      radial-gradient(900px 340px at 86% 32%, rgba(255, 204, 84, 0.16), transparent 62%),
      linear-gradient(180deg, rgba(0, 0, 0, 0.26), rgba(0, 0, 0, 0.14));
    padding: 12rem;
    display: flex;
    gap: 10rem;
    align-items: stretch;
  }
  .ld-avatar {
    width: 96rem;
    height: 96rem;
    border-radius: 18rem;
    border: 1px solid rgba(255, 255, 255, 0.14);
    background: rgba(0, 0, 0, 0.18);
    display: flex;
    align-items: center;
    justify-content: center;
    overflow: hidden;
  }
  .ld-avatar canvas {
    width: 92rem;
    height: 92rem;
    image-rendering: pixelated;
  }
  .ld-stats {
    flex: 1 1 auto;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    min-width: 0;
    gap: 10rem;
  }
  .ld-rank {
    font-weight: 980;
    font-size: 14rem;
    line-height: 1.1;
  }
  .ld-score {
    font-size: 12rem;
    color: rgba(255, 255, 255, 0.8);
  }
  .ld-desc {
    font-size: 12rem;
    color: rgba(255, 255, 255, 0.7);
    line-height: 1.35;
  }

  .ld-picks {
    display: flex;
    gap: 8rem;
  }
  .ld-pick {
    flex: 1 1 auto;
    border-radius: 14rem;
    border: 1px solid rgba(255, 255, 255, 0.14);
    background: rgba(0, 0, 0, 0.14);
    padding: 10rem;
    font-weight: 900;
    cursor: pointer;
    font-size: 12rem;
    color: rgba(255, 255, 255, 0.9);
  }
  .ld-pick.on {
    border-color: rgba(255, 204, 84, 0.3);
    background: rgba(255, 204, 84, 0.1);
  }

  .ld-actions {
    display: flex;
    gap: 10rem;
    flex-wrap: wrap;
  }
  .ld-btn2 {
    flex: 1 1 calc(50% - 5rem);
    height: 40rem;
    border-radius: 14rem;
    border: 1px solid rgba(255, 255, 255, 0.16);
    background: rgba(0, 0, 0, 0.16);
    color: rgba(255, 255, 255, 0.9);
    font-size: 13rem;
    font-weight: 900;
    cursor: pointer;
  }
  .ld-btn2.primary {
    border-color: rgba(255, 204, 84, 0.34);
    background: linear-gradient(135deg, rgba(255, 204, 84, 0.22), rgba(123, 60, 255, 0.14));
  }
}
</style>
