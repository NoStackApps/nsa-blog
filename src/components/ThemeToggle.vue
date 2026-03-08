<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const preference = ref('auto') // 'auto' | 'light' | 'dark'
const currentHour = ref(new Date().getHours())
let hourInterval = null

const isNight = computed(() => currentHour.value >= 19 || currentHour.value < 7)

const effectiveTheme = computed(() => {
  if (preference.value === 'auto') return isNight.value ? 'dark' : 'light'
  return preference.value
})

const label = computed(() => {
  if (preference.value === 'auto') return `Auto (${isNight.value ? 'dark' : 'light'})`
  return preference.value === 'dark' ? 'Dark' : 'Light'
})

function applyTheme(theme) {
  if (theme === 'dark') {
    document.documentElement.classList.add('dark')
  } else {
    document.documentElement.classList.remove('dark')
  }
}

function cycle() {
  const order = ['auto', 'light', 'dark']
  const idx = order.indexOf(preference.value)
  preference.value = order[(idx + 1) % order.length]
  localStorage.setItem('ns-theme', preference.value)
  applyTheme(effectiveTheme.value)
}

onMounted(() => {
  const saved = localStorage.getItem('ns-theme')
  if (saved) preference.value = saved
  applyTheme(effectiveTheme.value)

  hourInterval = setInterval(() => {
    const h = new Date().getHours()
    if (h !== currentHour.value) {
      currentHour.value = h
      if (preference.value === 'auto') applyTheme(effectiveTheme.value)
    }
  }, 60000)
})

onUnmounted(() => {
  if (hourInterval) clearInterval(hourInterval)
})
</script>

<template>
  <button
    @click="cycle"
    :title="label"
    class="p-2 rounded-lg text-gray-400 hover:text-green-400 hover:bg-white/5 transition-colors"
  >
    <!-- Sun: light mode -->
    <svg v-if="effectiveTheme === 'light'" xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z" />
    </svg>
    <!-- Moon: dark mode -->
    <svg v-else-if="effectiveTheme === 'dark'" xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z" />
    </svg>
    <!-- Auto badge -->
    <span
      v-if="preference === 'auto'"
      class="absolute -bottom-0.5 -right-0.5 text-[8px] font-mono font-bold bg-green-500 text-navy-950 rounded px-0.5 leading-tight"
    >A</span>
  </button>
</template>
