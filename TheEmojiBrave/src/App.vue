<template>
  <!-- 视口安全框：防止元素溢出屏幕 -->
  <div class="viewport-frame">
    <!-- 规则速查表 -->
    <div class="cheat-sheet">
      <div class="rule-row">🧟 僵尸: 剑/盾 | 🪨 石头: 剑/跳 | 👿 恶魔: 盾/跳</div>
      <div class="rule-row">🦅 飞鸟: 滑/跳 | 👻 幽灵: 法/滑</div>
    </div>

    <!-- HUD -->
    <div class="hud">
      <span class="hp">{{ hearts }}</span>
      <span class="score">🏆 击败: {{ stats.defeated }}</span>
    </div>

    <!-- 场景层 -->
    <div class="scene" :class="sceneAnimClass">
      <div class="sky"></div>
      <div class="ground"></div>
      <div class="path"></div>
      <div class="damage-line"></div>
      
      <div v-if="obstacle" class="entity" :style="entityStyle">
        {{ obstacle.emoji }}
      </div>

      <div v-if="feedback" class="feedback" :class="{ success: feedback.includes('成功') }">
        {{ feedback }}
      </div>
    </div>

    <!-- 第一人称手持物（改为 absolute 锚定在游戏框内，解决滚轮分层） -->
    <div class="fp-item left" :class="{ 'anim-sword': activeAnim === 'sword' }">🗡️</div>
    <div class="fp-item right" :class="{ 'anim-shield': activeAnim === 'shield' }">🛡️</div>

    <!-- 调试摄像头 -->
    <video ref="camRef" autoplay playsinline muted class="debug-cam"></video>

    <!-- 操作区 -->
    <div class="controls">
      <button 
        v-for="g in GESTURES" 
        :key="g.id" 
        @click="handleInput(g.id)"
        :disabled="!isPlaying || isProcessing"
      >
        {{ g.label }}
      </button>
    </div>

    <!-- 遮罩层 -->
    <div v-if="!isPlaying && !gameOver" class="overlay" @click="startGame">
      <h1>🧙‍♂️ 手势勇者</h1>
      <p>点击开始冒险</p>
    </div>
    <div v-if="gameOver" class="overlay" @click="restartGame">
      <h1>💀 阵亡</h1>
      <p>击败: {{ stats.defeated }} | 死因: {{ stats.deathCause || '无' }}</p>
      <p class="hint">点击重试</p>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, computed, onMounted, onUnmounted, onBeforeMount } from 'vue'

// 强制锁定视口缩放与滚动（防止浏览器默认行为干扰）
onBeforeMount(() => {
  document.querySelector('meta[name="viewport"]')?.setAttribute('content', 'width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no')
  document.documentElement.style.overflow = 'hidden'
  document.body.style.overflow = 'hidden'
  document.body.style.touchAction = 'none'
})

// ================= 1. 配置与映射表 =================
const GESTURES = [
  { id: 'sword',  label: '✊ 剑' },
  { id: 'shield', label: '🖐 盾' },
  { id: 'jump',   label: '✌️ 跳' },
  { id: 'magic',  label: '🔮 法' },
  { id: 'slide',  label: '🛹 滑' }
]

const ENEMIES = [
  { type: 'zombie', emoji: '🧟', counters: ['sword', 'shield'] },
  { type: 'rock',   emoji: '🪨', counters: ['sword', 'jump'] },
  { type: 'devil',  emoji: '👿', counters: ['shield', 'jump'] },
  { type: 'bird',   emoji: '🦅', counters: ['slide', 'jump'] },
  { type: 'ghost',  emoji: '👻', counters: ['magic', 'slide'] }
]

const CONFIG = {
  PROGRESS_SPEED: 1.2,
  CONSECUTIVE_THRESHOLD: 3,
  SAFE_TIME_ON_SUCCESS: 600,
  SAFE_TIME_ON_DAMAGE: 1200
}

// ================= 2. 响应式状态 =================
const hp = ref(3)
const isPlaying = ref(false)
const gameOver = ref(false)
const isProcessing = ref(false)
const isInvincible = ref(false)
const activeAnim = ref('')
const sceneAnimClass = ref('')
const feedback = ref('')
const obstacle = ref(null)
const progress = ref(0)

const stats = reactive({ sword: 0, shield: 0, jump: 0, magic: 0, slide: 0, defeated: 0, deathCause: '' })
const hearts = computed(() => Array.from({ length: 3 }, (_, i) => i < hp.value ? '❤️' : '🖤').join(''))

let lastInputGesture = null
let inputStreak = 0
let progressTimer = null
const camRef = ref(null)

// ================= 3. 计算属性 =================
const entityStyle = computed(() => {
  if (!obstacle.value) return {}
  const t = progress.value / 100
  // 🔧 碰撞解耦：top 严格映射进度，视觉缩放独立计算
  // 起点 35vh -> 终点 80vh（严格对齐红线）
  const top = 35 + t * 45 
  const scale = 3.0 + t * 9.0
  return {
    top: `${top}vh`,
    transform: `translate(-50%, -50%) scale(${scale})`
  }
})

// ================= 4. 游戏核心循环 =================
const startGame = () => {
  hp.value = 3; gameOver.value = false; isPlaying.value = true
  Object.assign(stats, { sword: 0, shield: 0, jump: 0, magic: 0, slide: 0, defeated: 0, deathCause: '' })
  resetGameState()
  spawnEntity()
}

const spawnEntity = () => {
  if (!isPlaying.value) return
  obstacle.value = ENEMIES[Math.floor(Math.random() * ENEMIES.length)]
  resetGameState()
  
  clearInterval(progressTimer)
  progressTimer = setInterval(() => {
    if (!isPlaying.value || isProcessing.value || isInvincible.value) return
    progress.value += CONFIG.PROGRESS_SPEED
    // 🔧 严格进度判定：无视视觉缩放/浏览器缩放，到达100%即触发
    if (progress.value >= 100) {
      clearInterval(progressTimer)
      applyDamage(obstacle.value)
    }
  }, 100)
}

const applyDamage = (cause) => {
  if (isInvincible.value) return
  hp.value--
  stats.deathCause = cause.emoji
  obstacle.value = null
  feedback.value = `💥 受伤！`
  
  if (hp.value <= 0) {
    endGame()
  } else {
    setInvincible(CONFIG.SAFE_TIME_ON_DAMAGE, spawnEntity)
  }
}

const endGame = () => {
  isPlaying.value = false; gameOver.value = true
  clearInterval(progressTimer)
  console.group('🎮 对局结算')
  console.table(stats)
  console.groupEnd()
}

// ================= 5. 输入处理与防抖 =================
const handleInput = (gestureId) => {
  if (!isPlaying.value || !obstacle.value || isInvincible.value) return
  
  if (gestureId === lastInputGesture) {
    inputStreak++
  } else {
    lastInputGesture = gestureId
    inputStreak = 1
  }

  if (inputStreak >= CONFIG.CONSECUTIVE_THRESHOLD) {
    executeAction(gestureId)
    lastInputGesture = null
    inputStreak = 0
  }
}

// ================= 6. 动作执行与动画 =================
const executeAction = (gestureId) => {
  if (isProcessing.value) return
  isProcessing.value = true
  stats[gestureId]++
  activeAnim.value = gestureId
  
  const animMap = { sword: '', shield: '', jump: 'anim-jump', magic: 'anim-magic', slide: 'anim-slide' }
  sceneAnimClass.value = animMap[gestureId] || ''
  setTimeout(() => { activeAnim.value = ''; sceneAnimClass.value = '' }, 450)

  setTimeout(() => {
    if (!isPlaying.value || !obstacle.value) { isProcessing.value = false; return }
    
    const isValid = obstacle.value.counters.includes(gestureId)
    if (isValid) {
      clearInterval(progressTimer)
      feedback.value = `✅ 成功化解！`
      obstacle.value = null
      stats.defeated++
      setInvincible(CONFIG.SAFE_TIME_ON_SUCCESS, spawnEntity)
    } else {
      // 错误操作静默忽略，不干预游戏循环
    }
    isProcessing.value = false
  }, 200)
}

const setInvincible = (ms, callback) => {
  isInvincible.value = true
  setTimeout(() => { isInvincible.value = false; callback() }, ms)
}

const resetGameState = () => {
  progress.value = 0; feedback.value = ''; isProcessing.value = false; activeAnim.value = ''; sceneAnimClass.value = ''
  lastInputGesture = null; inputStreak = 0
}

// ================= 7. 生命周期 =================
const restartGame = () => { gameOver.value = false; startGame() }

onMounted(() => {
  if (navigator.mediaDevices?.getUserMedia) {
    navigator.mediaDevices.getUserMedia({ video: { width: 320, height: 240, facingMode: 'user' } })
      .then(s => { if (camRef.value) camRef.value.srcObject = s })
      .catch(() => console.warn('📷 摄像头不可用'))
  }
})

onUnmounted(() => { 
  clearInterval(progressTimer)
  document.documentElement.style.overflow = ''
  document.body.style.overflow = ''
  document.body.style.touchAction = ''
  if (camRef.value?.srcObject) camRef.value.srcObject.getTracks().forEach(t => t.stop()) 
})
</script>

<style scoped>
/* 全局视口锁定 */
:deep(html), :deep(body) { margin: 0; padding: 0; overflow: hidden; height: 100%; width: 100%; touch-action: none; }

.game-container { box-sizing: border-box; margin: 0; padding: 0; }
.viewport-frame {
  position: relative; width: 95vw; height: 95vh; margin: 2.5vh auto;
  border: 3px solid #333; background: #000; overflow: hidden;
  font-family: system-ui, sans-serif; user-select: none;
}

/* 速查表 */
.cheat-sheet { position: absolute; top: 2vh; left: 2vw; background: rgba(0,0,0,0.7); color: #fff; padding: 6px 10px; font-size: 0.8rem; z-index: 20; line-height: 1.3; border: 1px solid #555; white-space: nowrap; }

/* HUD */
.hud { position: absolute; top: 2vh; right: 2vw; display: flex; gap: 15px; font-size: 1.2rem; z-index: 20; color: #fff; font-weight: bold; text-shadow: 1px 1px 2px #000; }

/* 场景 */
.scene { position: absolute; inset: 0; }
.sky { position: absolute; top: 0; width: 100%; height: 30%; background: #87CEEB; }
.ground { position: absolute; top: 30%; width: 100%; height: 70%; background: #4CAF50; }
.path { position: absolute; top: 30%; width: 100%; height: 70%; background: #6D4C41; clip-path: polygon(46% 0%, 54% 0%, 100% 100%, 0% 100%); }
.damage-line { position: absolute; top: 80%; left: 0; width: 100%; height: 3px; background: #D32F2F; z-index: 5; }

.entity { position: absolute; left: 50%; top: 35vh; z-index: 6; transition: top 0.1s linear; }

.feedback { position: absolute; left: 50%; top: 65%; transform: translate(-50%, -50%); font-size: 1.8rem; font-weight: bold; z-index: 20; color: #fff; text-shadow: 2px 2px 0 #000; }

/* 动画 */
@keyframes jump-bob { 0% { transform: translateY(0); } 30% { transform: translateY(35px); } 60% { transform: translateY(-45px); } 100% { transform: translateY(0); } }
@keyframes magic-flash { 0% { filter: none; } 30% { filter: hue-rotate(240deg) brightness(1.8) saturate(1.5); } 100% { filter: none; } }
@keyframes slide-dash { 0% { transform: translateY(0); } 40% { transform: translateY(25px) scale(0.95); } 100% { transform: translateY(0); } }
.scene.anim-jump { animation: jump-bob 0.5s ease-out; }
.scene.anim-magic { animation: magic-flash 0.4s ease-out; }
.scene.anim-slide { animation: slide-dash 0.4s ease-out; }

/* 🔧 手持物：改为 absolute 锚定在 viewport-frame 内，彻底解决滚轮/缩放分层 */
.fp-item { position: absolute; font-size: 18rem; z-index: 50; pointer-events: none; }
/* 宝剑大幅抬高 */
.fp-item.left { left: 4vw; bottom: 22vh; transform: rotate(180deg); transform-origin: 50% 100%; }
.fp-item.right { right: 4vw; bottom: 0; transform: rotate(-15deg); transform-origin: 50% 50%; }

.fp-item.left.anim-sword { animation: sword-swing 0.4s ease-out; }
@keyframes sword-swing { 0% { transform: rotate(180deg); } 40% { transform: rotate(110deg) translate(-30px, -40px); } 100% { transform: rotate(180deg); } }
.fp-item.right.anim-shield { animation: shield-bash 0.4s ease-out; }
@keyframes shield-bash { 0% { transform: rotate(-15deg); } 40% { transform: rotate(-5deg) translateX(40px) scale(1.15); } 100% { transform: rotate(-15deg); } }

/* 控件与摄像头 */
.controls { position: absolute; bottom: 2vh; width: 100%; display: flex; justify-content: center; gap: 10px; z-index: 60; }
.controls button { font-size: 1rem; padding: 8px 16px; border: 2px solid #000; background: #FFF; cursor: pointer; font-weight: bold; border-radius: 0; }
.controls button:active:not(:disabled) { background: #E0E0E0; transform: translateY(2px); }
.controls button:disabled { opacity: 0.4; cursor: not-allowed; }

.overlay { position: absolute; inset: 0; background: rgba(0,0,0,0.5); display: flex; flex-direction: column; justify-content: center; align-items: center; cursor: pointer; z-index: 100; color: #fff; text-align: center; }
.overlay h1 { font-size: 2.5rem; margin-bottom: 8px; text-shadow: 2px 2px 4px #000; }
.hint { margin-top: 12px; animation: blink 1s infinite; }
@keyframes blink { 50% { opacity: 0.4; } }

.debug-cam { position: absolute; top: 10vh; right: 2vw; width: 140px; height: 105px; border: 2px solid #000; background: #000; z-index: 70; transform: scaleX(-1); border-radius: 0; }
</style>