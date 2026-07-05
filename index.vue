<template>
  <div class="a">
    <header class="b">
      <h1>Snake Game</h1>
      <p>Score: <b>{{ s }}</b> | High: <b>{{ h }}</b></p>
    </header>

    <main class="c">
      <!-- Game Over overlay panel -->
      <div v-if="o" class="o" @click="r">
        <h2>GAME OVER</h2>
        <p>Tap here to restart</p>
      </div>
      <!-- 20x20 Pixel Matrix Grid -->
      <div v-for="y in 20" :key="y" class="row">
        <div 
          v-for="x in 20" 
          :key="x" 
          :class="['p', { s: e(x, y), f: f.x == x && f.y == y }]"
        ></div>
      </div>
    </main>

    <!-- Lower Device Control Toolbar Container for Motion Touch Inputs -->
    <footer class="f">
      <div class="d">
        <div></div>
        <button @click="d(0, -1)" class="m">▲</button>
        <div></div>
        <button @click="d(-1, 0)" class="m">◀</button>
        <div class="x"></div>
        <button @click="d(1, 0)" class="m">▶</button>
        <div></div>
        <button @click="d(0, 1)" class="m">▼</button>
        <div></div>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const s = ref(0), h = ref(0), o = ref(false)
const k = ref([{ x: 10, y: 10 }]), f = ref({ x: 5, y: 5 })
let v = { x: 1, y: 0 }, n = { x: 1, y: 0 }, g = null

const e = (x, y) => k.value.some(p => p.x === x && p.y === y)

const d = (x, y) => {
  if ((x !== 0 && v.x === 0) || (y !== 0 && v.y === 0)) n = { x, y }
}

const r = () => {
  k.value = [{ x: 10, y: 10 }]
  v = { x: 1, y: 0 }; n = { x: 1, y: 0 }
  s.value = 0; o.value = false
  m()
}

const m = () => {
  f.value = { x: Math.floor(Math.random() * 20) + 1, y: Math.floor(Math.random() * 20) + 1 }
}

const u = () => {
  if (o.value) return
  v = { ...n }
  const hd = { x: k.value[0].x + v.x, y: k.value[0].y + v.y }

  if (hd.x < 1 || hd.x > 20 || hd.y < 1 || hd.y > 20 || k.value.some(p => p.x === hd.x && p.y === hd.y)) {
    o.value = true
    if (s.value > h.value) h.value = s.value
    return
  }

  k.value.unshift(hd)
  if (hd.x === f.value.x && hd.y === f.value.y) {
    s.value += 10
    m()
  } else {
    k.value.pop()
  }
}

onMounted(() => {
  r()
  g = setInterval(u, 150)
  window.addEventListener('keydown', e => {
    if (e.key === 'ArrowUp') d(0, -1)
    if (e.key === 'ArrowDown') d(0, 1)
    if (e.key === 'ArrowLeft') d(-1, 0)
    if (e.key === 'ArrowRight') d(1, 0)
  })
})

onUnmounted(() => clearInterval(g))
</script>

<style scoped>
.a { min-height: 100vh; background: #000; color: #fff; display: flex; flex-direction: column; align-items: center; justify-content: space-between; padding: 24px; font-family: sans-serif; box-sizing: border-box; user-select: none; }
.b { text-align: center; } h1 { margin: 0; font-size: 22px; color: #e2e8f0; text-transform: uppercase; letter-spacing: 1px; } p { margin: 6px 0; color: #71717a; font-size: 14px; }
.c { width: 100%; max-width: 280px; aspect-ratio: 1; background: #1c1c1e; border: 2px solid #2c2c2e; border-radius: 12px; display: flex; flex-direction: column; position: relative; overflow: hidden; }
.row { display: flex; flex: 1; }
.p { flex: 1; aspect-ratio: 1; background: transparent; border: 0.5px solid #141416; }
.p.s { background: #3a3a3c; }
.p.f { background: #fff; box-shadow: 0 0 6px #fff; }
.o { position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.85); display: flex; flex-direction: column; align-items: center; justify-content: center; cursor: pointer; }
.o h2 { color: #ef4444; margin: 0; font-size: 24px; letter-spacing: 2px; }
.o p { color: #a1a1aa; font-size: 12px; margin-top: 8px; }
.f { width: 100%; max-width: 280px; display: flex; flex-direction: column; margin-top: auto; }
.d { display: grid; grid-template-columns: repeat(3, 1fr); gap: 6px; width: 180px; margin: 0 auto; }
button { background: #1c1c1e; border: 1px solid #2c2c2e; color: #a1a1aa; padding: 14px; font-weight: 700; cursor: pointer; border-radius: 0; display: flex; align-items: center; justify-content: center; font-size: 16px; }
button:active { background: #3a3a3c; color: #fff; border-color: #48484a; }
.x { background: #1c1c1e; border: 1px solid #2c2c2e; }
</style>
