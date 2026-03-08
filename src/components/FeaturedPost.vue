<script setup>
defineProps({
  post: {
    type: Object,
    default: () => ({
      title: 'I Built a SaaS Notification System for $0/month',
      excerpt: 'Upstash Redis for queuing, Cloudflare Workers for delivery, Google Sheets for templates — handling 10K notifications a day without a single invoice. Here\'s the architecture and what I learned.',
      date: 'Feb 7, 2026',
      readTime: '12 min read',
      tags: ['Architecture', 'Upstash', 'Workers', 'Free Tier'],
    }),
  },
})
</script>

<template>
  <section id="latest" class="px-4 pb-16">
    <div class="max-w-screen-xl mx-auto">
      <div class="flex flex-col md:flex-row items-center bg-navy-900 border border-navy-700 rounded-xl shadow-lg overflow-hidden">
        <div class="md:w-2/5 w-full aspect-video flex items-center justify-center bg-gradient-to-br from-navy-800 to-navy-900 relative">
          <div class="text-center">
            <div class="text-5xl text-gray-600 mb-2">&#9655;</div>
            <span class="text-xs text-gray-600 font-mono">Featured Video</span>
          </div>
          <span class="absolute top-4 left-4 bg-green-500/90 text-navy-950 text-xs font-bold px-2.5 py-1 rounded">FEATURED</span>
        </div>
        <div class="p-6 md:p-8 md:w-3/5">
          <span class="text-xs text-gray-500 font-mono">{{ post.date }} &middot; {{ post.readTime }}</span>
          <h2 class="text-2xl font-bold text-white mt-2 mb-3">{{ post.title }}</h2>
          <p class="text-sm text-gray-400 leading-relaxed mb-5">{{ post.excerpt }}</p>
          <div class="flex flex-wrap items-center gap-2 mb-5">
            <span v-for="tag in post.tags" :key="tag" class="tag-pill px-2.5 py-0.5 rounded text-xs font-mono">{{ tag }}</span>
          </div>
          <a href="#" class="inline-flex items-center gap-1 text-sm font-medium text-green-400 hover:text-green-300 transition-colors">
            Read more
            <svg class="w-3.5 h-3.5" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 14 10"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M1 5h12m0 0L9 1m4 4L9 9"/></svg>
          </a>
        </div>
      </div>
    </div>
  </section>
</template>
