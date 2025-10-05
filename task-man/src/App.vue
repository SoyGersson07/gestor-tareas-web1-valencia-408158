<template>
  <div class="container">
    <h1>GESTOR DE TAREAS</h1>
    <input v-model="newTask" placeholder="Escribe la tarea a agregar" @keyup.enter="addTask" 
    />
  
    <button @click="addTask">Agregar tarea</button>

    <hr />
    <div v-if="hasTasks()" class="columnas">

      <div class="columna todo">
        <h2>To Do</h2>
        <ul>
          <li v-for="(task, index) in tasks.todo" :key="index">
          {{index + 1}}. {{ task }}
          <button @click="moveTask('todo', 'doing', index)">🔜</button>
          </li>
        </ul>
      </div>
      <div class="columna doing">
        <h2>Doing</h2>
        <ul>
          <li v-for="(task, index) in tasks.doing" :key="index">
          {{index + 1}}. {{ task }}
          <button @click="moveTask('doing', 'done', index)">🔜</button>
          </li>
        </ul>
      </div>
      <div class="columna done">
        <h2>Done</h2>
        <ul>
          <li v-for="(task, index) in tasks.done" :key="index">
          {{index + 1}}. {{ task }}
          </li>
        </ul>
      </div>    
    </div>
    <div v-else>
      <p>No hay tareas registradas.</p>
    </div>
  </div>
</template>
<script setup>
import {ref } from 'vue';
const newTask = ref('');
const tasks = ref({
  todo: [],
  doing: [],
  done: []
});

const addTask = () => {
  const task = newTask.value.trim();
  if (task !== '') {
    tasks.value.todo.push(task);
    newTask.value = '';
  }
};

const moveTask = (fromList, toList, index) => {
  const task = tasks.value[fromList][index];
  tasks.value[fromList].splice(index, 1);
  tasks.value[toList].push(task);
};

const hasTasks = () => {
  return (
    tasks.value.todo.length +
    tasks.value.doing.length +
    tasks.value.done.length > 0
  );
};
</script>

<style scoped>
.container {
  max-width: 800px;
  margin: 40px auto;
  font-family: Arial, sans-serif;
  text-align: center;
}

input {
  width: 60%;
  padding: 8px;
}

button {
  margin-left: 10px;
  padding: 8px 12px;
}

.columnas {
  display: flex;
  justify-content: space-between;
  gap: 20px;
  margin-top: 20px;
}

.columna {
  width: 32%;
  min-width: 240px;
  padding: 12px;
  border-radius: 6px;
}

.todo {
  background-color: #d0e7ff;
}

.doing {
  background-color: #d0ffd6;
}

.done {
  background-color: #ffd0d0;
}

ul {
  list-style-type: none;
  padding: 0;
}

li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background-color: white;
  margin-bottom: 8px;
  padding: 6px 10px;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.2s;
}

li:hover {
  background-color: #f0f0f0;
}
</style>