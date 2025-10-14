<script setup>
import { ref, reactive, computed, watch, onMounted } from 'vue'
import apiCall from '@/scripts/api-call'
import { usePlayer, storePlayer } from '@/scripts/store-player'
import { notifyInfo } from '@/scripts/store-popups'

/* ── 상태 정의 ───────────────────────────────────────── */
const stockId = ref('')
const stockQuantity = ref('')
const playerMoney = ref('')   // 서버에서 조회해서 채움

const table = reactive({
  headers: [
    { label: '주식ID',   value: 'stockId' },
    { label: '주식명',   value: 'stockName' },
    { label: '주식가격', value: 'stockPrice' },
    { label: '보유수량', value: 'quantity' },
  ],
  items: [],
})

// 로그인된 플레이어 (세션 저장소 기반)
const player = usePlayer() // { playerId, playerMoney }

/* ── 유효성 및 보조 로직 ─────────────────────────────── */
const qtyNumber = computed(() => Number(stockQuantity.value || 0))
const canTrade  = computed(() =>
  stockId.value.trim() !== '' && Number.isFinite(qtyNumber.value) && qtyNumber.value > 0
)

// 숫자만 입력 (선택)
watch(stockQuantity, (v) => {
  if (typeof v === 'string') {
    const cleaned = v.replace(/[^\d]/g, '')
    if (cleaned !== v) stockQuantity.value = cleaned
  }
})

const displayMoney = computed(() => {
  const n = Number(playerMoney.value || 0)
  return new Intl.NumberFormat('ko-KR').format(n) + '원'
})
const playerInitial = computed(() => (player.playerId?.[0] || '?').toUpperCase())
const holdingsCount = computed(() => table.items.length)

/* ── 플레이어 정보 조회: GET /api/players/:playerId ─── */
const getPlayerInfo = async () => {
  if (!player?.playerId) {
    notifyInfo('로그인이 필요합니다.')
    return
  }
  const url = `/api/players/${encodeURIComponent(player.playerId)}`
  const res = await apiCall.get(url, null, null)

  if (res?.result === apiCall.Response.SUCCESS) {
    const body = res.body ?? res.data ?? {}

    // 보유 현금
    const money =
      body.playerMoney ?? body.money ?? body.cash ?? player.playerMoney ?? 0
    playerMoney.value = String(money)

    // 스토어에도 최신 금액 반영(선택)
    try { storePlayer({ playerId: player.playerId, playerMoney: money }) } catch {}

    // 보유 주식 목록
    const items = body.items ?? body.stocks ?? body.holdings ?? []
    table.items = items
  } else {
    notifyInfo(res?.message || '플레이어 정보를 불러오지 못했습니다.')
  }
}

/* ── 주식 구매: POST /api/players/buy ───────────────── */
const buyPlayerStock = async () => {
  if (!canTrade.value) return notifyInfo('주식ID와 수량을 확인하세요.')
  const payload = {
    playerId: player.playerId,
    stockId: stockId.value.trim(),
    stockQuantity: qtyNumber.value,
  }
  const res = await apiCall.post(`/api/players/buy`, null, payload)
  if (res?.result === apiCall.Response.SUCCESS) {
    // 입력 초기화 및 최신 정보 재조회
    stockId.value = ''
    stockQuantity.value = ''
    await getPlayerInfo()
  } else {
    notifyInfo(res?.message || '주식 구매에 실패했습니다.')
  }
}

/* ── 주식 판매: POST /api/players/sell ──────────────── */
const sellPlayerStock = async () => {
  if (!canTrade.value) return notifyInfo('주식ID와 수량을 확인하세요.')
  const payload = {
    playerId: player.playerId,
    stockId: stockId.value.trim(),
    stockQuantity: qtyNumber.value,
  }
  const res = await apiCall.post(`/api/players/sell`, null, payload)
  if (res?.result === apiCall.Response.SUCCESS) {
    stockId.value = ''
    stockQuantity.value = ''
    await getPlayerInfo()
  } else {
    notifyInfo(res?.message || '주식 판매에 실패했습니다.')
  }
}

/* ── 최초 마운트 시 플레이어 정보 조회 ──────────────── */
onMounted(getPlayerInfo)
</script>

<template>
  <div class="page-bg py-3">
    <!-- 헤더 카드 -->
    <div class="card glass-card shadow-lg border-0 rounded-4 mb-3">
      <div class="card-body d-flex align-items-center gap-3">
        <div class="avatar-gradient">{{ playerInitial }}</div>

        <div class="flex-grow-1">
          <div class="d-flex justify-content-between align-items-center">
            <div>
              <h5 class="mb-0 fw-semibold">
                {{ player.playerId || '게스트' }} <span class="text-muted fw-normal">플레이어</span>
              </h5>
              <div class="small text-muted mt-1">
                보유금액
                <span class="badge bg-success-subtle text-success border ms-1">{{ displayMoney }}</span>
                <span class="badge bg-secondary-subtle text-secondary border ms-1">보유종목 {{ holdingsCount }}</span>
              </div>
            </div>

            <button class="btn btn-sm btn-gradient" @click="getPlayerInfo">
              <i class="bi bi-arrow-repeat me-1"></i>갱신
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- 보유 주식 -->
    <div class="card glass-card shadow-sm border-0 rounded-4 mb-3">
      <div class="card-header bg-transparent border-0 px-3 pt-3">
        <h6 class="mb-0 fw-semibold"><i class="bi bi-briefcase me-2"></i>보유 주식</h6>
      </div>
      <div class="card-body pt-2 px-2">
        <ItemsTable :nosetting="true" :headers="table.headers" :items="table.items" />
      </div>
    </div>

    <!-- 거래 영역 -->
    <div class="card glass-card shadow-sm border-0 rounded-4">
      <div class="card-header bg-transparent border-0 px-3 pt-3">
        <h6 class="mb-0 fw-semibold"><i class="bi bi-cash-coin me-2"></i>거래</h6>
      </div>
      <div class="card-body">
        <div class="row g-2">
          <div class="col-12 col-md-4">
            <InlineInput placeholder="주식ID" v-model="stockId" />
          </div>
          <div class="col-12 col-md-4">
            <InlineInput placeholder="주식수량" type="number" v-model="stockQuantity" />
          </div>
          <div class="col-12 col-md-4 d-flex gap-2">
            <button class="btn btn-gradient flex-grow-1" :disabled="!canTrade" @click="buyPlayerStock">
              <i class="bi bi-cart-plus me-1"></i>구매
            </button>
            <button class="btn btn-outline-gradient flex-grow-1" :disabled="!canTrade" @click="sellPlayerStock">
              <i class="bi bi-bag-dash me-1"></i>판매
            </button>
          </div>
        </div>

        <!-- 읽기 전용 정보(선택) -->
        <div class="row g-2 mt-3">
          <div class="col-12 col-md-6">
            <InlineInput class="w-100" label="플레이어ID" :disabled="true" v-model="player.playerId" />
          </div>
          <div class="col-12 col-md-6">
            <InlineInput class="w-100" label="보유금액" :disabled="true" v-model="playerMoney" />
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* 배경 */
.page-bg {
  background:
    radial-gradient(1200px 500px at 10% -10%, #e0f2fe 0, transparent 60%),
    radial-gradient(900px 400px at 110% 10%, #e9d5ff 0, transparent 60%),
    linear-gradient(180deg, #ffffff, #f8fafc 70%);
  min-height: 100%;
}

/* 유리 카드 느낌 */
.glass-card {
  background: rgba(255, 255, 255, .7);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  border: 1px solid rgba(255, 255, 255, .5);
}

/* 아바타 원형 */
.avatar-gradient {
  width: 48px;
  height: 48px;
  border-radius: 9999px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  color: #fff;
  background: linear-gradient(135deg, #4f46e5, #06b6d4);
}

/* 버튼 스타일 */
.btn-gradient {
  background: linear-gradient(135deg, #4f46e5, #06b6d4);
  color: #fff;
  border: none;
}
.btn-gradient:disabled {
  opacity: .6;
}
.btn-outline-gradient {
  color: #0ea5e9;
  border: 1px solid rgba(14,165,233,.4);
  background: rgba(14,165,233,.05);
}
.btn-outline-gradient:hover {
  color: #fff;
  background: linear-gradient(135deg, #06b6d4, #4f46e5);
  border-color: transparent;
}
</style>