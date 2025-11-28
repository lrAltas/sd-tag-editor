<template>
  <div class="container">
    <div class="card">
      <div class="header">
        <h1>SD Tag Editor</h1>
        <small style="color:var(--muted)">轻量 · 二次元 风格 · Vue 3</small>
      </div>

      <div class="tabs">
        <div
          v-for="tab in tabs"
          :key="tab.key"
          :class="['tab', { active: currentTab === tab.key }]"
          @click="currentTab = tab.key"
        >
          {{ tab.label }}
        </div>
        <div style="margin-left:auto"></div>
        <button class="copy-btn" @click="openSettings">全局设置</button>
      </div>
      <div v-if="showSettings" class="modal-overlay" @click.self="closeSettings">
        <div class="modal">
          <div class="modal-header">
            <div class="modal-title">全局设置</div>
            <div class="modal-actions">
              <button class="copy-btn" @click="closeSettings">关闭</button>
            </div>
          </div>
          <div style="display:flex;flex-wrap:wrap;gap:12px;align-items:center">
            <div>
              <label style="color:var(--muted)">最小强度（post_count ≥）</label>
              <input type="number" v-model.number="minPostCount" min="0" step="100" class="search" style="margin-left:8px;width:160px" />
            </div>
            <div>
              <label style="color:var(--muted)">数据文件</label>
              <select v-model="activeFile" @change="onChangeDataFile" class="search" style="margin-left:8px;min-width:240px">
                <option v-for="f in availableFiles" :key="f" :value="f">{{ f }}</option>
              </select>
            </div>
            <div style="color:var(--muted)">
              来源：{{ usingUserFiles ? '用户文件（tags/）' : '示例文件（public/tags/）' }}
            </div>
            <div v-if="!usingUserFiles" style="color:#ff9db3">未检测到符合标准的用户 tags 文件，已加载示例</div>
          </div>
        </div>
      </div>

      <TagEditor
        v-if="currentTab"
        :url="getActiveUrl()"
        :category="currentTab"
        :selected="selectedTagsForCurrentTab"
        :minPostCount="minPostCount"
        @toggle="handleToggle"
      />

      <div class="selected-list card" style="margin-top:12px">
        <strong>已选标签（可调权重/删除）：</strong>
        <div v-if="selectedKeys.length === 0" style="color:var(--muted);margin-top:8px">(尚未选择)</div>
        <div v-else style="margin-top:8px;display:flex;flex-direction:column;gap:8px">
          <div v-for="key in selectedKeys" :key="key" draggable="true" class="selected-item" @dragstart="onDragStart(key, $event)" @dragend="onDragEnd" @dragover.prevent="onDragOver($event)" @drop.prevent="onDrop(key)" style="display:flex;align-items:center;gap:8px;justify-content:space-between">
            <template v-if="selectedMap[key]">
            <div style="display:flex;gap:8px;align-items:center">
              <div style="padding:6px 10px;background:rgba(255,255,255,0.03);border-radius:6px">{{ selectedMap[key].tag }}</div>
              <div style="color:var(--muted)">({{ selectedMap[key].category }})</div>
              <div style="color:var(--muted)">权重: {{ selectedMap[key].weight.toFixed(1) }}</div>
            </div>
            <div style="display:flex;gap:6px;align-items:center">
              <div style="display:flex;gap:6px;align-items:center">
                <button class="copy-btn" @click="toggleSettings(key)">设置</button>
                <div v-if="selectedSettingsOpen[key]" style="display:flex;gap:6px;align-items:center;background:rgba(255,255,255,0.02);padding:6px;border-radius:6px">
                  <button class="copy-btn" @click="weightUp(key)">+0.1</button>
                  <button class="copy-btn" @click="weightDown(key)">-0.1</button>
                  <button class="copy-btn" @click="toggleSelectedSymbol(key)">符号: {{ selectedSymbol[key] === '(' ? '()' : '{}' }}</button>
                  <button class="copy-btn" @click="addSymbol(key)">+ 符号</button>
                  <button class="copy-btn" @click="removeSymbol(key)">- 符号</button>
                </div>
              </div>
              <button class="copy-btn" @click="removeTag(key)" style="background:#b33">删除</button>
            </div>
            </template>
          </div>
        </div>

        <div style="margin-top:12px;display:flex;gap:8px;align-items:center">
          <button v-if="selectedKeys.length > 0" class="copy-btn" @click="copyPlainText">复制</button>
        </div>

        <div style="margin-top:12px">
          <strong>标签输出：</strong>
          <div style="margin-top:8px;color:var(--muted)">{{ selectedKeys.map(k => selectedMap[k]).filter(Boolean).map(it => formatWithSymbols(it.tag, it.symbols, it.weight)).join(', ') }}</div>
        </div>
      </div>
    </div>
  </div>
  <div v-if="toast" class="toast">{{ toast }}</div>
</template>

<script lang="ts">
import { defineComponent, ref, computed } from 'vue'
import TagEditor from './components/TagEditor.vue'

export default defineComponent({
  components: { TagEditor },
  setup() {
    const tabs = [
      { key: 'general', label: '通用 Tag' },
      { key: 'artists', label: '画师 Tag' },
      { key: 'characters', label: '角色 Tag' },
    ]
    const currentTab = ref('general')
    const showSettings = ref(false)
    const minPostCount = ref(0)
    const availableFiles = ref<string[]>([])
    const usingUserFiles = ref(false)
    const activeFile = ref('')

    // selectedMap stores key -> { tag, category, weight, symbols }
    const selectedMap = ref<Record<string, { tag: string; category: string; weight: number; symbols: string[] }>>({})
    // order of selected keys
    const selectedOrder = ref<string[]>([])
    const draggedKey = ref<string | null>(null)
    const toast = ref('')
    const selectedSettingsOpen = ref<Record<string, boolean>>({})
    const selectedSymbol = ref<Record<string, '(' | '{'>>({})

    function showToast(msg: string, ms = 1500) {
      toast.value = msg
      setTimeout(() => (toast.value = ''), ms)
    }

    async function loadFileList() {
      // 优先通过开发中间件获取用户 tags 目录下的有效 CSV 列表
      try {
        const res = await fetch('/tags/_list')
        if (res.ok) {
          const arr = await res.json()
          if (Array.isArray(arr) && arr.length) {
            availableFiles.value = arr
            usingUserFiles.value = true
            activeFile.value = arr[0]
            return
          }
        }
      } catch {}

      // 回退到内置样例清单（生产环境或无有效用户文件时）
      try {
        const res2 = await fetch('/tags/list.json')
        if (res2.ok) {
          const arr2 = await res2.json()
          if (Array.isArray(arr2) && arr2.length) {
            availableFiles.value = arr2
            usingUserFiles.value = false
            activeFile.value = arr2[0]
            return
          }
        }
      } catch {}
    }

    function getActiveUrl() {
      return activeFile.value ? `/tags/${activeFile.value}` : ''
    }

    function onChangeDataFile() {
      // 切换数据文件时，清空已选，保留顺序结构
      selectedOrder.value = []
      for (const k of Object.keys(selectedMap.value)) delete selectedMap.value[k]
    }

    function openSettings(){ showSettings.value = true }
    function closeSettings(){ showSettings.value = false }

    function handleToggle(payload: { tag: string; category: string }) {
      const key = `${payload.category}::${payload.tag}`
      if (selectedMap.value[key]) {
        delete selectedMap.value[key]
        const idx = selectedOrder.value.indexOf(key)
        if (idx >= 0) selectedOrder.value.splice(idx, 1)
        delete selectedSettingsOpen.value[key]
      } else {
        selectedMap.value[key] = { tag: payload.tag, category: payload.category, weight: 1, symbols: [] }
        selectedOrder.value.push(key)
        selectedSettingsOpen.value[key] = false
        selectedSymbol.value[key] = '{'
      }
    }

    function weightUp(key: string) {
      if (selectedMap.value[key]) {
        selectedMap.value[key].weight = Math.round((selectedMap.value[key].weight + 0.1) * 10) / 10
      }
    }

    function weightDown(key: string) {
      if (selectedMap.value[key]) {
        selectedMap.value[key].weight = Math.round((selectedMap.value[key].weight - 0.1) * 10) / 10
      }
    }

    function setWeight(key: string, value: number) {
      if (selectedMap.value[key]) selectedMap.value[key].weight = Math.round(value * 10) / 10
    }

    function addSymbol(key: string, sym?: '(' | '{') {
      if (!selectedMap.value[key]) return
      const s = sym ?? selectedSymbol.value[key] ?? '{'
      selectedMap.value[key].symbols.push(s)
    }

    function removeSymbol(key: string) {
      if (!selectedMap.value[key]) return
      selectedMap.value[key].symbols.pop()
    }

    function toggleSelectedSymbol(key: string) {
      if (!selectedSymbol.value[key]) selectedSymbol.value[key] = '{'
      selectedSymbol.value[key] = selectedSymbol.value[key] === '{' ? '(' : '{'
    }

    function removeTag(key: string) {
      if (selectedMap.value[key]) delete selectedMap.value[key]
      const idx = selectedOrder.value.indexOf(key)
      if (idx >= 0) selectedOrder.value.splice(idx, 1)
      delete selectedSettingsOpen.value[key]
    }

    function formatWithSymbols(tag: string, symbols: string[], weight: number) {
      // If weight !== 1, include weight inside the innermost content, e.g. {tag:0.8}
      const base = weight !== 1 ? `${tag}:${weight.toFixed(1)}` : tag
      // apply symbols: first item in symbols array is outermost
      let s = base
      symbols.forEach((sym) => {
        if (sym === '(') s = `(${s})`
        else s = `{${s}}`
      })
      return s
    }

    function copyPlainText() {
      const text = selectedOrder.value
        .map((k) => selectedMap.value[k])
        .filter(Boolean)
        .map((it) => formatWithSymbols(it.tag, it.symbols, it.weight))
        .join(', ')
      navigator.clipboard?.writeText(text)
      showToast('已复制')
    }

    function copySelectedVisual() { /* 已不使用，仅保留以防需求变化 */ }

    const selectedKeys = computed(() => selectedOrder.value)

    const selectedTagsForCurrentTab = computed(() =>
      selectedOrder.value
        .map((k) => selectedMap.value[k])
        .filter(Boolean)
        .filter((it) => it.category === currentTab.value)
        .map((it) => it.tag)
    )

    // drag handlers for order
    function onDragStart(key: string, ev: DragEvent) {
      draggedKey.value = key
      try {
        ev.dataTransfer?.setData('text/plain', key)
        ev.dataTransfer!.effectAllowed = 'move'
      } catch (e) {}
    }

    function onDrop(targetKey: string) {
      const dk = draggedKey.value
      if (!dk || dk === targetKey) return
      const from = selectedOrder.value.indexOf(dk)
      const to = selectedOrder.value.indexOf(targetKey)
      if (from === -1 || to === -1) return
      // remove from
      selectedOrder.value.splice(from, 1)
      // insert before 'to'
      const insertAt = to < 0 ? selectedOrder.value.length : to
      selectedOrder.value.splice(insertAt, 0, dk)
      draggedKey.value = null
    }

    function onDragOver(ev: DragEvent) {
      ev.preventDefault()
    }

    function onDragEnd() {
      draggedKey.value = null
    }

    function toggleSettings(key: string) {
      selectedSettingsOpen.value[key] = !selectedSettingsOpen.value[key]
    }

    loadFileList()

    return {
      tabs,
      currentTab,
      showSettings,
      minPostCount,
      availableFiles,
      usingUserFiles,
      activeFile,
      getActiveUrl,
      onChangeDataFile,
      openSettings,
      closeSettings,
      selectedMap,
      handleToggle,
      weightUp,
      weightDown,
      setWeight,
      addSymbol,
      removeSymbol,
      removeTag,
      copyPlainText,
      copySelectedVisual,
      selectedKeys,
      selectedTagsForCurrentTab,
      onDragStart,
      onDrop,
      onDragOver,
      onDragEnd,
      toggleSettings,
      selectedSettingsOpen,
      selectedSymbol,
      toggleSelectedSymbol,
      formatWithSymbols,
      toast,
    }
  },
})
</script>
