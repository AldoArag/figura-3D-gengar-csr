<script setup>
import { onMounted, onBeforeUnmount, ref } from 'vue'
import * as THREE from 'three'
// Importamos el cargador específico para archivos STL
import { STLLoader } from 'three/examples/jsm/loaders/STLLoader.js'
// Importamos los controles para poder rotar el objeto con el mouse
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'

// Referencia al div donde inyectaremos el Canvas 3D
const contenedor3D = ref(null)

let escena, camara, renderizador, controles, animacionId

onMounted(() => {
  // 1. CREAR LA ESCENA
  escena = new THREE.Scene()
  escena.background = new THREE.Color(0xf4f4f9) 

  // 2. CREAR LA CÁMARA
  camara = new THREE.PerspectiveCamera(
    75, 
    contenedor3D.value.clientWidth / contenedor3D.value.clientHeight, 
    0.1, 
    5000 // Aumentamos el plano lejano para que no se corte al alejarte
  )
  // AJUSTE: Posicionamos la cámara mucho más lejos (400) para ver el modelo completo
  camara.position.set(0, 100, 400) 

  // 3. CREAR EL RENDERIZADOR
  renderizador = new THREE.WebGLRenderer({ antialias: true })
  renderizador.setSize(contenedor3D.value.clientWidth, contenedor3D.value.clientHeight)
  contenedor3D.value.appendChild(renderizador.domElement)

  // 4. AGREGAR LUCES
  const luzAmbiental = new THREE.AmbientLight(0xffffff, 1) 
  escena.add(luzAmbiental)
  
  const luzDireccional = new THREE.DirectionalLight(0xffffff, 2)
  luzDireccional.position.set(100, 100, 100)
  escena.add(luzDireccional)

  // 5. CARGAR EL MODELO STL
  const cargador = new STLLoader()
  cargador.load('/gengar.stl', (geometria) => {
    
    geometria.center() 

    const material = new THREE.MeshStandardMaterial({ 
      color: 0x7b5aa6, 
      metalness: 0.3, 
      roughness: 0.4 
    })

    const modelo = new THREE.Mesh(geometria, material)
    
    // CAMBIO CRÍTICO: Reducimos el tamaño drásticamente a 0.05
    // Esto corrige el problema de la imagen image_8a1a55.png
    modelo.scale.set(0.05, 0.05, 0.05) 
    
    // Rotamos el modelo para que quede de pie
    modelo.rotation.x = -Math.PI / 2
    
    escena.add(modelo)
  })

  // 6. CONTROLES DEL MOUSE
  controles = new OrbitControls(camara, renderizador.domElement)
  controles.enableDamping = true 

  // 7. BUCLE DE ANIMACIÓN
  const animar = () => {
    animacionId = requestAnimationFrame(animar)
    controles.update() 
    renderizador.render(escena, camara)
  }
  
  animar()
})

onBeforeUnmount(() => {
  cancelAnimationFrame(animacionId)
  if (renderizador) renderizador.dispose()
})
</script>

<template>
  <div class="contenedor-visor">
    <div ref="contenedor3D" class="canvas-3d"></div>
  </div>
</template>

<style scoped>
.contenedor-visor {
  width: 100%;
  display: flex;
  justify-content: center;
  padding: 2rem 0;
}
.canvas-3d {
  width: 800px;
  height: 500px;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 10px 20px rgba(0,0,0,0.2);
  background-color: #f4f4f9; /* Mismo color que la escena para que no parpadee al cargar */
}
</style>