<template>
  <a-list bordered>
    <template v-if="todos.length">
      <a-list-item v-for="item in todos" :key="item.id">
        <div class="todo-item">
          <span>{{ item.text }}</span>
          <div>
            <a-button type="link" @click="openEdit(item)">Sửa</a-button>
            <a-popconfirm
              title="Bạn có chắc muốn xóa mục này?"
              ok-text="Xóa"
              cancel-text="Hủy"
              okType="danger"
              @confirm="doDelete(item.id)"
            >
              <a-button type="link" danger>Xóa</a-button>
            </a-popconfirm>
          </div>
        </div>
      </a-list-item>
    </template>
    <template v-else>
      <a-empty description="Chưa có dữ liệu" style="margin: 10px 0" />
    </template>

    <a-modal
      :visible="editVisible"
      title="Chỉnh sửa công việc"
      ok-text="Lưu"
      cancel-text="Hủy"
      @ok="handleEditOk"
      @cancel="handleEditCancel"
      :confirm-loading="saving"
      destroyOnClose
    >
      <a-input
        v-model="editText"
        ref="editInput"
        placeholder="Nhập nội dung mới"
        @pressEnter="handleEditOk"
      />
      <p v-if="editError" class="error">{{ editError }}</p>
    </a-modal>
  </a-list>
</template>

<script>
import { message } from 'ant-design-vue'

export default {
  props: { todos: { type: Array, required: true } },
  data() {
    return {
      editVisible: false,
      editIndex: null,
      editText: '',
      editOldText: '',
      editError: '',
      saving: false,
    }
  },
  methods: {
    openEdit(item) {
      Object.assign(this, {
        editIndex: item.id,
        editText: item.text,
        editOldText: item.text,
        editError: '',
        editVisible: true,
      })
      this.$nextTick(() => this.$refs.editInput?.focus?.())
    },
    handleEditOk() {
      const newText = this.editText.trim()
      if (!newText) return (this.editError = 'Không được để trống.')
      if (
        this.todos.some(
          (item) => item.text === newText && item.id !== this.editIndex
        )
      )
        return (this.editError = 'Công việc đã tồn tại!')
      if (newText === this.editOldText) return this.handleEditCancel()

      this.saving = true
      this.$emit('update', { id: this.editIndex, newText })
      this.editVisible = false
      message.success('Đã cập nhật')
      this.saving = false
      this.resetEditState()
    },
    handleEditCancel() {
      this.editVisible = false
      this.resetEditState()
    },
    doDelete(id) {
      this.$emit('remove', id)
      message.success('Đã xóa')
    },
    resetEditState() {
      this.editIndex = null
      this.editText = ''
      this.editOldText = ''
      this.editError = ''
    },
  },
}
</script>

<style scoped>
.todo-item {
  display: flex;
  justify-content: space-between;
  width: 100%;
}
.error {
  color: #ff4d4f;
  margin-top: 8px;
}
</style>
