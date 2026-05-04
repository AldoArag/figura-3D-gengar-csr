<template>
  <div class="app-container">
    <!-- El fondo siempre presente -->
    <Background />

    <main class="content">
      <div class="glass-panel">
        <header class="header-section">
          <h1 class="glow-text">SISTEMA DE VISUALIZACIÓN 3D</h1>
          <p class="status-text">
            STATUS: <span>{{ mostrar3D ? 'RENDERIZANDO GENGAR.STL' : 'SISTEMA EN ESPERA' }}</span>
          </p>
        </header>

        <section class="body-section">
          <div v-if="!mostrar3D" class="initial-view">
            <h2 class="sub-title">Explorador de Modelos 3D</h2>
            <button class="btn-cyber" @click="mostrar3D = true">
              EJECUTAR CARGA 3D
            </button>
          </div>

          <div v-else class="viewer-view">
            <div class="canvas-container">
              <LazyVisor3D />
            </div>
            <p class="success-msg">Gengar cargado con éxito</p>
          </div>
        </section>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue'
const mostrar3D = ref(false)
</script>

<style>
/* Reset básico y estilos globales */
body {
  margin: 0;
  background: #0a0a1a;
  color: #e2e8f0;
  font-family: 'Inter', sans-serif;
}

.app-container {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
}

.glass-panel {
  background: rgba(15, 23, 42, 0.7);
  backdrop-filter: blur(15px);
  border: 1px solid rgba(129, 140, 248, 0.2);
  border-radius: 20px;
  padding: 3rem;
  width: 90%;
  max-width: 1000px;
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.5);
}

.glow-text {
  font-size: 1.8rem;
  letter-spacing: 5px;
  color: #818cf8;
  text-shadow: 0 0 15px rgba(129, 140, 248, 0.5);
  margin-bottom: 0;
}

.status-text {
  font-size: 0.8rem;
  opacity: 0.7;
  letter-spacing: 2px;
}

.status-text span {
  color: #c084fc;
}

.body-section {
  margin-top: 2.5rem;
}

.btn-cyber {
  background: transparent;
  border: 2px solid #818cf8;
  color: #818cf8;
  padding: 1rem 2rem;
  font-weight: bold;
  letter-spacing: 2px;
  cursor: pointer;
  transition: all 0.3s ease;
  margin-top: 1rem;
}

.btn-cyber:hover {
  background: #818cf8;
  color: #0a0a1a;
  box-shadow: 0 0 30px rgba(129, 140, 248, 0.6);
}

.canvas-container {
  background: rgba(0, 0, 0, 0.4);
  border-radius: 15px;
  height: 450px;
  overflow: hidden;
  border: 1px solid rgba(255, 255, 255, 0.05);
}

.success-msg {
  color: #c084fc;
  font-size: 0.9rem;
  margin-top: 1rem;
  font-style: italic;
}
</style>