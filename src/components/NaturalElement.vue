<template>
  <div 
    class="element-wrapper"
    :style="wrapperStyle"
  >
    <div class="sway-container" :style="{ animationDuration: `${config.swingDuration}s` }">
      <!-- 草 -->
      <svg v-if="type === 'grass'" width="14" height="32" viewBox="0 0 20 50" fill="none">
        <path d="M10 50C10 50 2 35 2 20C2 5 10 0 10 0C10 0 18 5 18 20C18 35 10 50 10 50Z" :fill="config.mainColor" />
      </svg>

      <!-- 花 -->
      <div v-else-if="type === 'flower'" class="flower-box">
        <div class="petals-relative">
          <div 
            v-for="i in config.petalCount" 
            :key="i"
            class="petal"
            :style="{ 
              transform: `translateX(-50%) translateY(-100%) rotate(${(360 / config.petalCount) * i}deg)`,
              backgroundColor: config.mainColor 
            }"
          />
          <div class="flower-center" />
        </div>
        <div class="stem" />
      </div>

      <!-- 蘑菇 -->
      <div v-else-if="type === 'mushroom'" class="mushroom-box">
        <div class="mushroom-cap" :style="{ backgroundColor: config.mainColor }">
          <div class="mushroom-spot" />
        </div>
        <div class="mushroom-stem" />
        <div class="mushroom-base" />
      </div>

      <!-- 藤蔓 -->
      <div v-else-if="type === 'vine'" class="vine-box">
        <div class="vine-stem" />
        <div class="vine-leaf" />
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue';

const props = defineProps({
  active: Boolean,
  index: Number,
  total: Number,
  type: String
});

// 使用这种方式代替 React 的 useMemo
const config = computed(() => {
  const grassColors = ['#22C55E', '#4ADE80', '#166534', '#86EFAC', '#15803d'];
  const flowerColors = ['#FB7185', '#F472B6', '#C084FC', '#FBBF24', '#38BDF8', '#FF7F50'];
  const mushroomColors = ['#EF4444', '#F97316', '#8B5CF6'];
  
  let selectedColor = '#000';
  if (props.type === 'flower') selectedColor = flowerColors[Math.floor(Math.random() * flowerColors.length)];
  else if (props.type === 'mushroom') selectedColor = mushroomColors[Math.floor(Math.random() * mushroomColors.length)];
  else selectedColor = grassColors[Math.floor(Math.random() * grassColors.length)];

  const variant = Math.floor(Math.random() * 3);
  
  return {
    scale: 0.5 + Math.random() * 0.4,
    swingDuration: 3 + Math.random() * 2,
    initialRotate: (Math.random() - 0.5) * 40,
    delay: props.index * 0.04,
    mainColor: selectedColor,
    petalCount: variant === 0 ? 4 : (variant === 1 ? 6 : 8)
  };
});

const wrapperStyle = computed(() => ({
  left: `${(props.index / props.total) * 100}%`,
  bottom: '-1px',
  transform: `scale(${props.active ? config.value.scale : 0}) translateY(${props.active ? 0 : '30px'}) rotate(${config.value.initialRotate}deg)`,
  opacity: props.active ? 1 : 0,
  transitionDelay: `${props.active ? config.value.delay : 0}s`,
  transformOrigin: 'bottom center'
}));
</script>

<style scoped>
.element-wrapper {
  position: absolute;
  transition: all 0.7s cubic-bezier(0.34, 1.56, 0.64, 1);
  pointer-events: none;
  z-index: 60;
}

.sway-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  animation: natural-sway ease-in-out infinite;
  transform-origin: bottom center;
}

/* 花的样式 */
.flower-box { display: flex; flex-direction: column; align-items: center; }
.petals-relative { position: relative; }
.petal { position: absolute; top: 50%; left: 50%; width: 12px; height: 16px; border-radius: 9999px; opacity: 0.9; origin-bottom: center; }
.flower-center { width: 12px; height: 12px; background: #fcd34d; border-radius: 9999px; position: relative; z-index: 10; box-shadow: inset 0 1px 2px rgba(0,0,0,0.1); }
.stem { width: 2px; height: 16px; background: rgba(22, 163, 74, 0.6); border-radius: 9999px; }

/* 蘑菇样式 */
.mushroom-box { display: flex; flex-direction: column; align-items: center; }
.mushroom-cap { width: 24px; height: 16px; border-top-left-radius: 9999px; border-top-right-radius: 9999px; position: relative; }
.mushroom-spot { position: absolute; top: 4px; left: 6px; width: 4px; height: 4px; background: rgba(255,255,255,0.4); border-radius: 9999px; }
.mushroom-stem { width: 8px; height: 16px; background: #F5F5DC; margin-top: -1px; }
.mushroom-base { width: 12px; height: 4px; background: #E8E8CC; border-radius: 9999px; margin-top: -8px; }

/* 藤蔓样式 */
.vine-box { color: #15803d; position: relative; width: 16px; height: 32px; display: flex; flex-direction: column; align-items: center; }
.vine-stem { width: 2px; height: 24px; background: currentColor; opacity: 0.4; }
.vine-leaf { width: 8px; height: 8px; background: currentColor; border-radius: 9999px; }

@keyframes natural-sway {
  0%, 100% { transform: rotate(-4deg) translateX(-0.5px); }
  50% { transform: rotate(4deg) translateX(0.5px); }
}
</style>