<template>
  <div class="env-switcher">
    <el-select
      :model-value="envStore.activeId"
      placeholder="选择环境"
      size="small"
      class="env-select"
      @change="onChange"
    >
      <el-option
        v-for="env in envStore.environments"
        :key="env.id"
        :label="env.name"
        :value="env.id"
      />
    </el-select>
    <el-tag v-if="envStore.activeEnvironment" type="success" size="small" effect="plain">
      {{ activeHost || '使用中' }}
    </el-tag>
    <el-tag v-else type="info" size="small" effect="plain">未选择环境</el-tag>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue';
import { useEnvironmentStore } from '../stores/environment';

const envStore = useEnvironmentStore();

const activeHost = computed(() => {
  const vars = envStore.activeEnvironment?.variables ?? {};
  return vars.baseUrl ?? vars.host ?? '';
});

async function onChange(id: string) {
  envStore.select(id);
}
</script>

<style scoped>
.env-switcher {
  display: flex;
  align-items: center;
  gap: 8px;
}
.env-select {
  width: 148px;
}
.env-select :deep(.el-select__wrapper) {
  background: #f7f8fc;
  box-shadow: 0 0 0 1px #e9ebf3 inset;
  border-radius: 8px;
  font-size: 12.5px;
}
.env-switcher :deep(.el-tag) {
  max-width: 190px;
  overflow: hidden;
  text-overflow: ellipsis;
  border-radius: 999px;
  font-family: var(--af-mono);
  font-size: 10.5px;
  padding: 0 9px;
}
.env-switcher :deep(.el-tag--success) {
  background: #eefbf3;
  border-color: #cdf2dc;
  color: #0c8a4c;
}
.env-switcher :deep(.el-tag--info) {
  background: #f4f5f9;
  border-color: #e7e9f0;
  color: var(--af-text-tertiary);
}

@media (max-width: 600px) {
  .env-select { width: 118px; }
  .env-switcher :deep(.el-tag) { display: none; }
}
</style>
