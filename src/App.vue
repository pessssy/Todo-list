<template>
  <div class="app-container">
    <div class="app-header">
      <h1>Todo List</h1>
      <div style="font-size:12px;color:#888;">Vue 3 + Vite</div>
    </div>

    <div class="input-row">
      <input
        type="text"
        v-model="newText"
        @keyup.enter="addTodo"
        placeholder="请输入待办内容"
      />
      <button @click="addTodo">添加</button>
    </div>

    <TodoList
      :todos="todos"
      @delete="handleDelete"
      @toggle="handleToggle"
      @edit="handleEdit"
    />

    <TodoFooter
      :total="todos.length"
      :activeCount="activeCount"
      @clearAll="clearAll"
    />
  </div>
</template>

<script>
import { ref, computed } from 'vue'
import TodoList from './components/TodoList.vue'
import TodoFooter from './components/TodoFooter.vue'

export default {
  name: 'App',
  components: { TodoList, TodoFooter },
  setup() {
    const todos = ref([
      { id: 1, text: '学习 Vue', done: false },
      { id: 2, text: '学习python', done: false },
    ])

    const newText = ref('')

    function addTodo() {
      const text = newText.value.trim()
      if (!text) return
      const id = todos.value.length ? Math.max(...todos.value.map(t => t.id)) + 1 : 1
      todos.value.push({ id, text, done: false })
      newText.value = ''
    }

    function handleDelete(id) {
      todos.value = todos.value.filter(t => t.id !== id)
    }

    function handleToggle(id) {
      const item = todos.value.find(t => t.id === id)
      if (item) item.done = !item.done
    }

    function handleEdit({ id, newText }) {
      const item = todos.value.find(t => t.id === id)
      if (item) item.text = newText
    }

    function clearAll() {
      todos.value = []
    }

    const activeCount = computed(() =>
      todos.value.filter(t => !t.done).length
    )

    return {
      todos,
      newText,
      addTodo,
      handleDelete,
      handleToggle,
      handleEdit,
      clearAll,
      activeCount,
    }
  }
}
</script>

