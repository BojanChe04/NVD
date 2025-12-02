<script setup>
import { ref, onMounted } from "vue";
import { Line } from "vue-chartjs";
import { Chart, registerables } from "chart.js";
Chart.register(...registerables);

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

const chartData = ref({});

const chartOptions = {
  responsive: true,
  interaction: { mode: "index", intersect: false },
  plugins: {
    tooltip: {
      callbacks: {
        label: function (context) {
          return `Price: $${context.parsed.y}`;
        },
      },
    },
  },
  scales: { x: { display: true }, y: { display: true } },
};

onMounted(() => {
  topCoins.value.forEach((coin, index) => {
    coinColors2.value[coin.id] = {
      backgroundColor: colors[index],
      borderColor: colors[index].replace("0.5", "1"),
    };
  });

  const sampleData = {
    BTC: [30000, 31000, 30500, 31500, 32000],
    ETH: [2000, 2100, 2050, 2150, 2200],
    SOL: [35, 37, 36, 38, 40],
    USDC: [1, 1, 1, 1, 1],
  };

  const labels = ["10:00", "11:00", "12:00", "13:00", "14:00"];

  topCoins.value.forEach((coin) => {
    chartData.value[coin.id] = {
      labels: labels,
      datasets: [
        {
          label: `${coin.symbol} Cena vo USD`,
          backgroundColor: coinColors2.value[coin.id].backgroundColor,
          borderColor: coinColors2.value[coin.id].borderColor,
          borderWidth: 2,
          fill: true,
          data: sampleData[coin.symbol],
        },
      ],
    };
  });
});
</script>

<template>
  <div class="bg-[#1B2028] rounded-[10px] p-[20px] w-[1000px] flex flex-wrap justify-around">
    <h1 class="font-bold text-white w-full text-center mb-4 text-3xl">
      Today's most popular coins chart
    </h1>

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
