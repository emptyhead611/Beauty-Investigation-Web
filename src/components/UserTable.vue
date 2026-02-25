<template>
  <div class="table-container">
    <h3 class="section-title">📋 已提交信息</h3>
    <div class="table-wrapper" v-if="users.length > 0">
      <table>
        <thead>
          <tr>
            <th>姓名</th>
            <th>年龄</th>
            <th>美丽评价</th>
            <th>提交时间</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(user, index) in users" :key="index">
            <td>{{ user.name }}</td>
            <td>{{ user.age }}</td>
            <td>
              <span class="badge" :class="user.beauty_opinion === '很美丽' ? 'very' : 'beauty'">
                {{ user.beauty_opinion }}
              </span>
            </td>
            <td>{{ formatDate(user.submitted_at) }}</td>
          </tr>
        </tbody>
      </table>
    </div>
    <p v-else class="empty-message">✨ 暂无数据，快来第一个评价吧</p>
  </div>
</template>

<script setup>
defineProps({
  users: { type: Array, default: () => [] }
})

const formatDate = (timestamp) => {
  if (!timestamp) return ''
  const date = new Date(timestamp)
  return date.toLocaleString('zh-CN', { hour12: false })
}
</script>

<style lang="less" scoped>
.table-container {
  .section-title {
    font-size: 20px;
    font-weight: 600;
    margin-bottom: 20px;
    color: #1d1d1f;
    letter-spacing: -0.3px;
  }

  .table-wrapper {
    overflow-x: auto;
    border-radius: 18px;
    background: #f9f9fb;
    padding: 4px 0;
  }

  table {
    width: 100%;
    border-collapse: collapse;
    font-size: 15px;

    th {
      text-align: left;
      padding: 16px 18px;
      background-color: #f1f1f5;
      color: #3a3a3c;
      font-weight: 600;
      font-size: 14px;
      letter-spacing: 0.3px;
      border-bottom: 1px solid #e3e3e8;
    }

    td {
      padding: 14px 18px;
      border-bottom: 1px solid #efeff2;
      color: #2c2c2e;
    }

    tr:last-child td {
      border-bottom: none;
    }

    .badge {
      display: inline-block;
      padding: 4px 14px;
      border-radius: 40px;
      font-size: 13px;
      font-weight: 500;
      background-color: #e8e8ed;
      color: #2c2c2e;

      &.beauty {
        background-color: #f1e6ff;
        color: #7a3eb1;
      }

      &.very {
        background-color: #ffecf0;
        color: #c73b5b;
      }
    }
  }

  .empty-message {
    text-align: center;
    padding: 40px 20px;
    background: #f9f9fb;
    border-radius: 20px;
    color: #8e8e98;
    font-size: 16px;
  }
}
</style>