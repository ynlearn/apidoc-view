<template>
  <div class="api-tree">
    <!-- 搜索框 -->
    <div class="tree-search-wrap">
      <el-input v-model="keyword" placeholder="搜索接口" clearable size="large" class="tree-search">
        <template #prefix><el-icon><Search /></el-icon></template>
        <template #suffix><span class="kbd">Ctrl K</span></template>
      </el-input>
    </div>

    <!-- 文档下拉 -->
    <div class="doc-picker" @click="pickerOpen = !pickerOpen">
      <div class="doc-picker-label">
        <el-icon><Files /></el-icon>
        <span class="doc-picker-name">{{ docsStore.current?.title || '选择文档' }}</span>
        <el-icon class="doc-picker-arrow" :class="{ open: pickerOpen }"><ArrowDown /></el-icon>
      </div>
      <div v-if="pickerOpen" class="doc-picker-menu">
        <div
          v-for="doc in docsStore.list"
          :key="doc.id"
          class="doc-picker-option"
          :class="{ active: doc.id === docsStore.current?.id }"
          @click.stop="onPickDoc(doc.id)"
        >
          <span>{{ doc.title }}</span>
          <span class="doc-option-count">{{ doc.rawFormat === 'markdown' ? 'MD' : doc.operationCount }}</span>
        </div>
        <div v-if="!docsStore.list.length" class="doc-picker-empty">暂无文档，请到管理后台导入</div>
      </div>
    </div>

    <!-- Markdown 文档没有接口树，提示目录在右侧 -->
    <div v-if="isMarkdownDoc" class="tree-empty">
      <el-empty :image-size="70" description="Markdown 文档">
        <template #description>
          <div class="tree-empty-hint">
            <el-icon><Document /></el-icon>
            纯文本文档，标题目录见右侧
          </div>
        </template>
      </el-empty>
    </div>

    <!-- 接口树 -->
    <el-tree
      v-else-if="normalized"
      :data="treeData"
      node-key="id"
      :default-expand-all="true"
      :filter-node-method="filterNode"
      :current-node-key="docsStore.selectedOperationId || undefined"
      :expand-on-click-node="false"
      highlight-current
      ref="treeRef"
      @node-click="onNodeClick"
    >
      <template #default="{ data }">
        <div class="tree-node" v-if="data.operation">
          <span class="method-tag" :class="`method-${data.operation.method}`">{{ data.operation.method }}</span>
          <span class="node-summary" :title="data.operation.summary || data.operation.path">
            {{ data.operation.summary || data.operation.path }}
          </span>
        </div>
        <div class="tree-group" v-else>
          <el-icon class="group-icon"><FolderOpened /></el-icon>
          <span>{{ data.label }}</span>
          <span class="group-count">{{ (data.children || []).length }}</span>
        </div>
      </template>
    </el-tree>

    <div v-else class="tree-empty">
      <el-empty description="暂无文档" :image-size="70" />
      <div class="tree-empty-hint">请先由管理员在管理后台导入文档</div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, ref, watch, nextTick } from 'vue';
import { Search, Files, ArrowDown, FolderOpened, Document } from '@element-plus/icons-vue';
import type { NormalizedDocument, OperationView } from '@openapi-view/shared';
import { useDocumentsStore } from '../stores/documents';
import type { ElTree } from 'element-plus';

const props = defineProps<{ normalized: NormalizedDocument | null }>();
const docsStore = useDocumentsStore();
const keyword = ref('');
const pickerOpen = ref(false);
const treeRef = ref<InstanceType<typeof ElTree>>();
const isMarkdownDoc = computed(() => docsStore.current?.rawFormat === 'markdown');

interface TreeNode {
  id: string;
  label: string;
  operation?: OperationView;
  children?: TreeNode[];
}

const treeData = computed<TreeNode[]>(() => {
  if (!props.normalized) return [];
  return props.normalized.groups.map((group, gi) => ({
    id: `group-${gi}`,
    label: group.name,
    children: group.operations.map((op) => ({
      id: op.id,
      label: op.summary || op.path,
      operation: op,
    })),
  }));
});

watch(keyword, (val) => treeRef.value?.filter(val));
watch(() => docsStore.selectedOperationId, () => {
  nextTick(() => {
    if (docsStore.selectedOperationId) treeRef.value?.setCurrentKey(docsStore.selectedOperationId);
  });
}, { immediate: true });

function filterNode(value: string, data: TreeNode): boolean {
  if (!value) return true;
  const kw = value.toLowerCase().trim();
  if (!kw) return true;
  const op = data.operation;
  const fields = [data.label ?? '', op?.path ?? '', op?.summary ?? '', op?.operationId ?? '', ...(op?.tags ?? [])];
  return fields.some((f) => String(f).toLowerCase().includes(kw));
}

function onNodeClick(data: TreeNode) {
  if (data.operation) docsStore.selectOperation(data.operation.id);
}
async function onPickDoc(id: string) {
  pickerOpen.value = false;
  await docsStore.openDocument(id);
}
</script>

<style scoped>
.api-tree {
  height: 100%;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  background: var(--af-sidebar-bg);
}
.tree-search-wrap { padding: 16px 14px 10px; flex-shrink: 0; }
.tree-search :deep(.el-input__wrapper) {
  height: 40px;
  background: #f7f8fc;
  box-shadow: 0 0 0 1px #e9ebf3 inset;
  border-radius: 10px;
  padding: 0 12px;
}
.tree-search :deep(.el-input__wrapper:hover) { box-shadow: 0 0 0 1px #d9dcea inset; }
.tree-search :deep(.el-input__wrapper.is-focus) {
  background: #fff;
  box-shadow: 0 0 0 1px var(--af-primary) inset, 0 0 0 3px rgba(106, 92, 245, .1) !important;
}
.tree-search :deep(.el-input__prefix) { color: var(--af-text-tertiary); }
.tree-search :deep(.el-input__inner) { font-size: 12.5px; }
.tree-search :deep(.el-input__suffix) { background: transparent; }
.tree-search :deep(.el-input__suffix-inner) {
  background: #eef0f6;
  border-radius: 5px;
  padding: 1px 5px;
  font-size: 10px;
}
.kbd {
  font-size: 10px;
  color: var(--af-text-tertiary);
  font-family: var(--af-mono);
  white-space: nowrap;
}
.doc-picker {
  position: relative;
  margin: 2px 14px 12px;
  flex-shrink: 0;
  cursor: pointer;
}
.doc-picker-label {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 9px 11px;
  border: 1px solid #e6e2ff;
  border-radius: 10px;
  background: linear-gradient(135deg, #f7f5ff 0%, #fbfaff 100%);
  color: var(--af-text-secondary);
  font-size: 12.5px;
  transition: all .16s ease;
}
.doc-picker-label:hover {
  border-color: #d4ccff;
  box-shadow: 0 4px 12px rgba(106, 92, 245, .08);
}
.doc-picker-label > .el-icon:first-child { color: var(--af-primary); }
.doc-picker-name {
  flex: 1;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  font-weight: 600;
  color: var(--af-text);
}
.doc-picker-arrow { color: var(--af-text-tertiary); transition: transform .2s; }
.doc-picker-arrow.open { transform: rotate(180deg); }
.doc-picker-menu {
  position: absolute;
  top: calc(100% + 6px);
  left: 0;
  right: 0;
  background: var(--af-bg);
  border: 1px solid var(--af-border);
  border-radius: 12px;
  box-shadow: var(--af-shadow-lg);
  z-index: 30;
  max-height: 260px;
  overflow-y: auto;
  padding: 6px;
}
.doc-picker-option {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  padding: 8px 10px;
  border-radius: 7px;
  font-size: 12.5px;
  cursor: pointer;
}
.doc-picker-option:hover { background: var(--af-bg-hover); }
.doc-picker-option.active { background: var(--af-primary-light); color: var(--af-primary); font-weight: 600; }
.doc-option-count { color: var(--af-text-tertiary); font-size: 11px; }
.doc-picker-empty { padding: 12px; font-size: 12px; color: var(--af-text-tertiary); text-align: center; }

.api-tree :deep(.el-tree) {
  flex: 1;
  overflow: auto;
  padding: 0 10px 18px;
  background: transparent;
}
.api-tree :deep(.el-tree-node__content) {
  height: 34px;
  border-radius: 8px;
  margin: 2px 0;
  padding-right: 6px;
  transition: background .14s ease;
}
.api-tree :deep(.el-tree-node__content:hover) { background: var(--af-bg-hover); }
.api-tree :deep(.el-tree-node.is-current > .el-tree-node__content) {
  background: linear-gradient(90deg, #f0edff 0%, #f8f6ff 100%) !important;
  box-shadow: inset 3px 0 0 var(--af-primary);
}
.api-tree :deep(.el-tree-node__expand-icon) { color: #a7aec0; font-size: 12px; }
.api-tree :deep(.el-tree-node__expand-icon.is-leaf) { color: transparent; }
.tree-node {
  display: flex;
  align-items: center;
  gap: 8px;
  width: 100%;
  overflow: hidden;
}
.tree-node .method-tag {
  min-width: 42px;
  padding: 0 6px;
  font-size: 9.5px;
  line-height: 18px;
}
.node-summary {
  font-size: 12.5px;
  color: var(--af-text-secondary);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.is-current .node-summary { color: var(--af-primary); font-weight: 600; }
.tree-group {
  display: flex;
  align-items: center;
  gap: 6px;
  font-weight: 600;
  font-size: 12.5px;
  color: var(--af-text);
}
.group-icon { color: var(--af-primary); }
.group-count {
  color: var(--af-text-tertiary);
  font-size: 10.5px;
  font-weight: 600;
  margin-left: auto;
  margin-right: 8px;
  background: #f0f2f7;
  border-radius: 999px;
  padding: 0 7px;
  line-height: 17px;
}
.tree-empty { flex: 1; display: flex; flex-direction: column; align-items: center; justify-content: center; }
.tree-empty-hint {
  display: flex;
  align-items: center;
  gap: 5px;
  font-size: 12px;
  color: var(--af-text-tertiary);
  margin-top: -10px;
  text-align: center;
  padding: 0 10px;
}
</style>
