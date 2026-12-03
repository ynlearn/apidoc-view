<template>
  <header class="af-header">
    <div class="af-header-left">
      <div class="af-logo" @click="router.push(homeTo)">
        <span class="af-logo-mark">A</span>
        <span class="af-logo-text">API接口文档</span>
      </div>
      <span class="af-header-divider"></span>
      <span class="af-header-sub">{{ subtitle }}</span>
    </div>

    <div class="af-header-right">
      <EnvSwitcher v-if="showEnv" />
      <template v-if="showLogout">
        <span class="af-user">{{ roleLabel }}</span>
        <el-button text size="small" class="af-logout" @click="onLogout">
          <el-icon><SwitchButton /></el-icon> 退出登录
        </el-button>
      </template>
    </div>
  </header>
</template>

<script setup lang="ts">
import { computed } from 'vue';
import { useRouter } from 'vue-router';
import { SwitchButton } from '@element-plus/icons-vue';
import EnvSwitcher from './EnvSwitcher.vue';
import { useAuthStore } from '../stores/auth';

// 浏览端与管理端是两个独立入口：顶栏不再提供互跳，logo 只回本端首页
withDefaults(
  defineProps<{
    showEnv?: boolean;
    showLogout?: boolean;
    homeTo?: string;
    subtitle?: string;
  }>(),
  { showEnv: true, showLogout: false, homeTo: '/', subtitle: 'API 文档与调试' },
);

const router = useRouter();
const authStore = useAuthStore();

const roleLabel = computed(() => (authStore.role === 'admin' ? '管理员' : ''));

async function onLogout() {
  await authStore.logout();
}
</script>

<style scoped>
.af-header {
  height: 64px;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding: 0 26px;
  background: rgba(255, 255, 255, .82);
  backdrop-filter: saturate(180%) blur(16px);
  border-bottom: 1px solid rgba(230, 232, 240, .8);
  position: relative;
  z-index: 10;
}
.af-header-left,
.af-header-right {
  display: flex;
  align-items: center;
  gap: 12px;
  min-width: 0;
}
.af-logo {
  display: flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
  user-select: none;
  transition: opacity .16s ease;
}
.af-logo:hover { opacity: .82; }
.af-logo-mark {
  width: 34px;
  height: 34px;
  border-radius: 10px;
  background: var(--af-primary-gradient);
  color: #fff;
  font-weight: 700;
  font-size: 17px;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 6px 14px rgba(106, 92, 245, .32), inset 0 1px 0 rgba(255, 255, 255, .28);
  letter-spacing: -.5px;
}
.af-logo-text {
  font-size: 15.5px;
  font-weight: 700;
  color: var(--af-text);
  letter-spacing: -.2px;
}
.af-header-divider {
  width: 1px;
  height: 20px;
  background: var(--af-border);
}
.af-header-sub {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  font-size: 12.5px;
  color: var(--af-text-tertiary);
  white-space: nowrap;
}
.af-header-sub::before {
  content: '';
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #22c55e;
  box-shadow: 0 0 0 3px rgba(34, 197, 94, .12);
}
.af-user {
  font-size: 12px;
  font-weight: 600;
  color: var(--af-primary);
  background: var(--af-primary-light);
  border: 1px solid #e2ddff;
  border-radius: 999px;
  padding: 1px 10px;
  margin-left: 4px;
}
.af-logout { color: var(--af-text-secondary); }
.af-logout:hover { color: var(--af-primary); background: var(--af-primary-lighter); }

@media (max-width: 900px) {
  .af-header-sub, .af-header-divider, .af-user { display: none; }
}
@media (max-width: 600px) {
  .af-header { padding: 0 14px; gap: 10px; }
  .af-logo-text { font-size: 14.5px; }
}
</style>
