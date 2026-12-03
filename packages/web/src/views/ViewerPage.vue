<template>
  <AuthGate v-if="gateLocked" mode="view" />

  <div v-else-if="authStore.ready" class="viewer-page">
    <AppHeader :subtitle="isMarkdown ? 'Markdown 文档预览' : 'API 文档与调试'" />

    <div class="viewer-body">
      <!-- 左侧目录（移动端为抽屉） -->
      <aside class="viewer-sidebar" :class="{ 'mobile-open': treeOpen }">
        <ApiTree :normalized="docsStore.normalized" />
      </aside>
      <div v-if="treeOpen" class="tree-mask" @click="treeOpen = false"></div>

      <!-- 中间主区 -->
      <main class="viewer-main">
        <!-- 顶部操作条 + Tab -->
        <div class="viewer-toolbar">
          <el-button text class="tree-toggle" aria-label="切换接口目录" @click="treeOpen = !treeOpen">
            <el-icon><Menu /></el-icon>
          </el-button>

          <!-- Markdown 文档没有可调试接口，用标题占位代替 Tab -->
          <span v-if="isMarkdown" class="viewer-md-title">{{ docsStore.current?.title }}</span>
          <el-tabs v-else v-model="activeTab" class="viewer-tabs">
            <el-tab-pane label="文档" name="doc" />
            <el-tab-pane label="调试" name="debug" />
          </el-tabs>

          <div class="toolbar-right">
            <el-button
              v-if="!isMarkdown && docsStore.selectedOperation"
              text
              size="small"
              class="toolbar-action"
              @click="onOpenDebug"
            >
              <el-icon><Promotion /></el-icon> 带入调试
            </el-button>
          </div>
        </div>

        <div class="viewer-content">
          <MarkdownView
            v-if="isMarkdown"
            :key="docsStore.current?.id"
            :content="docsStore.current?.rawContent ?? ''"
            @headings="mdHeadings = $event"
          />
          <template v-else-if="activeTab === 'doc'">
            <DocView
              :operation="docsStore.selectedOperation"
              :doc-title="docsStore.current?.title"
              :group-name="currentGroupName"
              @debug="onOpenDebug"
            />
          </template>
          <template v-else>
            <DebugConsole :doc-title="docsStore.current?.title" :group-name="currentGroupName" />
          </template>
        </div>
      </main>

      <!-- 右侧本页目录 -->
      <aside v-if="showToc" class="viewer-toc">
        <DocToc
          :operation="isMarkdown ? null : docsStore.selectedOperation"
          :headings="isMarkdown ? mdHeadings : undefined"
        />
      </aside>
    </div>
  </div>

  <div v-else class="viewer-loading">加载中…</div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, watch } from 'vue';
import { Promotion, Menu } from '@element-plus/icons-vue';
import { ElMessage } from 'element-plus';
import AppHeader from '../components/AppHeader.vue';
import ApiTree from '../components/ApiTree.vue';
import DocView from '../components/DocView.vue';
import DocToc from '../components/DocToc.vue';
import DebugConsole from '../components/DebugConsole.vue';
import MarkdownView from '../components/MarkdownView.vue';
import AuthGate from '../components/AuthGate.vue';
import { useDocumentsStore } from '../stores/documents';
import { useEnvironmentStore } from '../stores/environment';
import { useDebuggerStore } from '../stores/debugger';
import { useAuthStore } from '../stores/auth';
import type { MarkdownHeading } from '../utils/markdown';

const docsStore = useDocumentsStore();
const envStore = useEnvironmentStore();
const debuggerStore = useDebuggerStore();
const authStore = useAuthStore();

const activeTab = ref<'doc' | 'debug'>('doc');
const treeOpen = ref(false);
const mdHeadings = ref<MarkdownHeading[]>([]);

const isMarkdown = computed(() => docsStore.current?.rawFormat === 'markdown');
/** 浏览端只有配置了访问口令、且当前无有效登录态时才拦 */
const gateLocked = computed(() => authStore.ready && authStore.viewGate && !authStore.role);
const showToc = computed(() => (isMarkdown.value ? mdHeadings.value.length > 0 : activeTab.value === 'doc'));

// 选中接口后，移动端自动收起目录；调试 Tab 下点树即联动带入
watch(() => docsStore.selectedOperationId, () => {
  treeOpen.value = false;
  if (activeTab.value === 'debug' && docsStore.selectedOperation) {
    onOpenDebug();
  }
});
// 切到调试 Tab 时，若当前接口尚未带入则自动带入
watch(activeTab, (tab) => {
  if (
    tab === 'debug' &&
    docsStore.selectedOperation &&
    debuggerStore.currentOperationId !== docsStore.selectedOperation.id
  ) {
    onOpenDebug();
  }
});
// Markdown 文档没有接口，切过去时把调试 Tab 收回到文档
watch(isMarkdown, (md) => {
  if (md) activeTab.value = 'doc';
});

const currentGroupName = computed(() => {
  const op = docsStore.selectedOperation;
  if (!op) return '';
  for (const g of docsStore.normalized?.groups ?? []) {
    if (g.operations.some((o) => o.id === op.id)) return g.name;
  }
  return '';
});

async function bootstrap() {
  await Promise.all([docsStore.loadList(), envStore.load()]);
  const keepCurrent =
    docsStore.current && docsStore.list.some((d) => d.id === docsStore.current!.id);
  if (!keepCurrent && docsStore.list.length) {
    await docsStore.openDocument(docsStore.list[0].id);
  }
}

onMounted(async () => {
  await authStore.init();
  if (!gateLocked.value) await bootstrap();
});

// 口令验证通过后 gateLocked 变 false：这里监听状态而不是依赖子组件事件，
// 因为子组件在登录成功的 await 之后已被卸载，事件发不出来
watch(gateLocked, (locked) => {
  if (!locked) void bootstrap();
});

function onOpenDebug() {
  const op = docsStore.selectedOperation;
  if (!op) { ElMessage.warning('请先选择一个接口'); return; }
  const vars = envStore.mergedVariables;
  const baseUrl = vars.baseUrl ?? vars.host ?? '';
  debuggerStore.loadFromOperation(op, baseUrl);
  activeTab.value = 'debug';
}
</script>

<style scoped>
.viewer-page {
  height: 100%;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  background:
    radial-gradient(1200px 500px at 12% -8%, rgba(106, 92, 245, .07), transparent 60%),
    var(--af-bg-subtle);
}
.viewer-loading {
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--af-text-tertiary);
  font-size: 13px;
}
.viewer-body {
  flex: 1;
  display: flex;
  gap: 12px;
  min-height: 0;
  padding: 14px;
  overflow: hidden;
  position: relative;
}
.viewer-sidebar {
  width: 272px;
  flex-shrink: 0;
  border: 1px solid var(--af-border);
  border-radius: var(--af-radius-lg);
  background: var(--af-bg);
  overflow: hidden;
  box-shadow: var(--af-shadow-sm);
}
.viewer-main {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  background: var(--af-bg);
  border: 1px solid var(--af-border);
  border-radius: var(--af-radius-lg);
  box-shadow: var(--af-shadow-sm);
}
.viewer-toolbar {
  height: 58px;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 14px;
  padding: 0 26px;
  border-bottom: 1px solid var(--af-border-light);
  background: linear-gradient(180deg, #ffffff 0%, #fdfdff 100%);
}
.viewer-md-title {
  font-size: 14px;
  font-weight: 600;
  color: var(--af-text);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.viewer-tabs { height: auto; }
.viewer-tabs :deep(.el-tabs__header) { margin: 0; }
.viewer-tabs :deep(.el-tabs__nav-wrap::after) { display: none; }
.viewer-tabs :deep(.el-tabs__nav) {
  background: var(--af-bg-hover);
  border-radius: 9px;
  padding: 3px;
}
.viewer-tabs :deep(.el-tabs__item) {
  height: 30px;
  line-height: 30px;
  padding: 0 18px;
  font-size: 13px;
  color: var(--af-text-tertiary);
  border-radius: 7px;
  transition: all .16s ease;
}
.viewer-tabs :deep(.el-tabs__item.is-active) {
  color: var(--af-primary);
  background: #fff;
  box-shadow: 0 1px 3px rgba(23, 27, 38, .1);
}
.viewer-tabs :deep(.el-tabs__active-bar) { display: none; }
.toolbar-right { display: flex; align-items: center; gap: 8px; }
.toolbar-action {
  color: var(--af-primary);
  background: var(--af-primary-lighter);
  border-radius: 8px;
  padding: 6px 12px;
}
.toolbar-action:hover { background: var(--af-primary-light); }
.tree-toggle { display: none; }
.tree-mask { display: none; }
.viewer-content { flex: 1; overflow-y: auto; min-height: 0; }
.viewer-toc {
  flex-shrink: 0;
  overflow: hidden;
  border: 1px solid var(--af-border);
  border-radius: var(--af-radius-lg);
  background: var(--af-bg);
  box-shadow: var(--af-shadow-sm);
}

@media (max-width: 768px) {
  .tree-toggle { display: inline-flex; margin-right: 2px; }
  .viewer-body { padding: 0; gap: 0; }
  .viewer-sidebar {
    position: absolute;
    top: 8px;
    bottom: 8px;
    left: 8px;
    width: 286px;
    max-width: 84vw;
    transform: translateX(-100%);
    transition: transform .22s ease;
    z-index: 40;
    border-radius: 16px;
    box-shadow: var(--af-shadow-lg);
  }
  .viewer-sidebar.mobile-open { transform: translateX(0); }
  .tree-mask {
    display: block;
    position: absolute;
    inset: 0;
    background: rgba(23, 27, 38, .38);
    backdrop-filter: blur(2px);
    z-index: 35;
  }
  .viewer-main { border: 0; border-radius: 0; box-shadow: none; }
  .viewer-toolbar { padding: 0 12px; height: 54px; }
  .toolbar-action span { display: none; }
}
</style>
