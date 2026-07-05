<template>
  <div class="a" @touchstart="ts" @touchend="te">
    <header class="b">
      <h1>Snake</h1>
      <p>Score: <b>{{ s }}</b> | High: <b>{{ h }}</b></p>
    </header>

    <main class="c">
      <div v-if="o" class="o" @click="r">
        <h2>GAME OVER</h2>
        <p>Tap to restart</p>
      </div>
      <div v-for="y in 20" :key="y" class="row">
        <div v-for="x in 20" :key="x" :class="['p', { s: e(x, y), f: f.x == x && f.y == y }]"></div>
      </div>
    </main>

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
const ts = (e) => { tx = e.touches[0].clientX; ty = e.touches[0].clientY }

const te = (e) => {
  const dx = e.changedTouches[0].clientX - tx, dy = e.changedTouches[0].clientY - ty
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
  r(); g = setInterval(u, 140)
  window.addEventListener('keydown', e => {
    if (e.key === 'ArrowUp') d(0, -1); if (e.key === 'ArrowDown') d(0, 1)
    if (e.key === 'ArrowLeft') d(-1, 0); if (e.key === 'ArrowRight') d(1, 0)
  })
})
onUnmounted(() => clearInterval(g))
</script>

<style scoped>
.a { width: 100vw; height: 100vh; background: #000; color: #fff; display: flex; flex-direction: column; align-items: center; justify-content: space-between; padding: 12px; font-family: sans-serif; box-sizing: border-box; user-select: none; overflow: hidden; }
.b { text-align: center; height: 10%; margin: 0; } h1 { margin: 0; font-size: 20px; text-transform: uppercase; color: #e2e8f0; } p { margin: 2px 0; color: #71717a; font-size: 13px; }
.c { width: 100%; max-width: 420px; flex: 1; background: #1c1c1e; border: 2px solid #2c2c2e; display: flex; flex-direction: column; position: relative; }
.row { display: flex; flex: 1; }
.p { flex: 1; background: transparent; border: 0.5px solid #141416; }
.p.s { background: #3a3a3c; }
.p.f { background: #fff; box-shadow: 0 0 4px #fff; }
.o { position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.9); display: flex; flex-direction: column; align-items: center; justify-content: center; z-index: 10; }
.o h2 { color: #ef4444; margin: 0; font-size: 24px; }
.f { width: 100%; padding: 8px 0; display: flex; justify-content: center; }
.d { display: grid; grid-template-columns: repeat(3, 1fr); gap: 4px; width: 150px; }
button { background: #1c1c1e; border: 1px solid #2c2c2e; color: #a1a1aa; padding: 10px; font-weight: 700; cursor: pointer; font-size: 14px; border-radius: 0; display: flex; align-items: center; justify-content: center; }
button:active { background: #3a3a3c; color: #fff; }
.x { background: #1c1c1e; border: 1px solid #2c2c2e; }

/* Hide desktop keypad on small screens to favor gestures */
@media (max-height: 580px) or (max-width: 400px) {
  .f { display: none; }
  .c { max-height: 85%; }
}
</style>
