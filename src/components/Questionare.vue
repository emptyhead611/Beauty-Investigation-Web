<template>
  <div class="questionnaire">
    <h2 class="title">✨ 美丽问卷</h2>
    <form @submit.prevent="submitForm">
      <div class="form-group">
        <label for="name">你叫什么名字？</label>
        <input
          type="text"
          id="name"
          v-model="form.name"
          required
          placeholder="例如：张晓"
          class="form-input"
        />
      </div>

      <div class="form-group">
        <label for="age">你几岁了？</label>
        <input
          type="number"
          id="age"
          v-model="form.age"
          required
          placeholder="例如：25"
          class="form-input"
        />
      </div>

      <div class="form-group">
        <label>你觉得胡嘉桐美丽吗？</label>
        <div class="radio-group">
          <label class="radio-label">
            <input type="radio" v-model="form.beautyOpinion" value="美丽" required />
            <span class="radio-custom"></span>
            A. 美丽
          </label>
          <label class="radio-label">
            <input type="radio" v-model="form.beautyOpinion" value="很美丽" required />
            <span class="radio-custom"></span>
            B. 很美丽
          </label>
        </div>
      </div>

      <button type="submit" class="submit-btn" :disabled="loading">
        {{ loading ? '提交中...' : '提交' }}
      </button>
    </form>

    <transition name="fade">
      <p v-if="message" :class="['message', messageType]">{{ message }}</p>
    </transition>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const emit = defineEmits(['submitted'])

const form = ref({
  name: '',
  age: '',
  beautyOpinion: ''
})

const loading = ref(false)
const message = ref('')
const messageType = ref('')

const submitForm = async () => {
  if (!form.value.name.trim() || !form.value.age || !form.value.beautyOpinion) {
    showMessage('请输入完整信息', 'error')
    return
  }

  loading.value = true
  message.value = ''

  try {
    const response = await fetch('http://localhost:5000/api/submit', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        name: form.value.name.trim(),
        age: Number(form.value.age),
        beautyOpinion: form.value.beautyOpinion
      })
    })

    const data = await response.json()

    if (response.ok) {
      showMessage(data.message || '提交成功！', 'success')
      form.value = { name: '', age: '', beautyOpinion: '' }
      emit('submitted')
    } else {
      showMessage(data.error || '提交失败，请重试', 'error')
    }
  } catch (error) {
    console.error('请求出错:', error)
    showMessage('网络错误，无法连接到服务器', 'error')
  } finally {
    loading.value = false
  }
}

// 显示消息，2秒后自动消失
const showMessage = (msg, type) => {
  message.value = msg
  messageType.value = type
  setTimeout(() => {
    message.value = ''
  }, 2000)
}
</script>

<style lang="less" scoped>
.questionnaire {
  .title {
    font-size: 28px;
    font-weight: 600;
    letter-spacing: -0.5px;
    margin-bottom: 32px;
    text-align: center;
    color: #1d1d1f;
  }

  .form-group {
    margin-bottom: 28px;

    label {
      display: block;
      font-size: 15px;
      font-weight: 500;
      margin-bottom: 8px;
      color: #3a3a3c;
    }

    .form-input {
      width: 100%;
      padding: 14px 18px;
      font-size: 16px;
      border: 1px solid #e9e9ed;
      border-radius: 14px;
      background-color: #f9f9fb;
      transition: all 0.2s ease;
      outline: none;

      &:focus {
        border-color: #0071e3;
        background-color: #ffffff;
        box-shadow: 0 0 0 4px rgba(0, 113, 227, 0.1);
      }

      &::placeholder {
        color: #aaaab3;
        font-weight: 300;
      }
    }
  }

  .radio-group {
    display: flex;
    gap: 32px;
    margin-top: 6px;

    .radio-label {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 16px;
      color: #2c2c2e;
      cursor: pointer;

      input[type='radio'] {
        position: absolute;
        opacity: 0;
        width: 0;
        height: 0;
      }

      .radio-custom {
        width: 20px;
        height: 20px;
        border-radius: 50%;
        border: 2px solid #c6c6c8;
        background-color: #ffffff;
        transition: all 0.15s ease;
        position: relative;

        &::after {
          content: '';
          position: absolute;
          top: 50%;
          left: 50%;
          transform: translate(-50%, -50%) scale(0);
          width: 10px;
          height: 10px;
          border-radius: 50%;
          background-color: #0071e3;
          transition: transform 0.15s ease;
        }
      }

      input[type='radio']:checked + .radio-custom {
        border-color: #0071e3;
        background-color: #ffffff;

        &::after {
          transform: translate(-50%, -50%) scale(1);
        }
      }
    }
  }

  .submit-btn {
    width: 100%;
    padding: 16px 24px;
    background: linear-gradient(135deg, #0071e3, #005bbf);
    color: white;
    border: none;
    border-radius: 40px;
    font-size: 17px;
    font-weight: 600;
    letter-spacing: 0.2px;
    cursor: pointer;
    transition: all 0.25s ease;
    box-shadow: 0 8px 20px rgba(0, 113, 227, 0.2);

    &:hover:not(:disabled) {
      background: linear-gradient(135deg, #0077ed, #0062cc);
      transform: scale(1.01);
      box-shadow: 0 12px 28px rgba(0, 113, 227, 0.3);
    }

    &:disabled {
      opacity: 0.6;
      cursor: not-allowed;
    }
  }

  .message {
    margin-top: 20px;
    padding: 14px 18px;
    border-radius: 16px;
    font-size: 15px;
    text-align: center;
    font-weight: 500;
    transition: all 0.3s ease;

    &.success {
      background-color: #e6f2e8;
      color: #1e7b4c;
      border: 1px solid #b8e0c2;
    }

    &.error {
      background-color: #fee9e7;
      color: #b82e1e;
      border: 1px solid #fbc5c0;
    }
  }
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>