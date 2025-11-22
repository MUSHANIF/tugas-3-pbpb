<script setup lang="ts">
import { ref, onMounted } from 'vue'
const apiData = ref<any>(null)
const loading = ref(false)
const getApi = async () => {
  const response = await fetch('https://api.coinlore.net/api/tickers/')
  const data = await response.json()
  return data
}

const refresh = async () => {
  loading.value = true
  const data = await getApi()
  apiData.value = data
  loading.value = false 
  console.log(apiData.value.data)
}
onMounted(async () => {
  const data = await getApi()
  apiData.value = data
  console.log(apiData.value.data)
})
defineProps<{ msg: string }>()

const count = ref(0)
</script>

<template>
  <div class="flex justify-center my-5">
    <button @click="refresh" class="bg-blue-800 text-white px-4 py-2 rounded">Refresh</button>
  </div>
  <div class="" v-if="loading == true">
    <p class="text-center text-lg font-semibold">Loading...</p>
  </div>
  <div class="w-full  bg-gray-50 text-center" v-else>   
   <div class="">
     <table class="p-5 w-full">
      <tbody>
        <tr class="border text-center bg-yellow-100 border-yellow-400 " v-for="value in apiData?.data" :key="value.id">
          <td class="p-3"><div class="flex flex-col gap-2">
            <span>Rank</span><span class="text-xl font-semibold">{{ value.rank }}</span>
          </div></td>
          <td class="p-3">
            <div class="flex flex-col gap-2">
            <span>{{ value.name }}</span><span class="text-xl font-semibold">{{ value.symbol }}</span>
          </div>
          </td>
           <td class="p-3">
            <div class="flex flex-col gap-2">
            <span>USD</span><span class="text-lg font-semibold">{{ value.price_usd }}</span>
          </div>
          </td>
        </tr>
      </tbody>
    </table>
   </div>
    </div>
 <!-- {{ apiData }} -->
</template>

<style scoped>
.read-the-docs {
  color: #888;
}
</style>
