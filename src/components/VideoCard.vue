<script setup>
defineProps({
  title: String,
  views: String,
  ago: String,
  duration: String,
})
</script>

<template>
  <div class="card-hover bg-navy-900 border border-navy-700 rounded-xl overflow-hidden">
    <div class="aspect-video flex items-center justify-center bg-navy-800 relative group cursor-pointer">
      <div class="w-14 h-14 rounded-full bg-red-600/90 flex items-center justify-center group-hover:bg-red-500 transition-colors">
        <svg class="w-6 h-6 text-white ml-1" xmlns="http://www.w3.org/2000/svg" fill="currentColor" viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg>
      </div>
      <span class="absolute bottom-2 right-2 text-xs bg-black/70 text-white px-1.5 py-0.5 rounded font-mono">{{ duration }}</span>
    </div>
    <div class="p-4">
      <h3 class="text-sm font-semibold text-white mb-1.5">{{ title }}</h3>
      <p class="text-xs text-gray-500">{{ views }} views &middot; {{ ago }}</p>
    </div>
  </div>
</template>
