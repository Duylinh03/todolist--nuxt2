<template>
  <div class="todo-app">
    <div class="todo-container">
      <todos-input @add="addTodo" />
      <todos-list :todos="todoList" @remove="removeTodo" @update="updateTodo" />
    </div>
  </div>
</template>

<script>
import { mapState, mapMutations } from 'vuex'
import TodosInput from '../components/todos/TodoInput.vue'
import TodosList from '../components/todos/TodoList.vue'

export default {
  components: { TodosInput, TodosList },
  computed: {
    ...mapState('todos', ['list']),
    todoList() {
      return this.list
    },
  },
  methods: {
    ...mapMutations('todos', ['add', 'remove', 'update']),
    addTodo(text) {
      this.add(text)
    },
    removeTodo(id) {
      this.remove(id)
    },
    updateTodo(payload) {
      this.update(payload)
    },
  },
}
</script>

<style scoped>
.todo-app {
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
}
.todo-container {
  width: 100%;
  max-width: 600px;
  padding: 20px;
  background-color: #eff7f3;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  color: #fff;
}
</style>
