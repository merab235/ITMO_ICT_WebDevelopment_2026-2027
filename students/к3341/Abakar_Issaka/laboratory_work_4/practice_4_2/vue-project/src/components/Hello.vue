<template>
  <div>
    <h1>Привет, это твой первый компонент</h1>

    <p>Счётчик: {{ count }}</p>
    <button v-on:click="increment">Нажми меня</button>
  </div>
</template>

<script>
export default {
  name: "Hello",
  data() {
    return {
      count: 0
    }
  },
  methods: {
    increment() {
      this.count = this.count + 1
    }
  }
}
</script>

<style scoped>
h1 {
  color: #42b883;
}
</style>