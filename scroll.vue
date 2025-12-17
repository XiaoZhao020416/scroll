<template>
  <div class="container">
    <div class="viewport">
      <div class="reel" :style="{ transform: `translateY(${translateY}px)` }">
        <img v-for="(src, idx) in renderList" :key="idx" class="star-img" :src="src" draggable="false" alt="" />
      </div>
    </div>

    <img class="bottom-btn-inside" :src="btn" @click="startRoll" alt=""/>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from "vue";
import img1 from './temp/1.png'
import img2 from './temp/2.png'
import img3 from './temp/3.png'
import img4 from './temp/4.png'
import btn from './temp/btn.png'

const baseList = [img1, img2, img3, img4]
const starMax = 4;
const imgHeight = 300;
const domLoops = 6;
const rollLoops = 3;

const translateY = ref(0);
const currentIndex = ref(-1);
const rolling = ref(false);

const renderList = computed(() =>
    Array.from({ length: domLoops }).flatMap(() => baseList)
);

const totalHeight = starMax * imgHeight;
const safeBase = totalHeight * 2;

function calcTargetY(index, extraLoops = 0) {
  return -(safeBase + (extraLoops * starMax + index) * imgHeight);
}

onMounted(() => {
  translateY.value = calcTargetY(0);

  requestAnimationFrame(() => startRoll(true));
});

function startRoll(isInit = false) {
  if (rolling.value) return;
  rolling.value = true;

  const toIndex = (currentIndex.value + 1) % starMax;

  const startY = translateY.value;
  const targetY = calcTargetY(toIndex, rollLoops);

  const duration = isInit ? 2200 : 2600;
  const startTime = performance.now();

  function animate(now) {
    const t = Math.min((now - startTime) / duration, 1);
    const eased = easeOutQuint(t);

    translateY.value = startY + (targetY - startY) * eased;

    if (t < 1) {
      requestAnimationFrame(animate);
    } else {
      currentIndex.value = toIndex;

      smoothShake(calcTargetY(toIndex), () => {
        translateY.value = calcTargetY(toIndex);
        rolling.value = false;
      });
    }
  }

  requestAnimationFrame(animate);
}

function smoothShake(baseY, done) {
  const amplitude = 12;
  const damping = 5;
  const frequency = 25;
  const duration = 600;

  const start = performance.now();

  function animate(now) {
    const t = (now - start) / 1000;

    if (t > duration / 1000) {
      translateY.value = baseY;
      done();
      return;
    }

    const offset =
        amplitude *
        Math.exp(-damping * t) *
        Math.sin(frequency * t);

    translateY.value = baseY + offset;
    requestAnimationFrame(animate);
  }

  requestAnimationFrame(animate);
}

function easeOutQuint(t) {
  return 1 - Math.pow(1 - t, 5);
}
</script>

<style scoped>
.container {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.viewport {
  width: 300px;
  height: 300px;
  overflow: hidden;
  position: relative;
  border: 1px solid grey
}

.reel {
  position: absolute;
  top: 0;
  left: 0;
  will-change: transform;
}

.star-img {
  width: 300px;
  height: 300px;
  display: block;
}

.bottom-btn-inside {
  margin-top: 20px;
  width: 140px;
  height: 80px;
  cursor: pointer;
}
</style>

