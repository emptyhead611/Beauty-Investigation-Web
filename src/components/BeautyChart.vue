<template>
  <div class="chart-container">
    <h3 class="section-title">📊 美丽评价比例</h3>
    <div class="canvas-wrapper">
      <canvas ref="chartCanvas"></canvas>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue'
import { Chart, registerables } from 'chart.js'
Chart.register(...registerables)

const props = defineProps({
  data: { type: Array, default: () => [] }
})

const chartCanvas = ref(null)
let chartInstance = null

const initChart = () => {
  if (!chartCanvas.value) return
  if (chartInstance) chartInstance.destroy()

  const beautyCount = props.data.filter(u => u.beauty_opinion === '美丽').length
  const veryBeautyCount = props.data.filter(u => u.beauty_opinion === '很美丽').length

  chartInstance = new Chart(chartCanvas.value, {
    type: 'doughnut', // 使用圆环图更现代
    data: {
      labels: ['美丽', '很美丽'],
      datasets: [{
        data: [beautyCount, veryBeautyCount],
        backgroundColor: ['#ff9f9f', '#78b9ff'],
        borderColor: 'white',
        borderWidth: 3,
        hoverOffset: 6,
        borderRadius: 8,
        spacing: 6
      }]
    },
    options: {
      responsive: true,
      maintainAspectRatio: true,
      cutout: '70%',
      plugins: {
        legend: {
          position: 'bottom',
          labels: {
            usePointStyle: true,
            pointStyle: 'circle',
            padding: 20,
            font: { size: 14, weight: '500' },
            color: '#3a3a3c'
          }
        },
        tooltip: { enabled: true }
      }
    }
  })
}

onMounted(() => initChart())
watch(() => props.data, initChart, { deep: true })
</script>

<style lang="less" scoped>
.chart-container {
  .section-title {
    font-size: 20px;
    font-weight: 600;
    margin-bottom: 16px;
    color: #1d1d1f;
    letter-spacing: -0.3px;
  }

  .canvas-wrapper {
    max-width: 280px;
    margin: 0 auto;
    padding: 10px 0;
  }
}
</style>