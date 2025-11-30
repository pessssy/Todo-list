<template>
  <div class="footer">
    <div class="stats">{{ activeCount }} 未完成 / 共 {{ total }} 项</div>
    <button class="clear-btn" @click="clear">清空所有</button>
  </div>
</template>

<script>
export default {
  name: 'TodoFooter',
  props: {
    total: Number,
    activeCount: Number
  },
  emits: ['clearAll'],
  setup(props, { emit }) {
    function clear() {
      if (props.total === 0) return
      if (confirm('确定清空所有待办项吗？')) emit('clearAll')
    }

    return { clear }
  }
}
</script>
