<!--<script setup>-->

<!--import { useCoinsStore } from "../store/coinsStore";-->
<!--import { ref, computed } from "vue";-->
<!--const coinStore = useCoinsStore();-->



<!--// promenliva za sortiranje-->
<!--const sortBy = ref(null);-->

<!--const sortedCoins = computed(() => {-->
<!--  if (!sortBy.value) {-->
<!--    // aku nemat sortiranje da se vratit originalnata lista]-->
<!--    return coinStore.coinDataTop50;-->
<!--  }-->


<!--  const coinsCopy = [...coinStore.coinDataTop50];-->

<!--  if (sortBy.value === "change") {-->
<!--    return coinsCopy.sort((a, b) => b.changePercent24Hr - a.changePercent24Hr);-->
<!--  }-->

<!--  if (sortBy.value === "volume") {-->
<!--    return coinsCopy.sort((a, b) => b.volumeUsd24Hr - a.volumeUsd24Hr);-->
<!--  }-->

<!--  return coinsCopy;-->
<!--});-->
<!--</script>-->
<!--<template>-->
<!--    <div class="bg-[#1B2028] w-full rounded-[10px] p-[20px] mt-[20px] mb-[15px] mx-auto max-w-7xl">-->
<!--        <h1 class="text-white font-bold text-3xl">Live Market</h1>-->

<!--      <div class="flex gap-4 mt-4">-->
<!--        <button @click="sortBy.value = 'change'" class="px-4 py-2 bg-blue-500 rounded text-white">Sort by Change %</button>-->
<!--        <button @click="sortBy.value = 'volume'" class="px-4 py-2 bg-green-500 rounded text-white">Sort by Volume 24h</button>-->
<!--        <button @click="sortBy.value = null" class="px-4 py-2 bg-gray-500 rounded text-white">Reset</button>-->
<!--      </div>-->

<!--        <div class="grid grid-cols-5 gap-4 mt-[20px] text-gray-400">-->
<!--            <p>Coin</p>-->
<!--            <p>Change</p>-->
<!--            <p>Market Cap</p>-->
<!--            <p>24h Volume</p>-->
<!--            <p>Price</p>-->
<!--        </div>-->
<!--        <div class="max-h-[400px] overflow-y-scroll">-->
<!--&lt;!&ndash;          <div v-for="coin in coinStore.coinDataTop50" class="grid grid-cols-5 gap-4 mt-[20px] text-gray-300">&ndash;&gt;-->
<!--          <div v-for="coin in sortedCoins" :key="coin.id" class="grid grid-cols-5 gap-4 mt-[20px] text-gray-300">-->
<!--            <p>{{ coin.name }}</p>-->
<!--            <p  :class="(coin.changePercent24Hr) < 0 ? 'font-bold text-red-500' : 'font-bold text-[#1ECB4F]'">{{ Number(coin.changePercent24Hr).toFixed(2)}}%</p>-->
<!--            <p>${{ Number(coin.marketCapUsd).toFixed(0) }}M</p>-->
<!--            <p>${{ Number(coin.volumeUsd24Hr).toFixed(0)}}M</p>-->
<!--            <p>${{ Number(coin.priceUsd).toFixed(4) }}</p>-->
<!--        </div>-->
<!--        </div>-->

<!--        <div>-->

<!--        </div>-->
<!--    </div>-->
<!--</template>-->


<script setup>
import { ref, computed, onMounted } from "vue";
import { useCoinsStore } from "../store/coinsStore";

const coinStore = useCoinsStore();


const sortBy = ref(null);
const sortedCoins = computed(() => {
  if (!sortBy.value) return coinStore.coinDataTop50;

  const coinsCopy = [...coinStore.coinDataTop50];

  if (sortBy.value === "change") {
    return coinsCopy.sort((a, b) => b.changePercent24Hr - a.changePercent24Hr);
  }

  if (sortBy.value === "volume") {
    return coinsCopy.sort((a, b) => b.volumeUsd24Hr - a.volumeUsd24Hr);
  }

  return coinsCopy;
});


onMounted(() => {
  coinStore.fetchCoins();
});
</script>

<template>
  <div class="bg-[#1B2028] w-full rounded-[10px] p-[20px] mt-[20px] mb-[15px] mx-auto max-w-7xl">
    <h1 class="text-white font-bold text-3xl">Live Market</h1>


    <div class="flex gap-4 mt-4">
      <button @click="sortBy.value = 'change'" class="px-4 py-2 bg-blue-500 rounded text-white">
        Sort by Change %
      </button>
      <button @click="sortBy.value = 'volume'" class="px-4 py-2 bg-green-500 rounded text-white">
        Sort by Volume 24h
      </button>
      <button @click="sortBy.value = null" class="px-4 py-2 bg-gray-500 rounded text-white">
        Reset
      </button>
    </div>


    <div class="grid grid-cols-5 gap-4 mt-[20px] text-gray-400">
      <p>Coin</p>
      <p>Change</p>
      <p>Market Cap</p>
      <p>24h Volume</p>
      <p>Price</p>
    </div>


    <div class="max-h-[400px] overflow-y-scroll">
      <div v-for="coin in sortedCoins" :key="coin.id" class="grid grid-cols-5 gap-4 mt-[20px] text-gray-300">
        <p>{{ coin.name }}</p>
        <p :class="coin.changePercent24Hr < 0 ? 'font-bold text-red-500' : 'font-bold text-[#1ECB4F]'">
          {{ coin.changePercent24Hr.toFixed(2) }}%
        </p>
        <p>${{ coin.marketCapUsd.toFixed(0) }}M</p>
        <p>${{ coin.volumeUsd24Hr.toFixed(0) }}M</p>
        <p>${{ coin.priceUsd.toFixed(4) }}</p>
      </div>
    </div>
  </div>
</template>



