<template>
  <div class="app">
    <h1>Портал информации о воинах</h1>
    <button v-on:click="fetchWarriors">Получить список воинов</button>
    <warrior-form @created="fetchWarriors" />
    <warrior-list :warriors="warriors" />
  </div>
</template>

<script>
import axios from "axios";
import WarriorForm from "@/components/WarriorForm.vue";
import WarriorList from "@/components/WarriorList.vue";

export default {
  components: { WarriorForm, WarriorList },
  data() {
    return {
      warriors: []
    }
  },
  methods: {
    async fetchWarriors() {
      try {
        const response = await axios.get('http://127.0.0.1:8003/war/warriors/professions/')
        console.log(response.data)
        this.warriors = response.data
      } catch (e) {
        alert('Ошибка при загрузке')
      }
    }
  },
  mounted() {
    this.fetchWarriors()   // загружаем список при открытии страницы
  }
}
</script>