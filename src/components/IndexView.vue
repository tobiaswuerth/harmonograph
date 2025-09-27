<script setup lang="ts">
import { onMounted, onUnmounted, ref, watch } from 'vue'

// --- STATE & PARAMETERS ---
const isRunning = ref(false)

// Canvas dimensions
const canvasWidth = 1180
const canvasHeight = 800

const disk1RotationSpeed = ref(0.114)
const disk2RotationSpeed = ref(0.113)
const disk3RotationSpeed = ref(0.112)
const disk1Size = ref(128)
const disk2Size = ref(128)
const disk3Size = ref(150)
const stickLength1 = ref(500)
const stickLength2 = ref(500)

const disk3X = ref(300)
const disk3Y = ref(640)
const disk2X = ref(820)
const disk2Y = ref(640)

const nPerFrame = ref(100)

const path = ref<{ x: number; y: number }[]>([]);
let context: CanvasRenderingContext2D | null = null
let time = 0
let animationFrameId: number | null = null
let lastPenPos: { x: number; y: number } | null = null

onMounted(() => {
  const canvas = document.getElementById('harmonograph-canvas') as HTMLCanvasElement
  if (canvas) {
    canvas.width = canvasWidth
    canvas.height = canvasHeight
    context = canvas.getContext('2d')
    drawScene()
  }
})

onUnmounted(() => {
  pauseSim()
})

function getMechanismState(t: number) {
  // 1. Calculate current angles of the disks
  const angle1 = t * disk1RotationSpeed.value
  const angle2 = t * disk2RotationSpeed.value
  const angle3 = t * disk3RotationSpeed.value

  // Disk 3 (center pendulum)
  const C3 = { x: disk3X.value, y: disk3Y.value }

  // Disk 1 (attached to Disk 3)
  const C1 = {
    x: C3.x + disk3Size.value * Math.cos(angle3),
    y: C3.y + disk3Size.value * Math.sin(angle3)
  }
  const P1 = {
    x: C1.x + disk1Size.value * Math.cos(angle1 - Math.PI / 4),
    y: C1.y + disk1Size.value * Math.sin(angle1 - Math.PI / 4)
  }

  // Disk 2 (fixed pendulum)
  const C2 = { x: disk2X.value, y: disk2Y.value }
  const P2 = {
    x: C2.x + disk2Size.value * Math.cos(angle2 - 3 * Math.PI / 4),
    y: C2.y + disk2Size.value * Math.sin(angle2 - 3 * Math.PI / 4)
  }

  // 3. Calculate pen position (intersection of two circles)
  const r1 = stickLength1.value
  const r2 = stickLength2.value
  const dSq = (P2.x - P1.x) ** 2 + (P2.y - P1.y) ** 2
  const d = Math.sqrt(dSq)

  // Check if the sticks can connect
  if (d > r1 + r2 || d < Math.abs(r1 - r2)) {
    return { C1, C2, C3, P1, P2, penPos: null } // Mechanism is "broken"
  }

  const a = (r1 ** 2 - r2 ** 2 + dSq) / (2 * d)
  const h = Math.sqrt(Math.max(0, r1 ** 2 - a ** 2))
  const midX = P1.x + a * (P2.x - P1.x) / d
  const midY = P1.y + a * (P2.y - P1.y) / d

  const pen1 = {
    x: midX + h * (P2.y - P1.y) / d,
    y: midY - h * (P2.x - P1.x) / d,
  }
  const pen2 = {
    x: midX - h * (P2.y - P1.y) / d,
    y: midY + h * (P2.x - P1.x) / d,
  }

  // To avoid the linkage flipping, choose the intersection point closest to the last one
  let penPos = pen1;
  if (lastPenPos) {
    const dist1 = Math.hypot(pen1.x - lastPenPos.x, pen1.y - lastPenPos.y)
    const dist2 = Math.hypot(pen2.x - lastPenPos.x, pen2.y - lastPenPos.y)
    if (dist2 < dist1) {
      penPos = pen2
    }
  }

  return { C1, C2, C3, P1, P2, penPos }
}

function drawScene() {
  if (!context) return

  const state = getMechanismState(isRunning.value ? time : 0)

  // Clear canvas with background color
  context.fillStyle = '#1d1d1d'
  context.fillRect(0, 0, canvasWidth, canvasHeight)

  // Draw the mechanism for visualization
  context.strokeStyle = 'rgba(204, 204, 204, 0.5)'
  context.lineWidth = 0.5

  // Draw Disks
  context.beginPath(); context.arc(state.C1.x, state.C1.y, disk1Size.value, 0, 2 * Math.PI); context.stroke()
  context.beginPath(); context.arc(state.C2.x, state.C2.y, disk2Size.value, 0, 2 * Math.PI); context.stroke()
  context.beginPath(); context.arc(state.C3.x, state.C3.y, disk3Size.value, 0, 2 * Math.PI); context.stroke()

  // Draw connecting rods (sticks)
  if (state.penPos) {
    context.beginPath(); context.moveTo(state.P1.x, state.P1.y); context.lineTo(state.penPos.x, state.penPos.y); context.stroke()
    context.beginPath(); context.moveTo(state.P2.x, state.P2.y); context.lineTo(state.penPos.x, state.penPos.y); context.stroke()
  }
  // Draw link from C3 to C1
  context.beginPath(); context.moveTo(state.C3.x, state.C3.y); context.lineTo(state.C1.x, state.C1.y); context.stroke()

  // draw links from center of disk to attachment points
  context.beginPath(); context.moveTo(state.C1.x, state.C1.y); context.lineTo(state.P1.x, state.P1.y); context.stroke()
  context.beginPath(); context.moveTo(state.C2.x, state.C2.y); context.lineTo(state.P2.x, state.P2.y); context.stroke()

  // Draw the harmonograph path
  if (path.value.length > 1) {
    context.beginPath()
    context.strokeStyle = '#8C3A09'
    context.lineWidth = 0.5
    context.moveTo(path.value[0].x, path.value[0].y)
    for (let i = 1; i < path.value.length; i++) {
      context.lineTo(path.value[i].x, path.value[i].y)
    }
    context.stroke()
  }
}

function animate() {
  if (!isRunning.value) return;

  for (let i = 0; i < nPerFrame.value; i++) {
    time++
    const state = getMechanismState(time)

    if (state.penPos) {
      if (path.value.length > 10000) {
        path.value.shift(); // Remove oldest point to limit path length
      }
      path.value.push(state.penPos)
      lastPenPos = state.penPos
    } else {
      console.warn("Mechanism linkage is broken. Pausing simulation.")
      pauseSim()
      break
    }
  }

  drawScene()
  animationFrameId = requestAnimationFrame(animate)
}

function resumeSim() {
  if (!isRunning.value) {
    isRunning.value = true
    animate()
  }
}

function pauseSim() {
  isRunning.value = false
  if (animationFrameId) {
    cancelAnimationFrame(animationFrameId)
    animationFrameId = null
  }
}

function clearPen() {
  path.value = []
}

function exportSVG() {
  if (path.value.length === 0) {
    alert('No path to export!');
    return;
  }
  const pathData = path.value.map((p, i) => (i === 0 ? 'M' : 'L') + `${p.x} ${p.y}`).join(' ');
  const svgContent = `
    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 ${canvasWidth} ${canvasHeight}" width="${canvasWidth}" height="${canvasHeight}">
      <path d="${pathData}" fill="none" stroke="red" stroke-width="0.5" />
    </svg>
  `;
  const blob = new Blob([svgContent], { type: 'image/svg+xml' });
  const url = URL.createObjectURL(blob);
  const link = document.createElement('a');
  link.href = url;
  link.download = 'harmonograph.svg';
  link.click();
  URL.revokeObjectURL(url);
}

function debounce(func: Function, wait: number) {
  let timeout: number | null = null;
  return function (...args: any[]) {
    if (timeout !== null) {
      clearTimeout(timeout);
    }
    timeout = window.setTimeout(() => {
      func(...args);
    }, wait);
  };
}

watch(
  [disk1Size, disk2Size, disk3Size, stickLength1, stickLength2, disk2X, disk3X, disk2Y, disk3Y, disk1RotationSpeed, disk2RotationSpeed, disk3RotationSpeed],
  () => {
    debounce(() => {
      clearPen();
      drawScene();
    }, 10)();
  }
)

</script>

<template>
  <h1>Harmonograph</h1>
  <div class="main-controls">
    <button @click="pauseSim" v-if="isRunning" class="pause-button">■ Pause</button>
    <button @click="resumeSim" v-else class="resume-button">► Resume</button>
    <button @click="clearPen" class="clear-button">Clear Path</button>
    <button @click="exportSVG" class="export-button">Export SVG</button>
    <label for="nPerFrame">Steps per Frame:</label>
    <input type="number" id="nPerFrame" v-model.number="nPerFrame" min="1" max="100" />
  </div>
  <div class="controls">
    <!-- Pendulum 3 (Center) Controls -->
    <div>
      <u>Circle 3</u>
      <br />
      <label>X</label>
      <input type="range" :min="0" :max="canvasWidth" step="1" v-model.number="disk3X" />
      <span>{{ disk3X }}</span>
      <br />
      <label>Y</label>
      <input type="range" :min="0" :max="canvasHeight" step="1" v-model.number="disk3Y" />
      <span>{{ disk3Y }}</span>
      <br />
      <label>Rotation</label>
      <input type="range" min="-0.4" max="0.4" step="0.001" v-model.number="disk3RotationSpeed" />
      <span>{{ disk3RotationSpeed.toFixed(3) }}</span>
      <br />
      <label>Disk Size</label>
      <input type="range" min="10" max="300" step="1" v-model.number="disk3Size" />
      <span>{{ disk3Size }}</span>
    </div>
    <div>
      <u>Circle 1</u>
      <br />
      <label>Rotation</label>
      <input type="range" min="-0.4" max="0.4" step="0.001" v-model.number="disk1RotationSpeed" />
      <span>{{ disk1RotationSpeed.toFixed(3) }}</span>
      <br />
      <label>Disk Size</label>
      <input type="range" min="10" max="300" step="1" v-model.number="disk1Size" />
      <span>{{ disk1Size }}</span>
      <br />
      <label>Stick Length</label>
      <input type="range" min="100" max="800" step="1" v-model.number="stickLength1" />
      <span>{{ stickLength1 }}</span>
    </div>
    <!-- Pendulum 2 Controls -->
    <div>
      <u>Circle 2</u>
      <br />
      <label>X</label>
      <input type="range" :min="0" :max="canvasWidth" step="1" v-model.number="disk2X" />
      <span>{{ disk2X }}</span>
      <br />
      <label>Y</label>
      <input type="range" :min="0" :max="canvasHeight" step="1" v-model.number="disk2Y" />
      <span>{{ disk2Y }}</span>
      <br />
      <label>Rotation</label>
      <input type="range" min="-0.4" max="0.4" step="0.001" v-model.number="disk2RotationSpeed" />
      <span>{{ disk2RotationSpeed.toFixed(3) }}</span>
      <br />
      <label>Disk Size</label>
      <input type="range" min="10" max="300" step="1" v-model.number="disk2Size" />
      <span>{{ disk2Size }}</span>
      <br />
      <label>Stick Length</label>
      <input type="range" min="100" max="800" step="1" v-model.number="stickLength2" />
      <span>{{ stickLength2 }}</span>
    </div>
  </div>
  <div class="canvas-container">
    <canvas id="harmonograph-canvas"></canvas>
  </div>
</template>

<style scoped>
.main-controls button {
  padding: 8px 16px;
  font-size: 1rem;
  margin-right: 10px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  color: white;
}

.pause-button {
  background-color: #f44336;
}

.resume-button {
  background-color: #45a049;
}

.clear-button {
  background-color: #008CBA;
}

.export-button {
  background-color: #555555;
}

.canvas-container {
  margin-top: 1rem;
  width: 100%;
  overflow-x: auto;
}

#harmonograph-canvas {
  background-color: #1d1d1d;
  border: 1px solid #ccc;
}

.controls {
  display: flex;
  flex-wrap: wrap;
  margin-top: 1rem;
  gap: 1rem;
}

.controls>div {
  border: 1px solid #ccc;
  padding: .5rem 1rem;
  flex: 1 1 200px;
  border-radius: 8px;
}


h1 {
  font-size: 2rem;
  border-bottom: 1px solid #ccc;
  padding-bottom: .5rem;
}

h3 {
  margin-top: 0;
}
</style>
