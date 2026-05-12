<template>
  <div 
    v-if="isVisible"
    class="slime-wrapper"
    :style="wrapperStyle"
    @click="handleSlimeClick"
  >
    <div :class="stateClasses">
      <div class="relative">
        <!-- 气泡 -->
        <div v-if="state === 'sleeping'" class="zzz-text">Zzz...</div>

        <!-- 史莱姆身体 -->
        <div class="slime-body">
          <div class="eyes-container">
            <template v-if="state === 'sleeping'">
              <div class="eye-sleep" />
              <div class="eye-sleep" />
            </template>
            <template v-else>
              <div class="eye-normal animate-blink" />
              <div class="eye-normal animate-blink" />
            </template>
          </div>
          <div class="body-highlight" />
        </div>

        <!-- 影子 -->
        <div class="slime-shadow" :class="{ 'jumping-shadow': state === 'jumping' }" />
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onUnmounted, watch } from 'vue';

const props = defineProps({
  isVisible: Boolean
});

const pos = ref({ x: 20 });
const state = ref('spawning'); // spawning, idle, jumping, sleeping
const jumpCount = ref(0);
let timer = null;
let behaviorTimeout = null;

const stateClasses = computed(() => ({
  'animate-slime-spawn': state.value === 'spawning',
  'animate-slime-jump': state.value === 'jumping',
  'animate-slime-sleep': state.value === 'sleeping'
}));

const wrapperStyle = computed(() => ({
  left: `${pos.value.x}%`,
  bottom: '-1px',
  transition: state.value === 'jumping' 
    ? 'left 0.8s cubic-bezier(0.25, 0.46, 0.45, 0.94)' 
    : 'left 0.1s ease-out',
  transformOrigin: 'bottom center',
  pointerEvents: 'auto',
  position: 'absolute'
}));

const startRandomBehavior = () => {
  if (timer) clearTimeout(timer);

  const runBehavior = () => {
    jumpCount.value++;
    const sleepProbability = jumpCount.value >= 7 ? 1 : (jumpCount.value * 0.12);
    const shouldSleep = Math.random() < sleepProbability;

    if (shouldSleep) {
      state.value = 'sleeping';
      if (timer) clearTimeout(timer);
      behaviorTimeout = setTimeout(() => {
        state.value = 'idle';
        jumpCount.value = 0;
        startRandomBehavior();
      }, 5000);
    } else {
      state.value = 'jumping';
      const direction = Math.random() > 0.5 ? 1 : -1;
      const distance = 12 + Math.random() * 8;
      
      let nextX = pos.value.x + direction * distance;
      if (nextX < 10) nextX = 15;
      if (nextX > 90) nextX = 85;
      pos.value.x = nextX;

      behaviorTimeout = setTimeout(() => {
        state.value = 'idle';
      }, 800);

      const nextDelay = 1300 + Math.random() * 1200;
      timer = setTimeout(runBehavior, nextDelay);
    }
  };
  timer = setTimeout(runBehavior, 1000);
};

const handleSlimeClick = (e) => {
  e.stopPropagation();
  clearTimeout(timer);
  clearTimeout(behaviorTimeout);
  state.value = 'jumping';
  jumpCount.value = 0;
  pos.value.x += (pos.value.x > 50 ? -15 : 15);
  setTimeout(() => {
    state.value = 'idle';
    startRandomBehavior();
  }, 800);
};

watch(() => props.isVisible, (newVal) => {
  if (newVal) {
    setTimeout(() => {
      state.value = 'idle';
      startRandomBehavior();
    }, 1000);
  }
});

onUnmounted(() => {
  clearTimeout(timer);
  clearTimeout(behaviorTimeout);
});
</script>

<style scoped>
.slime-wrapper { z-index: 60; cursor: pointer; }
.slime-body {
  width: 20px; height: 16px; background: rgba(52, 211, 153, 0.9);
  border-radius: 100% 100% 40% 40%; position: relative;
  border-bottom: 1px solid rgba(16, 185, 129, 0.3);
  box-shadow: inset 0 -2px 3px rgba(0,0,0,0.1);
  transition: background 0.5s;
}
.slime-body:hover { background: #6ee7b7; }
.eyes-container { position: absolute; top: 4px; left: 0; right: 0; display: flex; justify-content: center; gap: 6px; }
.eye-normal { width: 2px; height: 2px; background: #064e3b; border-radius: 50%; }
.eye-sleep { width: 6px; height: 1.5px; background: rgba(6, 78, 59, 0.6); margin-top: 6px; border-radius: 1px; }
.body-highlight { position: absolute; top: 2px; left: 8px; width: 4px; height: 2px; background: rgba(255,255,255,0.4); border-radius: 2px; }
.zzz-text { position: absolute; top: -28px; left: 16px; font-size: 11px; font-weight: bold; color: #10b981; animation: zzz 2.5s infinite; opacity: 0; }
.slime-shadow { width: 14px; height: 2px; background: rgba(6, 78, 59, 0.1); border-radius: 50%; filter: blur(1px); margin: 1px auto 0; }

@keyframes slime-spawn {
  0% { transform: translateY(20px) scale(0.5, 1.5); opacity: 0; }
  60% { transform: translateY(-5px) scale(1.2, 0.8); opacity: 1; }
  100% { transform: translateY(0) scale(1, 1); }
}
@keyframes slime-jump {
  0% { transform: translateY(0) scale(1, 1); }
  15% { transform: translateY(0) scale(1.4, 0.6); }
  45% { transform: translateY(-18px) scale(0.8, 1.3); }
  75% { transform: translateY(0) scale(1.1, 0.9); }
  85% { transform: translateY(0) scale(1.2, 0.8); }
  100% { transform: translateY(0) scale(1, 1); }
}
@keyframes slime-sleep {
  0%, 100% { transform: scale(1.05, 0.9); }
  50% { transform: scale(1.1, 0.8); }
}
@keyframes zzz {
  0% { transform: translate(0, 0) scale(0.5); opacity: 0; }
  30% { opacity: 1; }
  100% { transform: translate(8px, -20px) scale(1.3); opacity: 0; }
}
@keyframes blink {
  0%, 90%, 100% { transform: scaleY(1); }
  95% { transform: scaleY(0.1); }
}
@keyframes shadow-anim {
  0% { transform: scale(1); opacity: 0.8; }
  45% { transform: scale(0.4); opacity: 0.1; }
  100% { transform: scale(1); opacity: 0.8; }
}

.animate-slime-spawn { animation: slime-spawn 0.8s forwards; }
.animate-slime-jump { animation: slime-jump 0.8s cubic-bezier(0.4, 0, 0.2, 1) forwards; }
.animate-slime-sleep { animation: slime-sleep 2.5s ease-in-out infinite; }
.animate-blink { animation: blink 4s infinite; }
.jumping-shadow { animation: shadow-anim 0.8s forwards; }
</style>