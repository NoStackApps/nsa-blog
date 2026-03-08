<script setup>
defineProps({
  title: String,
  excerpt: String,
  tag: String,
  date: String,
  icon: { type: String, default: '{}' },
})
</script>

<template>
  <article class="card-hover bg-navy-900 border border-navy-700 rounded-xl shadow-md overflow-hidden">
    <div class="aspect-video flex items-center justify-center bg-gradient-to-br from-navy-800 to-navy-900">
      <span class="font-mono text-green-500/30 text-6xl" v-html="icon"></span>
    </div>
    <div class="p-5">
      <div class="flex items-center gap-2 mb-3">
        <span class="tag-pill px-2 py-0.5 rounded text-xs font-mono">{{ tag }}</span>
        <span class="text-xs text-gray-500">{{ date }}</span>
      </div>
      <h3 class="text-lg font-bold text-white mb-2">{{ title }}</h3>
      <p class="text-sm text-gray-400 leading-relaxed mb-4">{{ excerpt }}</p>
      <a href="#" class="inline-flex items-center gap-1 text-sm font-medium text-green-400 hover:text-green-300 transition-colors">
        Read more
        <svg class="w-3.5 h-3.5" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 14 10"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M1 5h12m0 0L9 1m4 4L9 9"/></svg>
      </a>
    </div>
  </article>
</template>
