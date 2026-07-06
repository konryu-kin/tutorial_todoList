<script setup lang="ts">
import { computed, ref } from 'vue'

interface Tasks { 
  description: string
  done: boolean
}

const newTaskDescription = ref('')

const tasks = ref<Tasks[]>([ 
  { description: 'タスク1', done: false }, 
  { description: 'タスク2', done: false }
])
const doneTasks = computed(() => tasks.value.filter((task) => task.done))
const remainedTasks = computed(() => tasks.value.filter((task) => !task.done))

const addTask = () => {
    tasks.value.push({description: newTaskDescription.value, done:false})
    newTaskDescription.value = ""
}
const doTask = (description: string) => {
    const task = tasks.value.find((task) => task.description === description)
    if (task) {
        task.done = true
    }
}
</script>

<template>
  <div>
    <p>未完</p>
    <ul>
        <li v-for="task in remainedTasks" :key="task.description">
            {{ task.description }}
            <button @click="doTask(task.description)">完了する</button>
        </li>
    </ul>
    <p>完了</p>
    <ul>
        <li v-for="task in doneTasks" :key="task.description">
            {{ task.description }}
        </li>
    </ul>
    <div>
      <label>
        説明
        <input v-model="newTaskDescription" type="text" />
      </label>
      <button @click="addTask">追加</button>
    </div>
  </div>
</template>