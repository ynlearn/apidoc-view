<template>
  <div class="gate-page">
    <div class="gate-card">
      <div class="gate-logo" aria-hidden="true">A</div>
      <h1 class="gate-title">{{ mode === 'admin' ? '管理后台登录' : '请输入访问口令' }}</h1>
      <p class="gate-desc">
        {{ mode === 'admin'
          ? '管理后台需要账号密码登录，浏览端与后台相互独立。'
          : '当前站点已开启访问保护，请向管理员获取访问口令。' }}
      </p>

      <el-form label-position="top" @submit.prevent="onSubmit">
        <el-form-item v-if="mode === 'admin'" label="账号">
          <el-input
            v-model="username"
            size="large"
            placeholder="请输入账号"
            autocomplete="username"
            clearable
          />
        </el-form-item>
        <el-form-item :label="mode === 'admin' ? '密码' : '访问口令'">
          <el-input
            v-model="password"
            type="password"
            size="large"
            :placeholder="mode === 'admin' ? '请输入密码' : '请输入访问口令'"
            :autocomplete="mode === 'admin' ? 'current-password' : 'off'"
            show-password
            @keyup.enter="onSubmit"
          />
        </el-form-item>
        <el-button type="primary" size="large" class="gate-submit" :loading="loading" @click="onSubmit">
          {{ mode === 'admin' ? '登录' : '进入' }}
        </el-button>
      </el-form>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { ElMessage } from 'element-plus';
import { useAuthStore } from '../stores/auth';

const props = defineProps<{ mode: 'admin' | 'view' }>();
const emit = defineEmits<{ success: [] }>();

const authStore = useAuthStore();
const username = ref('');
const password = ref('');
const loading = ref(false);

async function onSubmit() {
  if (loading.value) return;
  if (props.mode === 'admin' && !username.value.trim()) {
    ElMessage.warning('请输入账号');
    return;
  }
  if (!password.value) {
    ElMessage.warning(props.mode === 'admin' ? '请输入密码' : '请输入访问口令');
    return;
  }

  loading.value = true;
  try {
    if (props.mode === 'admin') await authStore.loginAdmin(username.value.trim(), password.value);
    else await authStore.loginView(password.value);
    password.value = '';
    emit('success');
  } catch (err: any) {
    // 登录接口的错误不走全局提示，这里单独提示
    ElMessage.error(err?.response?.data?.message ?? '登录失败');
  } finally {
    loading.value = false;
  }
}
</script>

<style scoped>
.gate-page {
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow: hidden;
  background:
    radial-gradient(680px 440px at 16% 8%, rgba(106, 92, 245, .18), transparent 62%),
    radial-gradient(560px 400px at 88% 92%, rgba(56, 132, 255, .13), transparent 62%),
    #f6f7fb;
  padding: 24px;
}
.gate-page::before,
.gate-page::after {
  content: '';
  position: absolute;
  border-radius: 50%;
  pointer-events: none;
}
.gate-page::before {
  width: 320px;
  height: 320px;
  top: -120px;
  right: 8%;
  border: 1px solid rgba(106, 92, 245, .16);
  box-shadow: 0 0 0 40px rgba(106, 92, 245, .04), 0 0 0 80px rgba(106, 92, 245, .025);
}
.gate-page::after {
  width: 220px;
  height: 220px;
  bottom: -80px;
  left: 10%;
  background: radial-gradient(circle, rgba(106, 92, 245, .1), transparent 70%);
}
.gate-card {
  position: relative;
  z-index: 1;
  width: 100%;
  max-width: 400px;
  background: rgba(255, 255, 255, .92);
  backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, .85);
  border-radius: 20px;
  box-shadow: 0 24px 64px rgba(31, 35, 58, .14), 0 2px 8px rgba(31, 35, 58, .04);
  padding: 38px 32px 32px;
}
.gate-logo {
  width: 44px;
  height: 44px;
  border-radius: 12px;
  background: var(--af-primary-gradient);
  color: #fff;
  font-weight: 700;
  font-size: 21px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 20px;
  box-shadow: 0 8px 20px rgba(106, 92, 245, .3), inset 0 1px 0 rgba(255, 255, 255, .3);
}
.gate-title { margin: 0 0 8px; font-size: 22px; font-weight: 700; letter-spacing: -.4px; }
.gate-desc { margin: 0 0 24px; font-size: 12.5px; color: var(--af-text-tertiary); line-height: 1.75; }
.gate-submit { width: 100%; margin-top: 4px; }
.gate-card :deep(.el-form-item__label) { font-size: 12.5px; color: var(--af-text-secondary); }
</style>
