<script setup>
import TaskItem from './components/TaskItem.vue'

const tasks = [
  {
    id: 1,
    title: 'Купить продукты',
    text: 'Молоко, хлеб, яйца, бананы'
  },
  {
    id: 2,
    title: 'Сделать домашку',
    text: 'Закончить урок по Vue и сдать до завтра'
  },
  {
    id: 3,
    title: 'Позвонить маме',
    text: 'Узнать, как у неё дела и пригласить на обед'
  }
]
</script>

<template>
  <div class="app">
    <h1>Список дел</h1>
    <div class="tasks">
      <TaskItem
        v-for="task in tasks"
        :key="task.id"
        :task="task"
      />
    </div>
  </div>
</template>

<style scoped>
.app {
  padding: 20px;
  font-family: Arial, sans-serif;
}
.tasks {
  margin-top: 20px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}
</style>