<template>
  <div>
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px">
      <div style="display:flex;gap:8px;align-items:center">
        <strong style="font-size:16px">{{ title }}</strong>
        <input class="search" v-model="query" placeholder="搜索标签" />
      </div>
      <div style="display:flex;gap:8px;align-items:center">
        <input v-model="tagJump" placeholder="跳转到标签名" style="padding:6px;border-radius:6px;background:rgba(255,255,255,0.02);border:1px solid rgba(255,255,255,0.02);color:var(--text)" />
        <button class="copy-btn" @click="jumpToTag">跳转到标签页</button>
      </div>
    </div>

    <div v-if="invalidStructure" class="card" style="margin-bottom:8px;color:#ff9db3;background:rgba(255,121,198,0.08)">结构校验失败：需要表头 tag,category,post_count,aliases,is_locked,antecedent_alias</div>

    <div class="tags">
      <div
        v-for="row in pagedTags"
        :key="row.tag"
        :class="['tag', { selected: isSelected(row.tag) }]"
        @click="toggle(row.tag)"
      >
        {{ row.tag }} · {{ row.post_count }}
      </div>
    </div>

    <div v-if="filteredRows.length > pageSize" style="display:flex;justify-content:space-between;align-items:center;margin-top:12px;gap:8px">
      <div style="display:flex;gap:8px;align-items:center">
        <button class="copy-btn" @click="prevPage">上一页</button>
        <button class="copy-btn" @click="nextPage">下一页</button>
      </div>
      <div style="display:flex;gap:8px;align-items:center">
        <span style="color:var(--muted)">第 {{ currentPage }} / {{ pageCount }} 页（每页 {{ pageSize }} 个）</span>
        <input v-model.number="gotoPage" placeholder="跳转页码" style="width:80px;padding:6px;border-radius:6px;background:rgba(255,255,255,0.02);border:1px solid rgba(255,255,255,0.02);color:var(--text)" />
        <button class="copy-btn" @click="goToPage">跳转</button>
      </div>
    </div>
  </div>
  </template>

<script lang="ts">
import { defineComponent, onMounted, ref, watch, computed } from 'vue'
import Papa from 'papaparse'

export default defineComponent({
  name: 'TagEditor',
  props: {
    url: { type: String, required: true },
    category: { type: String, required: true },
    // parent provides currently selected tag keys so component is stateless
    selected: { type: Array as () => string[], required: false, default: () => [] },
    minPostCount: { type: Number, required: false, default: 0 },
  },
  emits: ['toggle'],
  setup(props, { emit }) {
    const title = ref(props.category)
    type TagRow = { tag: string; category: number; post_count: number; aliases?: string; is_locked?: number; antecedent_alias?: string }
    const rows = ref<TagRow[]>([])
    const query = ref('')
    const pageSize = ref(30)
    const currentPage = ref(1)
    const gotoPage = ref<number | null>(null)
    const tagJump = ref('')
    const invalidStructure = ref(false)

    function loadCsv() {
      fetch(props.url)
        .then((r) => r.text())
        .then((text) => {
          const required = ['tag','category','post_count','aliases','is_locked','antecedent_alias']

          // First try: parse with header
          const parsed = Papa.parse(text, { header: true, skipEmptyLines: true })
          const fields = (parsed.meta && (parsed.meta as any).fields) || []
          let list: TagRow[] = []
          if (required.every((k) => fields.includes(k))) {
            const data = parsed.data as any[]
            data.forEach((row) => {
              if (!row || !row.tag) return
              const cat = Number(row.category)
              const pc = Number(row.post_count)
              if (Number.isNaN(cat) || Number.isNaN(pc)) return
              list.push({ tag: String(row.tag), category: cat, post_count: pc, aliases: row.aliases, is_locked: Number(row.is_locked) || 0, antecedent_alias: row.antecedent_alias })
            })
            invalidStructure.value = false
          } else {
            // Fallback: try parse as headerless CSV (columns: tag,category,post_count,aliases,is_locked,antecedent_alias)
            const parsed2 = Papa.parse(text, { header: false, skipEmptyLines: true })
            const data2 = parsed2.data as any[]
            data2.forEach((rowArr: any) => {
              if (!rowArr || rowArr.length < 3) return
              const tag = String(rowArr[0] || '').trim()
              const cat = Number(rowArr[1])
              const pc = Number(rowArr[2])
              if (!tag || Number.isNaN(cat) || Number.isNaN(pc)) return
              const aliases = rowArr[3] || ''
              const is_locked = rowArr[4] ? Number(rowArr[4]) : 0
              const antecedent_alias = rowArr[5] || ''
              list.push({ tag, category: cat, post_count: pc, aliases, is_locked, antecedent_alias })
            })
            // If we parsed something, treat as valid structure
            invalidStructure.value = list.length === 0
          }

          rows.value = list
        })
        .catch(() => {
          rows.value = []
        })
    }

    onMounted(() => loadCsv())

    watch(() => props.url, () => {
      loadCsv()
    })

    function toggle(tag: string) {
      emit('toggle', { tag, category: props.category })
    }

    function isSelected(tag: string) {
      return props.selected.includes(tag)
    }

    const filteredRows = ref<TagRow[]>([])

    function catCodeFromTab(tab: string): number | null {
      if (tab === 'general') return 0
      if (tab === 'artists') return 1
      if (tab === 'characters') return 4
      return null
    }

    watch([rows, query, () => props.category, () => props.minPostCount], () => {
      const q = query.value.trim().toLowerCase()
      const catCode = catCodeFromTab(props.category)
      let filtered = rows.value
      if (catCode !== null) filtered = filtered.filter((r) => r.category === catCode)
      if (props.minPostCount) filtered = filtered.filter((r) => r.post_count >= props.minPostCount)
      if (q) filtered = filtered.filter((r) => r.tag.toLowerCase().includes(q) || (r.aliases || '').toLowerCase().includes(q))
      filteredRows.value = filtered
      currentPage.value = 1
    }, { immediate: true })

    const pageCount = computed(() => Math.max(1, Math.ceil(filteredRows.value.length / pageSize.value)))

    const pagedTags = computed(() => {
      const start = (currentPage.value - 1) * pageSize.value
      return filteredRows.value.slice(start, start + pageSize.value)
    })

    function prevPage() {
      if (currentPage.value > 1) currentPage.value -= 1
    }

    function nextPage() {
      if (currentPage.value < pageCount.value) currentPage.value += 1
    }

    function goToPage() {
      if (!gotoPage.value) return
      const p = Math.min(Math.max(1, Math.floor(gotoPage.value)), pageCount.value)
      currentPage.value = p
    }

    function jumpToTag() {
      const t = tagJump.value.trim()
      if (!t) return
      const idx = filteredTags.value.findIndex((x) => x === t)
      if (idx === -1) {
        // try partial match
        const pi = filteredTags.value.findIndex((x) => x.toLowerCase().includes(t.toLowerCase()))
        if (pi === -1) return
        currentPage.value = Math.floor(pi / pageSize.value) + 1
      } else {
        currentPage.value = Math.floor(idx / pageSize.value) + 1
      }
    }

    return { title, query, toggle, isSelected, filteredRows, pagedTags, pageSize, currentPage, pageCount, prevPage, nextPage, gotoPage, goToPage, tagJump, jumpToTag, invalidStructure }
  },
})
</script>
