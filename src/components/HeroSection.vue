<template>
  <section class="hero-glow pt-32 pb-24 px-4">
    <div class="max-w-screen-xl mx-auto text-center">
      <div class="inline-flex items-center gap-2 px-4 py-2 rounded-full border border-navy-700 bg-navy-900/60 mb-8">
        <span class="w-2 h-2 rounded-full bg-green-500 animate-pulse"></span>
        <span class="text-sm text-gray-400 font-mono">Big tech is amazing. But not every problem needs it.</span>
      </div>

      <h1 class="mb-6 text-4xl font-extrabold tracking-tight leading-none text-white md:text-5xl lg:text-6xl">
        Not Every App Needs<br>
        <span class="gradient-text">Big Data and Deep Pockets</span>
      </h1>

      <p class="mb-10 text-lg font-normal text-gray-400 lg:text-xl sm:px-16 lg:px-48 leading-relaxed">
        Kubernetes, data lakes, sub-millisecond latency, real-time pipelines &mdash;
        incredible tools for incredible problems. But not every company needs a complex
        setup to run their business. Small businesses, IoT enthusiasts, homelab builders,
        tinkerers who like to ship things on the go &mdash; sometimes all you need
        is a free tier and a good idea. And if it grows into something bigger,
        that's a great problem to have. In the meantime &mdash; start small, ship fast.
      </p>

      <div class="flex flex-col sm:flex-row justify-center gap-4 mb-12">
        <a href="#latest" class="inline-flex justify-center items-center gap-2 py-3 px-6 text-sm font-semibold text-navy-950 rounded-lg bg-gradient-to-r from-green-500 to-green-400 hover:opacity-90 focus:ring-4 focus:ring-green-800 transition-opacity">
          <svg class="w-4 h-4" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
          Start Learning
        </a>
        <a href="#showcases" class="inline-flex justify-center items-center gap-2 py-3 px-6 text-sm font-semibold text-gray-300 rounded-lg border border-navy-700 hover:border-navy-600 hover:text-white transition-colors">
          <svg class="w-4 h-4" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4"/></svg>
          Browse Showcases
        </a>
      </div>

      <div class="flex flex-wrap items-center justify-center gap-3">
        <span v-for="tag in ['Cloudflare Workers', 'Upstash', 'Google Sheets', 'Apps Script', 'Vue.js', 'Free Tiers']" :key="tag" class="tag-pill px-3 py-1 rounded-full text-xs font-mono">{{ tag }}</span>
      </div>
    </div>
  </section>
</template>
