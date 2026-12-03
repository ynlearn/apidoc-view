<template>
  <el-dialog
    v-model="visible"
    title="导入文档"
    width="640px"
    :close-on-click-modal="false"
  >
    <el-tabs v-model="activeTab">
      <el-tab-pane label="URL 导入" name="url">
        <el-form label-position="top">
          <el-form-item label="文档 URL（将经服务端安全校验后拉取）">
            <el-input v-model="url" placeholder="https://example.com/openapi.json 或 .../guide.md" />
          </el-form-item>
          <p class="import-tip">支持 OpenAPI 3.0（.json / .yaml）与 Markdown（.md）。</p>
        </el-form>
      </el-tab-pane>

      <el-tab-pane label="粘贴内容" name="paste">
        <el-form label-position="top">
          <el-form-item label="格式">
            <el-radio-group v-model="pasteFormat">
              <el-radio-button value="json">JSON</el-radio-button>
              <el-radio-button value="yaml">YAML</el-radio-button>
              <el-radio-button value="markdown">Markdown</el-radio-button>
            </el-radio-group>
          </el-form-item>
          <el-form-item :label="pasteFormat === 'markdown' ? 'Markdown 内容' : '文档内容'">
            <el-input
              v-if="pasteFormat === 'markdown'"
              v-model="pasteContent"
              type="textarea"
              :rows="12"
              resize="vertical"
              placeholder="# 文档标题&#10;&#10;支持标题、列表、表格、代码块等常用语法"
            />
            <CodeEditor v-else v-model="pasteContent" height="260px" />
          </el-form-item>
        </el-form>
      </el-tab-pane>

      <el-tab-pane label="上传文件" name="file">
        <el-upload
          ref="uploadRef"
          drag
          :auto-upload="false"
          :limit="1"
          accept=".json,.yaml,.yml,.md,.markdown"
          :on-change="onFileChange"
        >
          <el-icon class="el-icon--upload"><UploadFilled /></el-icon>
          <div class="el-upload__text">拖拽文件到此处，或 <em>点击选择</em></div>
          <template #tip>
            <div class="el-upload__tip">
              支持 .json / .yaml / .yml / .md / .markdown，最大 5MB
            </div>
          </template>
        </el-upload>
      </el-tab-pane>
    </el-tabs>

    <div class="import-group">
      <el-form label-position="top">
        <el-form-item label="归属分组（可选）">
          <el-select
            v-model="targetGroup"
            filterable
            allow-create
            clearable
            default-first-option
            :disabled="groupDisabled"
            :placeholder="groupDisabled ? 'Markdown 文档无需分组' : '留空则按 OpenAPI tags 自动分组'"
            class="import-group-select"
          >
            <el-option v-for="name in groupNames" :key="name" :label="name" :value="name" />
          </el-select>
        </el-form-item>
        <p class="import-tip">
          <template v-if="groupDisabled">
            Markdown 文档没有接口概念，不参与分组。
          </template>
          <template v-else>
            指定后本次导入的所有接口都会挂到该分组；分组是本系统的展示归类，相当于 OpenAPI 的 tags[0]。
          </template>
        </p>
      </el-form>
    </div>

    <template #footer>
      <el-button @click="visible = false">取消</el-button>
      <el-button type="primary" :loading="loading" @click="onImport">导入</el-button>
    </template>
  </el-dialog>
</template>

<script setup lang="ts">
import { ref, computed, watch, defineAsyncComponent } from 'vue';
import { UploadFilled } from '@element-plus/icons-vue';
import { ElMessage } from 'element-plus';
import type { UploadFile, UploadInstance } from 'element-plus';
import type { DocumentFormat } from '@openapi-view/shared';
// CodeMirror 体积大：与其他使用处保持一致的动态加载策略
const CodeEditor = defineAsyncComponent(() => import('./CodeEditor.vue'));
import { useDocumentsStore } from '../stores/documents';
import { listGroupNames } from '../api/documents';

const props = defineProps<{ modelValue: boolean }>();
const emit = defineEmits<{ 'update:modelValue': [value: boolean] }>();

const docsStore = useDocumentsStore();
const activeTab = ref('url');
const url = ref('');
const pasteFormat = ref<DocumentFormat>('json');
const pasteContent = ref('');
const fileContent = ref('');
const fileFormat = ref<DocumentFormat>('json');
const loading = ref(false);
const groupNames = ref<string[]>([]);
const targetGroup = ref('');
const uploadRef = ref<UploadInstance>();

const visible = computed({
  get: () => props.modelValue,
  set: (v) => emit('update:modelValue', v),
});

/**
 * Markdown 没有接口概念，分组对它无意义。
 * 但区块不能整块消失 —— 消失会让人以为「这个 tab 不支持分组」，所以改成可见但禁用。
 */
const groupDisabled = computed(() => {
  if (activeTab.value === 'paste') return pasteFormat.value === 'markdown';
  if (activeTab.value === 'file') return fileFormat.value === 'markdown';
  return false;
});

watch(groupDisabled, (disabled) => {
  if (disabled) targetGroup.value = '';
});

watch(visible, async (open) => {
  if (!open) return;
  // 每次打开都彻底重置：上次的文件内容/格式若残留，「点导入却导进旧文件」很难查
  activeTab.value = 'url';
  url.value = '';
  pasteContent.value = '';
  pasteFormat.value = 'json';
  fileContent.value = '';
  fileFormat.value = 'json';
  targetGroup.value = '';
  uploadRef.value?.clearFiles();
  try {
    groupNames.value = await listGroupNames();
  } catch {
    groupNames.value = [];
  }
});

/** 按扩展名判断格式；认不出的按 YAML 交给服务端报错，比静默猜错强 */
function detectFileFormat(name: string): DocumentFormat {
  const lower = name.toLowerCase();
  if (lower.endsWith('.json')) return 'json';
  if (lower.endsWith('.md') || lower.endsWith('.markdown')) return 'markdown';
  return 'yaml';
}

function onFileChange(file: UploadFile) {
  const raw = file.raw;
  if (!raw) return;
  fileFormat.value = detectFileFormat(raw.name);
  const reader = new FileReader();
  reader.onload = () => {
    fileContent.value = String(reader.result ?? '');
  };
  reader.readAsText(raw);
}

async function onImport() {
  loading.value = true;
  const group = targetGroup.value.trim() || undefined;
  try {
    if (activeTab.value === 'url') {
      if (!url.value.trim()) {
        ElMessage.warning('请输入文档 URL');
        return;
      }
      await docsStore.importFromUrl(url.value.trim(), group);
    } else if (activeTab.value === 'paste') {
      if (!pasteContent.value.trim()) {
        ElMessage.warning('请粘贴文档内容');
        return;
      }
      await docsStore.addDocument({
        content: pasteContent.value,
        format: pasteFormat.value,
        sourceType: 'paste',
        targetGroup: pasteFormat.value === 'markdown' ? undefined : group,
      });
    } else {
      if (!fileContent.value.trim()) {
        ElMessage.warning('请选择文件');
        return;
      }
      await docsStore.addDocument({
        content: fileContent.value,
        format: fileFormat.value,
        sourceType: 'file',
        targetGroup: fileFormat.value === 'markdown' ? undefined : group,
      });
    }
    ElMessage.success('导入成功');
    visible.value = false;
    // 重置
    url.value = '';
    pasteContent.value = '';
    fileContent.value = '';
    targetGroup.value = '';
  } catch {
    // 错误已由 axios 拦截器提示
  } finally {
    loading.value = false;
  }
}
</script>

<style scoped>
.import-tip {
  margin: 0;
  font-size: 12px;
  color: var(--af-text-tertiary);
}
.import-group {
  margin-top: 12px;
  padding-top: 12px;
  border-top: 1px dashed var(--af-border);
}
.import-group-select { width: 100%; }
.import-tip { line-height: 1.7; }
:deep(.el-upload-dragger) {
  border-radius: 12px;
  border: 1.5px dashed #d9dce8;
  background: #fafbfe;
  transition: all .16s ease;
}
:deep(.el-upload-dragger:hover) {
  border-color: var(--af-primary);
  background: var(--af-primary-lighter);
}
:deep(.el-upload-dragger .el-icon--upload) { color: var(--af-primary); }
</style>
