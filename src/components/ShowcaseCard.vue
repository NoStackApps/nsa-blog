<script setup>
defineProps({
  title: String,
  description: String,
  metric: String,
  category: String,
  iconPath: String,
})
</script>

<template>
  <div class="card-hover bg-navy-900 border border-navy-700 rounded-xl p-5">
    <div class="w-10 h-10 rounded-lg bg-green-500/10 flex items-center justify-center mb-4">
      <svg class="w-5 h-5 text-green-400" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" :d="iconPath"/>
      </svg>
    </div>
    <h3 class="font-semibold text-white text-sm mb-1.5">{{ title }}</h3>
    <p class="text-xs text-gray-400 leading-relaxed">{{ description }}</p>
    <div class="mt-3 flex items-center justify-between">
      <span class="text-xs text-green-400 font-mono">{{ metric }}</span>
      <span class="tag-pill px-2 py-0.5 rounded text-xs font-mono">{{ category }}</span>
    </div>
  </div>
</template>
