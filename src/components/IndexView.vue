<script setup lang="ts">
import { onMounted, ref } from 'vue'
import { Engine, Render, Runner, Bodies, Composite } from 'matter-js'

const engine = Engine.create();
const runner = Runner.create();
const renderer = ref<Render | null>(null);

const isRunning = ref(false);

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

  // create two boxes and a ground
  const boxA = Bodies.rectangle(400, 200, 80, 80);
  const boxB = Bodies.rectangle(450, 50, 80, 80);
  const ground = Bodies.rectangle(400, 610, 810, 60, { isStatic: true });

  // add all of the bodies to the world
  Composite.add(engine.world, [boxA, boxB, ground]);
})

</script>

<template>
  <h1>Index</h1>
  <div>
    <h3>Controls</h3>
    <button @click="stopSimulation" v-if="isRunning" class="stop-button">■ Stop</button>
    <button @click="startSimulation" v-else class="start-button">► Start</button>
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

h1 {
  font-size: 2rem;
}
</style>
