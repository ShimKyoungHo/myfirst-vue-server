<template>
  <div class="container-sm mt-3 border border-2 p-1" style="max-width: 600px">
    <div class="bss-background p-1">
      <div class="mt-3 d-flex justify-content-center" style="height: 230px;">
        <span class="text-center text-danger fs-1 fw-bold mt-4">SKALA STOCK Market</span>
      </div>
      <div class="row bg-info-subtle p-2 m-1" style="opacity: 95%;">
        <div class="col">
          <InlineInput label="플레이어ID" class="mb-1" type="text" placeholder="플레이어ID" v-model="playerId" />
          <InlineInput label="비밀번호" class="mb-1" type="password" placeholder="비밀번호" v-model="playerPassword" />
        </div>

        <div class="d-flex justify-content-end">
          <button v-if="isNewPlayer" class="btn btn-primary btn-sm" :disabled="!isFormValid" @click="onSubmit">회원가입</button>
          <button v-else class="btn btn-primary btn-sm":disabled="!isFormValid" @click="onSubmit">로그인</button>

        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { useRouter } from 'vue-router'
import apiCall from '@/scripts/api-call'
import { storePlayer } from '@/scripts/store-player'
import { notifyInfo } from '@/scripts/store-popups'

const router = useRouter()

const playerId = ref('')
const playerPassword = ref('')
const playerMoney = ref('')     // (회원가입 시 필요하다면 사용)
const isNewPlayer = ref(false)

// const login = async () => {
//   const url = "api/players/login"
//   const requestBody = {
//     playerId: playerId.value,
//     playerPassword: playerPassword.value
//   }
//   const response = await apiCall.post(url, null, requestBody)
//   if(response.result === 0) {
//     storePlayer(response.body)
//     router.push('/stock')
//   } else {
//       isNewPlayer.value = true
//   }
// }

// const signup = async () => {
//   const url = "api/players"
//   const requestBody = {
//     playerId: playerId.value,
//     playerPassword: playerPassword.value,
//     playerMoney: 0
    
//   }
//     const response = await apiCall.post(url, null, requestBody)
//   if(response.result === 0) {
//     //화면 전환
//   } else {
//       isNewPlayer.value = true
//   }
  
// }

const idError = computed(() =>
  playerId.value.trim() === '' ? '아이디를 입력하세요.' : ''
)
const pwError = computed(() =>
  playerPassword.value.trim() === '' ? '비밀번호를 입력하세요.' : ''
)

const isFormValid = computed(() => !(idError.value || pwError.value))

async function onSubmit() {
  if (!isFormValid.value) {
    notifyInfo('입력값을 확인하세요.')
    return
  }

  const url = isNewPlayer.value ? '/api/players' : '/api/players/login'
  const body = {
    playerId: playerId.value.trim(),
    playerPassword: playerPassword.value
    // playerMoney: Number(playerMoney.value || 0)  // 회원가입 시 필요하면 주석 해제
  }

  const res = await apiCall.post(url, null, body)

  if (res?.result === apiCall.Response.SUCCESS) {
    storePlayer(res.body)   // { playerId, playerMoney, ... } 형태 가정
    router.push('/stock')
  } else {
    isNewPlayer.value = !isNewPlayer.value  // 로그인 실패 시 회원가입 모드로 전환
    notifyInfo(res?.message || (isNewPlayer.value ? '회원가입 실패' : '로그인 실패'))
  }
}
</script>

<style scoped>
.bss-background {
  width: 590px;
  height: 380px;
  background-image: url('/logo.png');
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}
</style>
