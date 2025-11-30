<template>
  <ul class="todo-list">
    <li v-for="todo in todos" :key="todo.id" class="todo-item">
      <div class="todo-left">
        <input type="checkbox" :checked="todo.done" @change="$emit('toggle', todo.id)" />

        <div v-if="editingId === todo.id">
          <input
            v-model="editingText"
            @keyup.enter="confirmEdit(todo.id)"
            @blur="confirmEdit(todo.id)"
            style="padding:6px 8px;border-radius:6px;border:1px solid #ddd;"
          />
        </div>

        <div v-else :style="{ textDecoration: todo.done ? 'line-through' : 'none', color: todo.done ? '#999' : '#222' }" class="todo-text">
          {{ todo.text }}
        </div>
      </div>

      <div class="btn-group">
        <button class="btn" @click="startEdit(todo)">编辑</button>
        <button class="btn del" @click="$emit('delete', todo.id)">删除</button>
      </div>
    </li>
  </ul>
</template>

<script>
import { ref } from 'vue'

export default {
  name: 'TodoList',
  props: { todos: Array },
  emits: ['delete', 'toggle', 'edit'],
  setup(props, { emit }) {
    const editingId = ref(null)
    const editingText = ref('')

    function startEdit(todo) {
      editingId.value = todo.id
      editingText.value = todo.text
    }

    function confirmEdit(id) {
      if (editingId.value !== id) return
      const t = editingText.value.trim()
      if (t) emit('edit', { id, newText: t })
      editingId.value = null
      editingText.value = ''
    }

    return {
      editingId,
      editingText,
      startEdit,
      confirmEdit,
    }
  }
}
</script>
