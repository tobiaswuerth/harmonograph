<script setup lang="ts">
import { onMounted, ref, watch } from 'vue'
import { Engine, Events, Body, Constraint, Render, Runner, Bodies, Composite } from 'matter-js'

const engine = Engine.create({
  gravity: { x: 0, y: 0 },
  constraintIterations: 100,
  enableSleeping: true
});
const runner = Runner.create({
  maxFrameTime: 1000 / 60,
  maxUpdates: 50,
});
const renderer = ref<Render | null>(null);
const isRunning = ref(false);

const disk1RotationSpeed = ref(-0.31);
const disk2RotationSpeed = ref(0.29);
const disk1Size = ref(128);
const disk2Size = ref(128);
const stickLength1 = ref(512);
const stickLength2 = ref(512);

const diskGap = ref(600);

let disk1: Matter.Body;
let disk2: Matter.Body;
let stick1: Matter.Body;
let stick2: Matter.Body;
let axle1: Matter.Constraint;
let axle2: Matter.Constraint;
let stickConstraint: Matter.Constraint;
let constraint1: Matter.Constraint;
let constraint2: Matter.Constraint;

const path = ref<{ x: number; y: number }[]>([]);
let context: CanvasRenderingContext2D | null = null;

function resumeSim() {
  Runner.run(runner, engine);
  isRunning.value = true;
}
function pauseSim() {
  Runner.stop(runner);
  isRunning.value = false;
}

function drawPen() {
  if (!context) return;

  const anchor = {
    x: stick2.position.x - constraint2.pointB!.x,
    y: stick2.position.y - constraint2.pointB!.y
  };
  path.value.push(anchor);

  context.beginPath();
  context.strokeStyle = '#8C3A09';
  context.lineWidth = 0.5;
  path.value.forEach((point, index) => {
    if (index === 0) {
      context?.moveTo(point.x, point.y);
    } else {
      context?.lineTo(point.x, point.y);
    }
  });
  context.stroke();
}

function clearPen() {
  if (!context) return;
  path.value = [];
}
function exportSVG() {
  if (path.value.length === 0) {
    alert('No path to export!');
    return;
  }

  // Create SVG path data
  const pathData = path.value.map((point, index) => {
    return index === 0 ? `M ${point.x} ${point.y}` : `L ${point.x} ${point.y}`;
  }).join(' ');

  // Create SVG content
  const svgContent = `
    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 800" width="800" height="800">
      <path d="${pathData}" fill="none" stroke="red" stroke-width="0.5" />
    </svg>
  `;

  // Create a Blob and download the SVG
  const blob = new Blob([svgContent], { type: 'image/svg+xml' });
  const url = URL.createObjectURL(blob);
  const link = document.createElement('a');
  link.href = url;
  link.download = 'harmonograph.svg';
  link.click();
  URL.revokeObjectURL(url);
}

// Function to rebuild the bodies and constraints when sizes change
function rebuildWorld() {
  Composite.clear(engine.world, false, true);

  // Create disks with reactive sizes
  const xCenter = 800 / 2;
  const halfGap = diskGap.value / 2;
  const disk1X = xCenter - halfGap;
  const disk2X = xCenter + halfGap;

  disk1 = Bodies.circle(disk1X, 700, disk1Size.value, { isStatic: false, density: 1000, render: { fillStyle: '#2d2d2d' } });
  Body.rotate(disk1, -Math.PI / 4);
  axle1 = Constraint.create({ pointA: { x: disk1X, y: 700 }, bodyB: disk1, stiffness: 1 });

  disk2 = Bodies.circle(disk2X, 700, disk2Size.value, { isStatic: false, density: 1000, render: { fillStyle: '#2d2d2d' } });
  Body.rotate(disk2, -3 * Math.PI / 4);
  axle2 = Constraint.create({ pointA: { x: disk2X, y: 700 }, bodyB: disk2, stiffness: 1 });

  // Create sticks with reactive lengths
  stick1 = Bodies.rectangle(disk1X - 50, 330, stickLength1.value, 5, { isStatic: false, density: 0.0001, render: { fillStyle: '#2d2d2d' } });
  stick2 = Bodies.rectangle(disk2X + 50, 330, stickLength2.value, 5, { isStatic: false, density: 0.0001, render: { fillStyle: '#2d2d2d' } });

  // Attach sticks
  stickConstraint = Constraint.create({
    bodyA: stick1,
    pointA: { x: stickLength1.value / 2, y: 0 },
    bodyB: stick2,
    pointB: { x: -stickLength2.value / 2, y: 0 },
    stiffness: 1,
    length: 0
  });

  // Attach each stick to respective disk
  constraint1 = Constraint.create({
    bodyA: disk1,
    pointA: { x: disk1Size.value * Math.cos(-Math.PI / 4), y: disk1Size.value * Math.sin(-Math.PI / 4) },
    bodyB: stick1,
    pointB: { x: -stickLength1.value / 2, y: 0 },
    stiffness: 1,
    length: 0
  });
  constraint2 = Constraint.create({
    bodyA: disk2,
    pointA: { x: disk2Size.value * Math.cos(-3 * Math.PI / 4), y: disk2Size.value * Math.sin(-3 * Math.PI / 4) },
    bodyB: stick2,
    pointB: { x: stickLength2.value / 2, y: 0 },
    stiffness: 1,
    length: 0
  });

  Composite.add(engine.world, [disk1, disk2, axle1, axle2, stick1, stick2, stickConstraint, constraint1, constraint2]);
}

// Initial build
rebuildWorld();

onMounted(() => {
  renderer.value = Render.create({
    element: document.getElementById('matter-js-container') as HTMLElement,
    engine: engine,
    options: {
      width: 800,
      height: 800,
      pixelRatio: 1,
      background: '#1d1d1d',
      wireframes: true,
    }
  });
  Render.run(renderer.value);

  // setup canvas context for pen
  const canvas = renderer.value.canvas;
  context = canvas.getContext('2d');

  Events.on(engine, 'beforeUpdate', function () {
    Body.setAngularVelocity(disk1, disk1RotationSpeed.value);
    Body.setAngularVelocity(disk2, disk2RotationSpeed.value);
  });
  Events.on(engine, 'afterUpdate', function () {
    drawPen();
  });
});

// Watchers to rebuild world when sizes change
watch([disk1Size, disk2Size, stickLength1, stickLength2, diskGap], () => {
  rebuildWorld();
});
</script>

<template>
  <h1>Index</h1>
  <div>
    <h3>Controls</h3>
    <button @click="pauseSim" v-if="isRunning" class="pause-button">■ Pause</button>
    <button @click="resumeSim" v-else class="resume-button">► Resume</button>
    <button @click="clearPen" class="clear-button">Clear Pen</button>
    <button @click="exportSVG" class="export-button">Export SVG</button>
  </div>
  <div class="controls">
    <div>
      <h3>Disk Gap</h3>
      <input type="range" min="200" max="600" step="1" v-model.number="diskGap" />
      <span>{{ diskGap }}</span>
    </div>
    <div>
      <div>
        <h3>Disk 1 Rotation Speed</h3>
        <input type="range" min="-0.4" max="0.4" step="0.001" v-model.number="disk1RotationSpeed" />
        <span>{{ disk1RotationSpeed.toFixed(3) }}</span>
      </div>
      <div>
        <h3>Disk 1 Size</h3>
        <input type="range" min="10" max="300" step="1" v-model.number="disk1Size" />
        <span>{{ disk1Size }}</span>
      </div>
      <div>
        <h3>Stick 1 Length</h3>
        <input type="range" min="100" max="600" step="1" v-model.number="stickLength1" />
        <span>{{ stickLength1 }}</span>
      </div>
    </div>
    <div>
      <div>
        <h3>Disk 2 Rotation Speed</h3>
        <input type="range" min="-0.4" max="0.4" step="0.001" v-model.number="disk2RotationSpeed" />
        <span>{{ disk2RotationSpeed.toFixed(3) }}</span>
      </div>
      <div>
        <h3>Disk 2 Size</h3>
        <input type="range" min="10" max="300" step="1" v-model.number="disk2Size" />
        <span>{{ disk2Size }}</span>
      </div>
      <div>
        <h3>Stick 2 Length</h3>
        <input type="range" min="100" max="600" step="1" v-model.number="stickLength2" />
        <span>{{ stickLength2 }}</span>
      </div>
    </div>
  </div>
  <div id="matter-js-container"></div>
</template>

<style scoped>
.pause-button {
  background-color: #f44336;
}

.resume-button {
  background-color: #45a049;
}

#matter-js-container {
  border: 1px solid #ccc;
  margin-top: 1rem;
}

#matter-js-container canvas {
  max-width: 100%;
  height: auto;
  position: relative;
  z-index: 1;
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
  flex: 1 1 150px;
}

.controls input {
  margin-right: 1rem;
}

h1 {
  font-size: 2rem;
}
</style>
