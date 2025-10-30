<template>
  <div class="container mt-5">
    <h1>Conversor de Temperatura</h1>

    <label for="celsius">Ingrese Temperatura °C</label>
    <input id="celsius" type="number" class="form-control w-25" v-model.number="celsius" />

  <p>
  Conv Temperature °F:
  <span :style="{ color: colorTexto }">{{ fahrenheit }}</span>
</p>
<p>
  Conv Temperature K:
  <span :style="{ color: colorTexto }">{{ kelvin }}</span>
</p>


    <p>Respuestas: 1: c - 2: c - 3: a</p>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      celsius: 0
    }
  },
  computed: {
    fahrenheit() {
      return (this.celsius * 9) / 5 + 32
    },
    kelvin() {
      return this.celsius + 273.15
    },
    colorTexto() {
      if (this.celsius <= 0) return 'blue'
      if (this.celsius > 0 && this.celsius < 15) return 'magenta'
      return 'red'
    }
  }
}
</script>

<style scoped>
body {
  font-family: Arial, sans-serif;
}
</style>
