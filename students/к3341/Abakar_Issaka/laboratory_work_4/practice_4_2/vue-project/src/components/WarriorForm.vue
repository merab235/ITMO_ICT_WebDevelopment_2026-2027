<template>
  <form @submit.prevent>
    <h2>Создание воина</h2>
    <input v-model="warrior.name" type="text" placeholder="Имя">
    <select v-model="warrior.race">
      <option value="s">student</option>
      <option value="d">developer</option>
      <option value="t">teamlead</option>
    </select>
    <input v-model.number="warrior.level" type="number" placeholder="Уровень">
    <button v-on:click="createWarrior">Создать</button>
  </form>
</template>

<script>
import axios from "axios";

export default {
  name: "WarriorForm",
  data() {
    return {
      warrior: { name: '', race: 's', level: 0 }
    }
  },
  methods: {
    async createWarrior() {
      try {
        await axios.post('http://127.0.0.1:8003/war/warrior/create/', {
          name: this.warrior.name,
          race: this.warrior.race,
          level: this.warrior.level
        })
        this.warrior.name = ''
        this.$emit('created')   // сообщаем родителю: воин создан
      } catch (e) {
        alert('Ошибка при создании')
      }
    }
  }
}
</script>