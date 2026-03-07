<template>
  <div id="app">
    <div class="header">
      <h1>Conversor de Moedas</h1>
      <p>Conversor de Moedas by Pedro</p>
    </div>
    <div class="container">
      <div class="linha">
        <Conversor moeda-a="USD" moeda-b="BRL" />
        <Conversor moeda-a="BRL" moeda-b="USD" />
      </div>
      <div class="linha">
        <Conversor moeda-a="EUR" moeda-b="BRL" />
        <Conversor moeda-a="BRL" moeda-b="EUR" />
      </div>
      <div class="linha">
        <Conversor moeda-a="GBP" moeda-b="BRL" />
        <Conversor moeda-a="BRL" moeda-b="GBP" />
      </div>
    </div>
  </div>
</template>

<script>
import Conversor from './components/conversor.vue'

export default {
  name: 'App',
  components: {
    Conversor
  }
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;600;700&display=swap');

body {
  margin: 0;
  padding: 0;
  background: linear-gradient(135deg, #0f2027, #203a43, #2c5364);
  background-size: 400% 400%;
  animation: gradientBG 15s ease infinite;
  color: #fff;
  min-height: 100vh;
  font-family: 'Outfit', sans-serif;
}

@keyframes gradientBG {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

#app {
  max-width: 1000px;
  margin: 0 auto;
  padding: 60px 20px;
}

.header {
  text-align: center;
  margin-bottom: 60px;
}

.header h1 {
  font-size: 3.5rem;
  font-weight: 700;
  margin: 0;
  background: linear-gradient(to right, #00f2fe, #4facfe);
  background-clip: text;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  display: inline-block;
  text-shadow: 0 4px 10px rgba(79, 172, 254, 0.3);
}

.header p {
  font-weight: 300;
  font-size: 1.2rem;
  opacity: 0.8;
  margin-top: 10px;
  letter-spacing: 1px;
}

.container {
  display: flex;
  flex-direction: column;
  gap: 40px;
}

.linha {
  display: flex;
  justify-content: center;
  gap: 40px;
  flex-wrap: wrap;
}
</style>
