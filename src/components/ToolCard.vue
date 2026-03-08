<script setup>
defineProps({
  name: String,
  description: String,
  stars: String,
  icon: String,
  tags: Array,
})
</script>

<template>
  <div class="card-hover flex items-start gap-4 bg-navy-900 border border-navy-700 rounded-xl p-6">
    <div class="w-12 h-12 rounded-lg bg-green-500/10 flex items-center justify-center shrink-0">
      <span class="font-mono text-green-400 font-bold text-lg" v-html="icon"></span>
    </div>
    <div>
      <div class="flex items-center gap-2 mb-1">
        <h3 class="font-semibold text-white">{{ name }}</h3>
        <span class="text-xs text-gray-500 font-mono flex items-center gap-0.5">
          <svg class="w-3 h-3 text-yellow-400" xmlns="http://www.w3.org/2000/svg" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/></svg>
          {{ stars }}
        </span>
      </div>
      <p class="text-sm text-gray-400 mb-3">{{ description }}</p>
      <div class="flex items-center gap-2">
        <span v-for="t in tags" :key="t" class="tag-pill px-2 py-0.5 rounded text-xs font-mono">{{ t }}</span>
      </div>
    </div>
  </div>
</template>
