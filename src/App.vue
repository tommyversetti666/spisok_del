<script setup>
import { ref } from 'vue'

const newTask = ref('')
const tasks = ref([
  { id: 1, text: 'Изучить синтаксис Vue 3', completed: true },
  { id: 2, text: 'Сделать красивый To-Do List', completed: false },
  { id: 3, text: 'Запушить проект на GitHub', completed: false },
  { id: 4, text: 'Показать друзьям!', completed: false }
])

const addTask = () => {
  if (newTask.value.trim() === '') return

  tasks.value.push({
    id: Date.now(),
    text: newTask.value,
    completed: false
  })
  newTask.value = ''
}

const removeTask = (id) => {
  tasks.value = tasks.value.filter(task => task.id !== id)
}
</script>

<template>
  <div class="page-wrapper">
    <div class="todo-app">
      <header>
        <h1>Мои Дела</h1>
        <p class="subtitle">Управляй своим временем эффективно</p>
      </header>

      <div class="input-group">
        <input
            v-model="newTask"
            @keyup.enter="addTask"
            type="text"
            placeholder="Например: Купить молоко..."
        />
        <button class="add-btn" @click="addTask">
          <span class="plus-icon">+</span> Добавить
        </button>
      </div>

      <ul class="task-list">
        <li
            v-for="task in tasks"
            :key="task.id"
            :class="{ completed: task.completed }"
        >
          <label class="task-item-label">
            <input type="checkbox" v-model="task.completed" />
            <span class="checkmark"></span>
            <span class="task-text">{{ task.text }}</span>
          </label>
          <button class="delete-btn" @click="removeTask(task.id)" title="Удалить задачу">
            ✖
          </button>
        </li>
      </ul>

      <footer v-if="tasks.length > 0">
        Задач всего: {{ tasks.length }} | Выполнено: {{ tasks.filter(t => t.completed).length }}
      </footer>
    </div>
  </div>
</template>

<style>
body, html {
  margin: 0;
  padding: 0;
  height: 100%;
  font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
  background-color: #f0f4f8;
  color: #2d3748;
}
</style>

<style scoped>
.page-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}

.todo-app {
  background-color: #ffffff;
  width: 100%;
  max-width: 500px;
  padding: 30px;
  border-radius: 16px;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.05);
}

header {
  text-align: center;
  margin-bottom: 25px;
}

h1 {
  margin: 0;
  font-size: 2.5rem;
  color: #2c3e50;
  font-weight: 700;
}

.subtitle {
  margin: 5px 0 0;
  color: #718096;
  font-size: 1rem;
}

.input-group {
  display: flex;
  gap: 12px;
  margin-bottom: 30px;
}

input[type="text"] {
  flex: 1;
  padding: 14px 18px;
  font-size: 1rem;
  border: 2px solid #e2e8f0;
  border-radius: 10px;
  background-color: #f7fafc;
  transition: all 0.2s;
  color: #1a202c;
}

input[type="text"]:focus {
  outline: none;
  border-color: #4fd1c5;
  background-color: #fff;
  box-shadow: 0 0 0 3px rgba(79, 209, 197, 0.15);
}

.add-btn {
  padding: 0 20px;
  background-color: #4fd1c5;
  color: white;
  border: none;
  border-radius: 10px;
  font-weight: 600;
  font-size: 1rem;
  cursor: pointer;
  transition: background-color 0.2s, transform 0.1s;
  display: flex;
  align-items: center;
  gap: 6px;
}

.add-btn:hover {
  background-color: #38b2ac;
}

.add-btn:active {
  transform: scale(0.97);
}

.plus-icon {
  font-size: 1.3rem;
  font-weight: 400;
}

.task-list {
  list-style-type: none;
  padding: 0;
  margin: 0;
}

.task-list li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px;
  background-color: #fff;
  margin-bottom: 12px;
  border-radius: 10px;
  border: 1px solid #f0f0f0;
  transition: transform 0.2s, box-shadow 0.2s;
}

.task-list li:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.03);
}

.task-item-label {
  display: flex;
  align-items: center;
  cursor: pointer;
  width: 100%;
}

.task-text {
  font-size: 1.1rem;
  color: #4a5568;
  transition: color 0.2s;
}

.task-item-label input {
  opacity: 0;
  cursor: pointer;
  height: 0;
  width: 0;
  margin: 0;
}

.checkmark {
  height: 22px;
  width: 22px;
  background-color: #edf2f7;
  border: 2px solid #e2e8f0;
  border-radius: 6px;
  margin-right: 15px;
  display: inline-block;
  position: relative;
  transition: all 0.2s;
}

.task-item-label:hover input ~ .checkmark {
  border-color: #cbd5e0;
}

.task-item-label input:checked ~ .checkmark {
  background-color: #4fd1c5;
  border-color: #4fd1c5;
}

.checkmark:after {
  content: "";
  position: absolute;
  display: none;
  left: 7px;
  top: 3px;
  width: 5px;
  height: 10px;
  border: solid white;
  border-width: 0 2.5px 2.5px 0;
  transform: rotate(45deg);
}

.task-item-label input:checked ~ .checkmark:after {
  display: block;
}

.task-list li.completed {
  background-color: #fafafa;
  border-color: #f0f0f0;
}

.task-list li.completed .task-text {
  text-decoration: line-through;
  color: #a0aec0;
}

.delete-btn {
  background: none;
  border: none;
  color: #fc8181;
  font-size: 1.2rem;
  cursor: pointer;
  padding: 5px 10px;
  border-radius: 6px;
  transition: all 0.2s;
  opacity: 0.5;
}

.task-list li:hover .delete-btn {
  opacity: 1;
}

.delete-btn:hover {
  background-color: #fff5f5;
  color: #e53e3e;
}

footer {
  margin-top: 30px;
  padding-top: 15px;
  border-top: 1px solid #eee;
  text-align: center;
  font-size: 0.9rem;
  color: #a0aec0;
}
</style>