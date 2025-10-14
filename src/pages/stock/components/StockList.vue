<script setup>
import { ref, reactive, computed, watch, onMounted } from 'vue'
import apiCall from '@/scripts/api-call'
import { notifyInfo } from '@/scripts/store-popups'

/* ── state ───────────────────────────────────── */
const stockName = ref('')
const stockPrice = ref('')

const table = reactive({
  headers: [
    { label: '주식ID',   value: 'id' },
    { label: '주식명',   value: 'stockName' },
    { label: '주식가격', value: 'stockPrice' },
  ],
  items: [],
})

const page = reactive({
  total: 0,     // 전체 아이템 수
  current: 1,   // 현재 페이지(1-base)
  count: 10,    // 페이지당 개수
})

/* ── API: 목록 조회 ──────────────────────────── */
const getStockList = async () => {
  const offset = page.current - 1
  const res = await apiCall.get(`/api/stocks/list`, null, { offset, count: page.count })

  if (res?.result === apiCall.Response.SUCCESS) {
    const body = res.body ?? {}
    table.items = body.items ?? body.list ?? body.content ?? []
    page.total  = Number(body.total ?? body.totalCount ?? body.totalElements ?? table.items.length)
  } else {
    notifyInfo(res?.message || '주식 목록 조회에 실패했어요.')
  }
}

/* ── API: 주식 추가 ──────────────────────────── */
const formValid = computed(() => {
  const n = Number(stockPrice.value)
  return stockName.value.trim() !== '' && Number.isFinite(n) && n >= 0
})

const addStock = async () => {
  if (!formValid.value) return notifyInfo('주식명/가격을 확인하세요.')

  const payload = {
    stockName: stockName.value.trim(),
    stockPrice: Number(stockPrice.value),
  }
  const res = await apiCall.post(`/api/stocks`, null, payload)

  if (res?.result === apiCall.Response.SUCCESS) {
    stockName.value = ''
    stockPrice.value = ''
    page.current = 1            // 첫 페이지로
    await getStockList()        // 목록 갱신
  } else {
    notifyInfo(res?.message || '주식 추가에 실패했어요.')
  }
}

/* ── reactive & lifecycle (이미지 요구사항) ─── */
watch(() => page.current, getStockList)
watch(() => page.count,   () => { page.current = 1; getStockList() })
onMounted(getStockList)
</script>

<template>
  <div class="row mt-2">
    <span class="fs-4"><i class="bi bi-graph-up m-2"></i>주식목록</span>
  </div>

  <div class="row border-bottom">
    <div class="col d-flex justify-content-end">
      <button class="btn btn-sm btn-primary m-1" @click="getStockList">
        <i class="bi bi-arrow-counterclockwise m-2"></i>갱신
      </button>
    </div>
  </div>

  <div class="row g-2 align-items-center m-2 mt-0">
    <div class="col">
      <!-- 테이블 바인딩 -->
      <ItemsTable :nosetting="true" :headers="table.headers" :items="table.items" />

      <!-- 페이지네이터 바인딩 -->
      <PageNavigator
        v-model:current="page.current"
        v-model:count="page.count"
        :totalCount="page.total"
      />
    </div>
  </div>

  <div class="row g-2 m-2 border-top">
    <div class="col-2 d-flex justify-content-end">
      <label class="col-form-label form-control-sm p-1">주식정보</label>
    </div>
    <div class="col">
      <InlineInput placeholder="주식명" v-model="stockName" />
    </div>
    <div class="col">
      <InlineInput placeholder="주식가격" type="number" v-model="stockPrice" />
    </div>
    <div class="col d-flex justify-content-start">
      <button class="btn btn-sm btn-outline-primary me-2" :disabled="!formValid" @click="addStock">
        주식 추가
      </button>
    </div>
  </div>
</template>
