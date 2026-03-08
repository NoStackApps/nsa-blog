<script setup>
import HeroSection from '../components/HeroSection.vue'
import FeaturedPost from '../components/FeaturedPost.vue'
import TutorialCard from '../components/TutorialCard.vue'
import ShowcaseCard from '../components/ShowcaseCard.vue'
import VideoCard from '../components/VideoCard.vue'
import ToolCard from '../components/ToolCard.vue'
import StackSection from '../components/StackSection.vue'
import NewsletterSection from '../components/NewsletterSection.vue'
import AboutSection from '../components/AboutSection.vue'
import CommentsSection from '../components/CommentsSection.vue'

const tutorials = [
  {
    title: 'Why Free Tiers Are the Best Way to Validate a Product Idea',
    excerpt: 'Before you spend a dollar, you should have users. I break down why launching on free tiers forces better product decisions and faster feedback loops.',
    tag: 'Ideas',
    date: 'Jan 28, 2026',
    icon: '&#128161;',
  },
  {
    title: 'The Case for Serverless When You\'re a Team of One',
    excerpt: 'You don\'t need a DevOps hire to ship a reliable product. A look at when serverless makes sense, when it doesn\'t, and what the real trade-offs are.',
    tag: 'Opinion',
    date: 'Jan 21, 2026',
    icon: '&#9729;',
  },
  {
    title: 'What I Learned Running 5 Side Projects on $0/month',
    excerpt: 'Uptime, scaling surprises, the tools that held up, and the ones that didn\'t. Honest notes from a year of building on free tiers.',
    tag: 'Experience',
    date: 'Jan 14, 2026',
    icon: '&#128221;',
  },
]

const showcases = [
  {
    title: 'This Blog',
    description: 'Built with AI on free tiers \u2014 Vue, Workers, Sheets, and Apps Script as admin panel. I share the prompts, blueprints, and building blocks so AI can build it for you too.',
    metric: 'Cost: $0/mo',
    category: 'Meta',
    iconPath: 'M19 20H5a2 2 0 01-2-2V6a2 2 0 012-2h10a2 2 0 012 2v1m2 13a2 2 0 01-2-2V7m2 13a2 2 0 002-2V9a2 2 0 00-2-2h-2m-4-3H9M7 16h6M7 8h6v4H7V8z',
  },
  {
    title: 'Appointment Scheduler',
    description: 'Clients book online, you manage in Sheets. Reminders, availability, zero monthly fees.',
    metric: 'Saves: $25/mo',
    category: 'Small Biz',
    iconPath: 'M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z',
  },
  {
    title: 'IoT Sensor Logger',
    description: 'ESP32 pushes readings to Workers, queues in Upstash, archives to Sheets. Full pipeline.',
    metric: 'Cost: $0/mo',
    category: 'IoT',
    iconPath: 'M9 3v2m6-2v2M9 19v2m6-2v2M5 9H3m2 6H3m18-6h-2m2 6h-2M7 19h10a2 2 0 002-2V7a2 2 0 00-2-2H7a2 2 0 00-2 2v10a2 2 0 002 2zM9 9h6v6H9V9z',
  },
  {
    title: 'Content CMS',
    description: 'Manage blog posts in Sheets, serve via Workers, store media in R2. Headless CMS for free.',
    metric: 'Uses: 3 free tiers',
    category: 'Publishing',
    iconPath: 'M19 20H5a2 2 0 01-2-2V6a2 2 0 012-2h10a2 2 0 012 2v1m2 13a2 2 0 01-2-2V7m2 13a2 2 0 002-2V9a2 2 0 00-2-2h-2m-4-3H9M7 16h6M7 8h6v4H7V8z',
  },
]

const videos = [
  { title: 'I Replaced $200/mo of Monitoring Tools with Free Tiers', views: '2.4K', ago: '3 days ago', duration: '14:32' },
  { title: 'Cloudflare Workers Crash Course for Backend Devs', views: '5.1K', ago: '1 week ago', duration: '8:45' },
  { title: 'Building an IoT Dashboard Without a Server', views: '8.7K', ago: '2 weeks ago', duration: '19:12' },
]

const tools = [
  { name: 'worker-kv-rest', description: 'RESTful CRUD over Cloudflare Workers KV. Auth, pagination, and bulk ops included.', stars: '2.4k', icon: 'CF', tags: ['Workers', 'TypeScript'] },
  { name: 'upstash-vue', description: 'Vue 3 composables for Upstash Redis. Reactive caching, pub/sub, and rate limiting out of the box.', stars: '1.8k', icon: 'Up', tags: ['npm', 'Vue 3'] },
  { name: 'sheets-db', description: 'Turn any Google Sheet into a database API. CRUD endpoints with filtering, sorting, pagination.', stars: '1.2k', icon: '&lt;/&gt;', tags: ['npm', 'TypeScript'] },
  { name: 'freetier-deploy', description: 'One CLI to scaffold, build, and deploy across Workers, Upstash, and Sheets. Zero to production.', stars: '890', icon: '$_', tags: ['CLI', 'Node.js'] },
]
</script>

<template>
  <HeroSection />
  <FeaturedPost />
  <CommentsSection />

  <!-- Tutorials -->
  <section id="tutorials" class="px-4 pb-20">
    <div class="max-w-screen-xl mx-auto">
      <div class="flex items-end justify-between mb-8">
        <div>
          <h2 class="text-2xl font-bold text-white">Latest Posts</h2>
          <p class="text-sm text-gray-500 mt-1">Ideas, lessons, and honest takes on building with free tiers</p>
        </div>
        <a href="#" class="text-sm text-green-400 hover:text-green-300 transition-colors inline-flex items-center gap-1">
          View all
          <svg class="w-3.5 h-3.5" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 14 10"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M1 5h12m0 0L9 1m4 4L9 9"/></svg>
        </a>
      </div>
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <TutorialCard v-for="t in tutorials" :key="t.title" v-bind="t" />
      </div>
    </div>
  </section>

  <!-- Showcases -->
  <section id="showcases" class="px-4 pb-20">
    <div class="max-w-screen-xl mx-auto">
      <div class="flex items-end justify-between mb-8">
        <div>
          <h2 class="text-2xl font-bold text-white">Showcases</h2>
          <p class="text-sm text-gray-500 mt-1">Real projects running on free tiers &mdash; no credit card required</p>
        </div>
        <a href="#" class="text-sm text-green-400 hover:text-green-300 transition-colors inline-flex items-center gap-1">
          All showcases
          <svg class="w-3.5 h-3.5" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 14 10"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M1 5h12m0 0L9 1m4 4L9 9"/></svg>
        </a>
      </div>
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
        <ShowcaseCard v-for="s in showcases" :key="s.title" v-bind="s" />
      </div>
    </div>
  </section>

  <!-- Videos -->
  <section id="videos" class="px-4 pb-20">
    <div class="max-w-screen-xl mx-auto">
      <div class="flex items-end justify-between mb-8">
        <div>
          <h2 class="text-2xl font-bold text-white">Latest Videos</h2>
          <p class="text-sm text-gray-500 mt-1">Watch on YouTube and TikTok</p>
        </div>
        <a href="#" class="text-sm text-red-400 hover:text-red-300 transition-colors inline-flex items-center gap-1.5">
          <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M19.615 3.184c-3.604-.246-11.631-.245-15.23 0-3.897.266-4.356 2.62-4.385 8.816.029 6.185.484 8.549 4.385 8.816 3.6.245 11.626.246 15.23 0 3.897-.266 4.356-2.62 4.385-8.816-.029-6.185-.484-8.549-4.385-8.816zm-10.615 12.816v-8l8 3.993-8 4.007z"/></svg>
          YouTube
        </a>
      </div>
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
        <VideoCard v-for="v in videos" :key="v.title" v-bind="v" />
      </div>
    </div>
  </section>

  <!-- Tools -->
  <section id="tools" class="px-4 pb-20">
    <div class="max-w-screen-xl mx-auto">
      <div class="flex items-end justify-between mb-8">
        <div>
          <h2 class="text-2xl font-bold text-white">Open Source Tools</h2>
          <p class="text-sm text-gray-500 mt-1">Libraries and CLIs to supercharge your workflow</p>
        </div>
        <a href="#" class="text-sm text-gray-400 hover:text-white transition-colors inline-flex items-center gap-1.5">
          <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/></svg>
          GitHub
        </a>
      </div>
      <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
        <ToolCard v-for="tool in tools" :key="tool.name" v-bind="tool" />
      </div>
    </div>
  </section>

  <StackSection />
  <NewsletterSection />
  <AboutSection />
</template>
