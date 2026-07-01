<script setup>
import { ref, onMounted } from 'vue'

const isForgiven = ref(false)
const noButton = ref(null)
const noBtnStyle = ref({
  position: 'static'
})

// Function to move the button to a random position on the screen
const moveButton = () => {
  if (isForgiven.value) return;

  const btn = noButton.value;
  if (!btn) return;
  
  // Get viewport dimensions
  const maxWidth = window.innerWidth - btn.offsetWidth - 20;
  const maxHeight = window.innerHeight - btn.offsetHeight - 20;
  
  // Random coordinates
  const newX = Math.max(10, Math.floor(Math.random() * maxWidth));
  const newY = Math.max(10, Math.floor(Math.random() * maxHeight));
  
  noBtnStyle.value = {
    position: 'fixed',
    left: `${newX}px`,
    top: `${newY}px`,
    transition: 'all 0.2s ease-out'
  }
}

const forgive = () => {
  isForgiven.value = true
}
</script>

<template>
  <div class="container">
    <div v-if="!isForgiven" class="content">
      <img src="/3.jpg" alt="Please forgive me" class="hero-image" />
      <h1 class="title">หายงอนเค้านะ 🥺</h1>
      <p class="subtitle">เค้าขอโทษน้า ดีกันนะคะ</p>
      
      <div class="actions">
        <button class="btn btn-yes" @click="forgive">หายงอนแล้ว 💕</button>
        <button 
          ref="noButton" 
          class="btn btn-no" 
          :style="noBtnStyle"
          @mouseover="moveButton"
          @touchstart.prevent="moveButton"
          @click.prevent="moveButton"
        >
          ไม่หายงอน 😤
        </button>
      </div>
    </div>
    
    <div v-else class="content success">
      <img src="/1.jpg" alt="Happy" class="hero-image" />
      <h1 class="title">เย้! ดีใจจังเลย 🥰</h1>
      <p class="subtitle">รักนะคะ จุ๊บๆ ❤️</p>
    </div>
  </div>
</template>

<style>
/* Global resets */
body, html {
  margin: 0;
  padding: 0;
  height: 100%;
}
#app {
  height: 100%;
}
</style>

<style scoped>
.container {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(135deg, #fce4ec 0%, #ffebee 100%);
  padding: 20px;
  font-family: 'Kanit', sans-serif;
  text-align: center;
  overflow: hidden;
  box-sizing: border-box;
}

.content {
  background: rgba(255, 255, 255, 0.9);
  padding: 40px 30px;
  border-radius: 30px;
  box-shadow: 0 15px 35px rgba(255, 182, 193, 0.4), 
              inset 0 0 0 2px rgba(255, 255, 255, 0.5);
  backdrop-filter: blur(10px);
  max-width: 400px;
  width: 100%;
  animation: fadeIn 0.8s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  position: relative;
  z-index: 10;
  box-sizing: border-box;
}

.hero-image {
  width: 100%;
  max-width: 250px;
  height: auto;
  border-radius: 20px;
  margin-bottom: 20px;
  box-shadow: 0 8px 25px rgba(0,0,0,0.15);
  object-fit: cover;
  transition: transform 0.3s;
}
.hero-image:hover {
  transform: scale(1.05);
}

.title {
  color: #d81b60;
  font-size: 2.2rem;
  margin-bottom: 10px;
  font-weight: 700;
  text-shadow: 1px 1px 2px rgba(216, 27, 96, 0.1);
}

.subtitle {
  color: #ad1457;
  font-size: 1.2rem;
  margin-bottom: 30px;
  font-weight: 400;
}

.actions {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 15px;
  position: relative;
  min-height: 120px; /* Leave space for buttons */
}

.btn {
  padding: 15px 30px;
  border: none;
  border-radius: 50px;
  font-size: 1.2rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.25s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  outline: none;
  font-family: inherit;
  width: 100%;
  max-width: 250px;
}

.btn:active {
  transform: scale(0.95) !important;
}

.btn-yes {
  background: linear-gradient(135deg, #ff758c 0%, #ff7eb3 100%);
  color: white;
  box-shadow: 0 6px 20px rgba(255, 117, 140, 0.4);
  z-index: 20;
}

.btn-yes:hover {
  box-shadow: 0 8px 25px rgba(255, 117, 140, 0.6);
  transform: translateY(-3px);
}

.btn-no {
  background-color: #f5f5f5;
  color: #757575;
  box-shadow: 0 4px 15px rgba(0,0,0,0.05);
  z-index: 50;
  border: 1px solid #e0e0e0;
}

.success {
  animation: popIn 0.8s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(30px) scale(0.9); }
  to { opacity: 1; transform: translateY(0) scale(1); }
}

@keyframes popIn {
  from { opacity: 0; transform: scale(0.5) rotate(-5deg); }
  to { opacity: 1; transform: scale(1) rotate(0); }
}
</style>
