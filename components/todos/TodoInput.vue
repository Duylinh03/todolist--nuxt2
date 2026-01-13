<template>
  <a-input-search
    v-model="text"
    enter-button="Thêm"
    @search="handleAdd"
    placeholder="Nhập việc cần làm"
    class="todo-input"
  />
</template>

<script>
import { message } from 'ant-design-vue'

export default {
  data: () => ({ text: '' }),
  methods: {
    handleAdd() {
      const newText = this.text.trim()
      const bannedWords = ['fuck']

      if (!newText) return message.warning('Nhập nội dung trước khi thêm!')
      if (bannedWords.some((word) => newText.toLowerCase().includes(word)))
        return message.error('Nội dung chứa từ không phù hợp!')
      if (this.$store.state.todos.list.some((item) => item.text === newText))
        return message.error('Công việc đã tồn tại!')

      this.$emit('add', newText)
      this.text = ''
      message.success('Đã thêm')
    },
  },
}
</script>
