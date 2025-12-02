<!--<script setup>-->
<!--import { ref, onMounted, computed } from "vue";-->
<!--import { Line } from "vue-chartjs";-->
<!--import ChartService from "../service/chartService";-->
<!--import { Chart, registerables } from "chart.js";-->
<!--import { useCoinsStore } from "../store/coinsStore";-->

<!--Chart.register(...registerables);-->

<!--const coinsStore = useCoinsStore();-->

<!--const topCoins = computed(() => {-->
<!--  return [...coinsStore.coinDataTop50]-->
<!--    .sort((a, b) => parseFloat(b.volumeUsd24Hr) - parseFloat(a.volumeUsd24Hr))-->
<!--    .slice(0, 4);-->
<!--});-->

<!--const coinColors2 = ref({});-->
<!--const colors = [-->
<!--  "rgba(75, 192, 192, 0.5)",-->
<!--  "rgba(54, 162, 235, 0.5)",-->
<!--  "rgba(255, 99, 132, 0.5)",-->
<!--  "rgba(255, 206, 86, 0.5)",-->
<!--];-->

<!--const selectedCoinData = ref("1DAY");-->
<!--const chartData = ref({});-->

<!--const chartOptions = {-->
<!--  responsive: true,-->
<!--  interaction: {-->
<!--    mode: "index",-->
<!--    intersect: true,-->
<!--  },-->
<!--  plugins: {-->
<!--    tooltip: {-->
<!--      enabled: true,-->
<!--      mode: "index",-->
<!--      intersect: true,-->
<!--      callbacks: {-->
<!--        label: function (context) {-->
<!--          return `Price: $${formatPrice(context.parsed.y)}`;-->
<!--        },-->
<!--      },-->
<!--    },-->
<!--  },-->
<!--  scales: {-->
<!--    x: { display: false },-->
<!--    y: { display: true },-->
<!--  },-->
<!--};-->



<!--const fetchChartData = async () => {-->
<!--  for (const coin of topCoins.value) {-->
<!--    try {-->
<!--      const response = await ChartService.getChart(coin.id, selectedCoinData.value);-->

<!--      const chartArray = response.data?.data;-->

<!--      if (chartArray && chartArray.length > 0) {-->
<!--        const prices = chartArray.map((entry) => ({-->
<!--          date: new Date(entry.date).toLocaleTimeString(),-->
<!--          price: parseFloat(entry.priceUsd),-->
<!--        }));-->

<!--        chartData.value[coin.id] = {-->
<!--          labels: prices.map((entry) => entry.date),-->
<!--          datasets: [-->
<!--            {-->
<!--              label: `${coin.symbol} Цена во USD`,-->
<!--              backgroundColor: coinColors2.value[coin.id].backgroundColor,-->
<!--              borderColor: coinColors2.value[coin.id].borderColor,-->
<!--              borderWidth: 2,-->
<!--              fill: true,-->
<!--              data: prices.map((entry) => entry.price),-->
<!--            },-->
<!--          ],-->
<!--        };-->

<!--      } else {-->
<!--        console.error(`There is no chartArray data for ${coin.id}`);-->
<!--      }-->
<!--    } catch (error) {-->
<!--      console.error("Error fetching chart data for " + coin.id, error);-->
<!--    }-->
<!--  }-->
<!--};-->

<!--onMounted(() => {-->
<!--  topCoins.value.forEach((coin, index) => {-->
<!--    coinColors2.value[coin.id] = {-->
<!--      backgroundColor: colors[index],-->
<!--      borderColor: colors[index].replace("0.5", "1"),-->
<!--    };-->
<!--  });-->

<!--  fetchChartData();-->
<!--});-->

<!--function formatPrice(price) {-->
<!--  if (price >= 1.01) return price.toFixed(2)-->

<!--  const [_, decimals] = price.toString().split(".")-->
<!--  if (!decimals) return price.toFixed(2)-->

<!--  const firstNonZeroIndex = decimals.search(/[^0]/)-->

<!--  if (firstNonZeroIndex >= 4) {-->
<!--    return price.toFixed(8)-->
<!--  } else if (firstNonZeroIndex >= 2) {-->
<!--    return price.toFixed(4)-->
<!--  } else {-->
<!--    return price.toFixed(2)-->
<!--  }-->
<!--}-->
<!--</script>-->

<!--<template>-->
<!--  <div className="bg-[#1B2028] rounded-[10px] p-[20px] w-[1000px] flex flex-wrap justify-around">-->
<!--    <h1 className="font-bold text-white w-full text-center mb-4 text-3xl">-->
<!--      Today's most popular coins chart-->
<!--    </h1>-->

<!--    <div class="w-full flex justify-center mb-4">-->
<!--      <select-->
<!--          v-model="selectedCoinData"-->
<!--          @change="fetchChartData"-->
<!--          class="bg-gray-800 text-white p-2 rounded"-->
<!--      >-->
<!--        <option value="1DAY">1 hour (1DAY)</option>-->
<!--        <option value="7DAY">1 week (7DAY)</option>-->
<!--        <option value="1MTH">1 month (1MTH)</option>-->
<!--      </select>-->
<!--    </div>-->

<!--    <div v-for="coin in topCoins" :key="coin.id" className="w-[45%] mb-6">-->
<!--      <h2 class="text-white font-bold text-center mb-2">{{ coin.symbol }} Price</h2>-->
<!--      <Line-->
<!--        v-if="chartData[coin.id] && chartData[coin.id].labels.length > 0"-->
<!--        :data="chartData[coin.id]"-->
<!--        :options="chartOptions"-->
<!--      />-->
<!--      <p v-else class="text-white text-center">-->
<!--        Error fetching chart data for {{ coin.symbol }}-->
<!--      </p>-->
<!--    </div>-->
<!--  </div>-->
<!--</template>-->




<script setup>
import { ref, onMounted, computed } from "vue";
import { Line } from "vue-chartjs";
import { Chart, registerables } from "chart.js";
Chart.register(...registerables);

// Топ 4 coins
const topCoins = ref([
  { id: "bitcoin", symbol: "BTC" },
  { id: "ethereum", symbol: "ETH" },
  { id: "solana", symbol: "SOL" },
  { id: "usd-coin", symbol: "USDC" },
]);

const coinColors2 = ref({});
const colors = [
  "rgba(75, 192, 192, 0.5)",
  "rgba(54, 162, 235, 0.5)",
  "rgba(255, 99, 132, 0.5)",
  "rgba(255, 206, 86, 0.5)",
];

const selectedCoinData = ref("1DAY"); // можеш да го користиш за select менито
const chartData = ref({});

const chartOptions = {
  responsive: true,
  interaction: {
    mode: "index",
    intersect: false,
  },
  plugins: {
    tooltip: {
      callbacks: {
        label: function (context) {
          return `Price: $${context.parsed.y}`;
        },
      },
    },
  },
  scales: {
    x: { display: true },
    y: { display: true },
  },
};


const sampleDataByPeriod = {
  "1DAY": {
    BTC: [30000, 31000, 30500, 31500, 32000],
    ETH: [2000, 2100, 2050, 2150, 2200],
    SOL: [35, 37, 36, 38, 40],
    USDC: [1, 1, 1, 1, 1],
    labels: ["10:00", "11:00", "12:00", "13:00", "14:00"],
  },
  "7DAY": {
    BTC: [29000, 29500, 30000, 31000, 32000],
    ETH: [1900, 1950, 2000, 2100, 2200],
    SOL: [30, 32, 35, 37, 40],
    USDC: [1, 1, 1, 1, 1],
    labels: ["Mon", "Tue", "Wed", "Thu", "Fri"],
  },
  "1MTH": {
    BTC: [28000, 29000, 30000, 31000, 32000],
    ETH: [1800, 1900, 2000, 2100, 2200],
    SOL: [28, 32, 35, 38, 40],
    USDC: [1, 1, 1, 1, 1],
    labels: ["Week1", "Week2", "Week3", "Week4", "Week5"],
  },
};

const fetchChartData = () => {
  const sampleData = sampleDataByPeriod[selectedCoinData.value];

  topCoins.value.forEach((coin, index) => {
    chartData.value[coin.id] = {
      labels: sampleData.labels,
      datasets: [
        {
          label: `${coin.symbol} Цена во USD`,
          backgroundColor: coinColors2.value[coin.id].backgroundColor,
          borderColor: coinColors2.value[coin.id].borderColor,
          borderWidth: 2,
          fill: true,
          data: sampleData[coin.symbol],
        },
      ],
    };
  });
};

onMounted(() => {
  // Боја за секој coin
  topCoins.value.forEach((coin, index) => {
    coinColors2.value[coin.id] = {
      backgroundColor: colors[index],
      borderColor: colors[index].replace("0.5", "1"),
    };
  });

  fetchChartData();
});
</script>

<template>
  <div class="bg-[#1B2028] rounded-[10px] p-[20px] w-[1000px] flex flex-wrap justify-around">
    <h1 class="font-bold text-white w-full text-center mb-4 text-3xl">
      Today's most popular coins chart
    </h1>


    <div class="w-full flex justify-center mb-4">
      <select
          v-model="selectedCoinData"
          @change="fetchChartData"
          class="bg-gray-800 text-white p-2 rounded"
      >
        <option value="1DAY">1 Day</option>
        <option value="7DAY">7 Days</option>
        <option value="1MTH">1 Month</option>
      </select>
    </div>


    <div v-for="coin in topCoins" :key="coin.id" class="w-[45%] mb-6">
      <h2 class="text-white font-bold text-center mb-2">{{ coin.symbol }} Price</h2>
      <Line
          v-if="chartData[coin.id] && chartData[coin.id].labels.length > 0"
          :data="chartData[coin.id]"
          :options="chartOptions"
      />
      <p v-else class="text-white text-center">
        No chart data for {{ coin.symbol }}
      </p>
    </div>
  </div>
</template>

<style scoped>

</style>
