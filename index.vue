<template>
  <div class="a" @touchstart="ts" @touchend="te">
    <!-- Clean Minimal Header -->
    <header class="b">
      <h1>Snake</h1>
      <div class="s-wrap">
        <span>Score: <b class="w">{{ s }}</b></span>
        <span class="l">|</span>
        <span>High: <b class="w">{{ h }}</b></span>
      </div>
    </header>

    <!-- Perfectly Geometric Game Board Area -->
    <main class="c-container">
      <div class="c">
        <div v-if="o" class="o" @click="r">
          <h2>GAME OVER</h2>
          <p>Tap anywhere to restart</p>
        </div>
        <div v-for="y in 20" :key="y" class="row">
          <div v-for="x in 20" :key="x" :class="['p', { s: e(x, y), f: f.x == x && f.y == y }]"></div>
        </div>
      </div>
    </main>

    <!-- Universal Touch Control Sheet Container -->
    <footer class="f">
      <div class="d">
        <div></div><button @click="d(0, -1)">▲</button><div></div>
        <button @click="d(-1, 0)">◀</button><div class="x"></div><button @click="d(1, 0)">▶</button>
        <div></div><button @click="d(0, 1)">▼</button><div></div>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const s = ref(0), h = ref(0), o = ref(false), k = ref([{ x: 10, y: 10 }]), f = ref({ x: 5, y: 5 })
let v = { x: 1, y: 0 }, n = { x: 1, y: 0 }, g = null, tx = 0, ty = 0

const e = (x, y) => k.value.some(p => p.x === x && p.y === y)
const d = (x, y) => { if ((x !== 0 && v.x === 0) || (y !== 0 && v.y === 0)) n = { x, y } }

// Secure mobile swipe tracking fixing index pointer mutations
const ts = (e) => { 
  if (e.touches && e.touches[0]) {
    tx = e.touches[0].clientX
    ty = e.touches[0].clientY 
  }
}

const te = (e) => {
  if (!e.changedTouches || !e.changedTouches[0]) return
  const dx = e.changedTouches[0].clientX - tx
  const dy = e.changedTouches[0].clientY - ty
  if (Math.max(Math.abs(dx), Math.abs(dy)) < 30) return
  Math.abs(dx) > Math.abs(dy) ? d(dx > 0 ? 1 : -1, 0) : d(0, dy > 0 ? 1 : -1)
}

const r = () => { k.value = [{ x: 10, y: 10 }]; v = { x: 1, y: 0 }; n = { x: 1, y: 0 }; s.value = 0; o.value = false; m() }
const m = () => f.value = { x: Math.floor(Math.random() * 20) + 1, y: Math.floor(Math.random() * 20) + 1 }

const u = () => {
  if (o.value) return
  v = { ...n }
  const hd = { x: k.value[0].x + v.x, y: k.value[0].y + v.y }
  if (hd.x < 1 || hd.x > 20 || hd.y < 1 || hd.y > 20 || k.value.some(p => p.x === hd.x && p.y === hd.y)) {
    o.value = true; if (s.value > h.value) h.value = s.value; return
  }
  k.value.unshift(hd)
  hd.x === f.value.x && hd.y === f.value.y ? (s.value += 10, m()) : k.value.pop()
}

onMounted(() => {
  r(); g = setInterval(u, 130)
  window.addEventListener('keydown', e => {
    if (e.key === 'ArrowUp') d(0, -1); if (e.key === 'ArrowDown') d(0, 1)
    if (e.key === 'ArrowLeft') d(-1, 0); if (e.key === 'ArrowRight') d(1, 0)
  })
})
onUnmounted(() => clearInterval(g))
</script>

<style scoped>
/* App Parent Canvas Frame Structure */
.a { width: 100vw; height: 100vh; background: #000; color: #fff; display: flex; flex-direction: column; align-items: center; justify-content: space-between; padding: 20px; font-family: sans-serif; box-sizing: border-box; user-select: none; overflow: hidden; }
.b { text-align: center; margin-bottom: 10px; width: 100%; } 
h1 { margin: 0; font-size: 20px; text-transform: uppercase; color: #e2e8f0; letter-spacing: 1.5px; } 
.s-wrap { margin-top: 4px; color: #71717a; font-size: 13px; font-weight: 500; display: flex; justify-content: center; gap: 8px; }
.w { color: #fff; } .l { color: #27272a; }

/* Grid Guard Rail Box Fixing Square Proportions */
.c-container { width: 100%; max-width: 340px; aspect-ratio: 1 / 1; display: flex; align-items: center; justify-content: center; margin: auto 0; }
.c { width: 100%; height: 100%; background: #111112; border: 2px solid #1c1c1e; display: flex; flex-direction: column; position: relative; box-shadow: 0 20px 40px rgba(0,0,0,0.6); }
.row { display: flex; width: 100%; flex: 1; }
.p { flex: 1; aspect-ratio: 1 / 1; background: transparent; border: 0.5px solid #000000; box-sizing: border-box; }

/* Theme Element Colors overrides */
.p.s { background: #3a3a3c; }
.p.f { background: #fff; box-shadow: 0 0 8px #fff; transition: background 0.1s ease; }
.o { position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.95); display: flex; flex-direction: column; align-items: center; justify-content: center; z-index: 10; cursor: pointer; }
.o h2 { color: #ef4444; margin: 0; font-size: 22px; letter-spacing: 1px; }
.o p { color: #71717a; font-size: 12px; margin-top: 6px; }

/* Lower Toolbar Configurations */
.f { width: 100%; display: flex; justify-content: center; padding-top: 15px; }
.d { display: grid; grid-template-columns: repeat(3, 1fr); gap: 6px; width: 140px; }
button { background: #1c1c1e; border: 1px solid #2c2c2e; color: #a1a1aa; padding: 12px; font-weight: 700; cursor: pointer; font-size: 13px; border-radius: 0; display: flex; align-items: center; justify-content: center; transition: background 0.1s; }
button:active { background: #3a3a3c; color: #fff; border-color: #48484a; }
.x { background: #1c1c1e; border: 1px solid #2c2c2e; }

/* Responsive break ensuring layout density defaults on tiny viewports */
@media (max-width: 420px) {
  .c-container { max-width: 88vw; }
}
@media (max-height: 600px) and (orientation: portrait) {
  .f { display: none; } /* Hide physical panel triggers to maximize mobile screen heights */
}
</style>
