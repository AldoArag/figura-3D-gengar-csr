<template>
  <div class="matrix-bg">
    <div v-for="n in 40" :key="n" class="column" :style="columnStyle()">
      <div class="char-stack">
        <span v-for="(char, i) in 25" :key="i" class="matrix-char">
          {{ getRandomChar() }}
        </span>
      </div>
    </div>
    <div class="vignette"></div>
  </div>
</template>

<script setup>
const kana = ["ア","イ","ウ","エ","オ","カ","キ","ク","ケ","コ","サ","シ","ス","セ","ソ","タ","チ","ツ","テ","ト","ナ","ニ","ヌ","ネ","ノ"]

const getRandomChar = () => kana[Math.floor(Math.random() * kana.length)]

const columnStyle = () => {
  const duration = Math.random() * 10 + 8
  const delay = Math.random() * -20
  const left = Math.random() * 100
  return {
    left: `${left}%`,
    animationDuration: `${duration}s`,
    animationDelay: `${delay}s`,
    fontSize: `${Math.random() * 0.5 + 1}rem`
  }
}
</script>

<style scoped>
.matrix-bg {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background: #0a0a1a;
  overflow: hidden;
  z-index: -1;
}

.column {
  position: absolute;
  top: -100%;
  color: #818cf8; /* Color índigo/púrpura */
  font-family: monospace;
  writing-mode: vertical-rl;
  text-orientation: upright;
  animation: fall linear infinite;
  opacity: 0.6;
}

.char-stack {
  display: flex;
  flex-direction: column;
}

/* Efecto de degradado en la cola de la lluvia */
.matrix-char {
  display: inline-block;
  mask-image: linear-gradient(to bottom, transparent, black);
}

/* El último carácter brilla */
.matrix-char:last-child {
  color: #fff;
  text-shadow: 0 0 10px #818cf8, 0 0 20px #818cf8;
}

.vignette {
  position: absolute;
  inset: 0;
  background: radial-gradient(circle, transparent 40%, #0a0a1a 110%);
}

@keyframes fall {
  0% { transform: translateY(-20%); }
  100% { transform: translateY(150vh); }
}
</style>