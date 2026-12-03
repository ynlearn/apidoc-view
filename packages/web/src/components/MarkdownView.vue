<template>
  <article ref="root" class="md-body" v-html="html"></article>
</template>

<script setup lang="ts">
import { computed, nextTick, ref, watch } from 'vue';
import { renderMarkdown, type MarkdownHeading } from '../utils/markdown';

const props = defineProps<{ content: string }>();
const emit = defineEmits<{ headings: [items: MarkdownHeading[]] }>();

const root = ref<HTMLElement>();
const html = computed(() => renderMarkdown(props.content || ''));

/** 渲染完再打锚点：markdown-it 默认不生成 id，这里补上并回传目录 */
function collectHeadings() {
  const el = root.value;
  if (!el) {
    emit('headings', []);
    return;
  }
  const items: MarkdownHeading[] = [];
  el.querySelectorAll<HTMLElement>('h1, h2, h3, h4').forEach((node, index) => {
    if (!node.id) node.id = `md-h-${index + 1}`;
    const label = node.textContent?.trim() ?? '';
    if (label) items.push({ id: node.id, label, level: Number(node.tagName.slice(1)) });
  });
  emit('headings', items);
}

watch(html, () => { nextTick(collectHeadings); }, { immediate: true });
</script>

<style scoped>
.md-body {
  max-width: 860px;
  padding: 36px 44px 96px;
  font-size: 14.5px;
  line-height: 1.88;
  color: var(--af-text);
  word-wrap: break-word;
}
.md-body :deep(h1),
.md-body :deep(h2),
.md-body :deep(h3),
.md-body :deep(h4) {
  margin: 1.6em 0 .6em;
  font-weight: 600;
  line-height: 1.4;
  scroll-margin-top: 16px;
}
.md-body :deep(h1) {
  font-size: 28px;
  margin-top: 0;
  letter-spacing: -.5px;
}
.md-body :deep(h2) {
  position: relative;
  font-size: 20px;
  padding: 0 0 9px 13px;
  border-bottom: 1px solid var(--af-border-light);
}
.md-body :deep(h2::before) {
  content: '';
  position: absolute;
  left: 0;
  top: 5px;
  bottom: 15px;
  width: 3px;
  border-radius: 3px;
  background: var(--af-primary-gradient);
}
.md-body :deep(h3) { font-size: 16.5px; }
.md-body :deep(h4) { font-size: 15px; color: var(--af-text-secondary); }
.md-body :deep(p) { margin: .8em 0; }
.md-body :deep(a) { color: var(--af-primary); }
.md-body :deep(a:hover) { text-decoration: underline; text-underline-offset: 3px; }
.md-body :deep(ul),
.md-body :deep(ol) { padding-left: 1.6em; margin: .7em 0; }
.md-body :deep(li) { margin: .3em 0; }
.md-body :deep(blockquote) {
  margin: 1em 0;
  padding: 10px 18px;
  background: linear-gradient(180deg, #f8f8fd 0%, #f5f6fb 100%);
  border-left: 3px solid var(--af-primary);
  border-radius: 0 10px 10px 0;
  color: var(--af-text-secondary);
}
.md-body :deep(blockquote p) { margin: .3em 0; }
.md-body :deep(code) {
  font-family: var(--af-mono);
  font-size: 12.8px;
  background: #f1efff;
  color: #5546d6;
  padding: 2px 6px;
  border-radius: 5px;
}
.md-body :deep(pre) {
  margin: 1em 0;
  padding: 16px 18px;
  background: var(--af-code-bg);
  border: 1px solid rgba(255, 255, 255, .06);
  border-radius: 10px;
  overflow-x: auto;
  line-height: 1.7;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, .04), 0 6px 18px rgba(20, 24, 36, .12);
}
.md-body :deep(pre code) {
  background: none;
  color: #e6e8f2;
  padding: 0;
  font-size: 12.5px;
}
.md-body :deep(table) {
  border-collapse: separate;
  border-spacing: 0;
  width: 100%;
  margin: 1em 0;
  font-size: 13px;
  display: block;
  overflow-x: auto;
  border: 1px solid var(--af-border-light);
  border-radius: 10px;
}
.md-body :deep(th),
.md-body :deep(td) {
  border: 0;
  border-bottom: 1px solid var(--af-border-light);
  padding: 8px 13px;
  text-align: left;
}
.md-body :deep(th) { background: #f8f9fc; font-weight: 600; }
.md-body :deep(tr:last-child td) { border-bottom: 0; }
.md-body :deep(img) { max-width: 100%; border-radius: 10px; box-shadow: var(--af-shadow-sm); }
.md-body :deep(hr) { border: none; border-top: 1px solid var(--af-border); margin: 1.6em 0; }

@media (max-width: 768px) {
  .md-body {
    padding: 22px 18px 60px;
    font-size: 14px;
  }
  .md-body :deep(h1) { font-size: 24px; }
  .md-body :deep(h2) { font-size: 18px; }
  .md-body :deep(pre) { padding: 13px 14px; }
}
</style>
