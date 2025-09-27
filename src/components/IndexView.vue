<script setup lang="ts">
import { onMounted, ref } from 'vue'
import { Engine, Events, Body, Constraint, Render, Runner, Bodies, Composite, Composites } from 'matter-js'

const engine = Engine.create({
  gravity: { x: 0, y: 0 },
  constraintIterations: 10
});
const runner = Runner.create();
const renderer = ref<Render | null>(null);
const isRunning = ref(false);

const disk1RotationSpeed = ref(0.02);
const disk2RotationSpeed = ref(0.02);

function startSimulation() {
  Runner.run(runner, engine);
  isRunning.value = true;
}
function stopSimulation() {
  Runner.stop(runner);
  isRunning.value = false;
}

onMounted(() => {
  renderer.value = Render.create({
    element: document.getElementById('matter-js-container') as HTMLElement,
    engine: engine,
    options: {
      width: 800,
      height: 600,
      pixelRatio: 1,
      background: '#1d1d1d',
      wireframeBackground: '#222',
      wireframes: true,
      showPositions: true,
      showAngleIndicator: true,
      showDebug: true,
    }
  });
  Render.run(renderer.value);

  // create disks
  const disk1 = Bodies.circle(100, 500, 40, {
    isStatic: false,
    density: 1000
  });
  Body.rotate(disk1, -Math.PI / 4);
  const axle1 = Constraint.create({
    pointA: { x: 100, y: 500 },
    bodyB: disk1,
    stiffness: 1
  });
  const disk2 = Bodies.circle(700, 500, 40, {
    isStatic: false,
    density: 1000
  });
  Body.rotate(disk2, -3 * Math.PI / 4);
  const axle2 = Constraint.create({
    pointA: { x: 700, y: 500 },
    bodyB: disk2,
    stiffness: 1
  });
  Composite.add(engine.world, [disk1, disk2, axle1, axle2]);

  // create stick to disk1
  const stick1 = Bodies.rectangle(270, 330, 400, 5, {
    isStatic: false,
    density: 0.0001
  });
  const stick2 = Bodies.rectangle(530, 330, 400, 5, {
    isStatic: false,
    density: 0.0001
  });
  // attach both sticks together at the ends
  const stickConstraint = Constraint.create({
    bodyA: stick1,
    pointA: { x: 200, y: 0 },
    bodyB: stick2,
    pointB: { x: -200, y: 0 },
    stiffness: 1,
    length: 0
  });
  Composite.add(engine.world, [stick1, stick2, stickConstraint]);

  // attach each stick to respective disk
  const constraint1 = Constraint.create({
    bodyA: disk1,
    pointA: { x: 28, y: -28 },
    bodyB: stick1,
    pointB: { x: -200, y: 0 },
    stiffness: 1,
    length: 0
  });
  const constraint2 = Constraint.create({
    bodyA: disk2,
    pointA: { x: -28, y: -28 },
    bodyB: stick2,
    pointB: { x: 200, y: 0 },
    stiffness: 1,
    length: 0
  });
  Composite.add(engine.world, [constraint1, constraint2]);

  Events.on(engine, 'beforeUpdate', function () {
    Body.setAngularVelocity(disk1, disk1RotationSpeed.value);
    Body.setAngularVelocity(disk2, disk2RotationSpeed.value);
  });
})

</script>

<template>
  <h1>Index</h1>
  <div>
    <h3>Controls</h3>
    <button @click="stopSimulation" v-if="isRunning" class="stop-button">■ Stop</button>
    <button @click="startSimulation" v-else class="start-button">► Start</button>
  </div>
  <div class="controls">
    <div>
      <h3>Disk 1 Rotation Speed</h3>
      <input type="range" min="-0.4" max="0.4" step="0.001" v-model.number="disk1RotationSpeed" />
      <span>{{ disk1RotationSpeed.toFixed(3) }}</span>
    </div>
    <div>
      <h3>Disk 2 Rotation Speed</h3>
      <input type="range" min="-0.4" max="0.4" step="0.001" v-model.number="disk2RotationSpeed" />
      <span>{{ disk2RotationSpeed.toFixed(3) }}</span>
    </div>
  </div>
  <div id="matter-js-container"></div>
</template>

<style scoped>
.stop-button {
  background-color: #f44336;
}

.start-button {
  background-color: #45a049;
}

#matter-js-container {
  border: 1px solid #ccc;
  margin-top: 1rem;
}

#matter-js-container canvas {
  max-width: 100%;
  height: auto;
}

.controls {
  display: flex;
  margin-top: 1rem;
}

.controls>div {
  border: 1px solid #ccc;
  padding: .5rem 1rem;
}

.controls input {
  margin-right: 1rem;
}

h1 {
  font-size: 2rem;
}
</style>
