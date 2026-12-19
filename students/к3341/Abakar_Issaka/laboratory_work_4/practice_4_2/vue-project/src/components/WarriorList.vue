<template>
  <div class="warrior" v-for="warrior in warriors" :key="warrior.id">
    <div><strong>Имя:</strong> {{ warrior.name }}</div>
    <div><strong>Раса:</strong> {{ warrior.race }}</div>
    <div><strong>Уровень:</strong> {{ warrior.level }}</div>
    <div><strong>Профессия:</strong> {{ warrior.profession ? warrior.profession.title : '—' }}</div>
    <hr>
  </div>
</template>

<script>
export default {
  name: "WarriorList",
  props: {
    warriors: {
      type: Array,
      required: true
    }
  }
}
</script>