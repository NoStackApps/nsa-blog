<script setup>
import { ref } from 'vue'
const email = ref('')
</script>

<template>
  <section id="newsletter" class="px-4 pb-20">
    <div class="max-w-2xl mx-auto">
      <div class="bg-navy-900 border border-navy-700 rounded-xl p-8 md:p-12 text-center">
        <div class="w-14 h-14 rounded-xl bg-green-500/10 border border-green-500/20 flex items-center justify-center mx-auto mb-6">
          <svg class="w-6 h-6 text-green-400" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/></svg>
        </div>
        <h2 class="text-2xl font-bold text-white mb-2">Ship More, Spend Less</h2>
        <p class="text-sm text-gray-400 mb-8">Free-tier tutorials, project showcases, and open-source drops. No spam. Unsubscribe anytime.</p>

        <form class="max-w-md mx-auto" @submit.prevent>
          <div class="flex flex-col sm:flex-row gap-3">
            <div class="relative flex-1">
              <div class="absolute inset-y-0 start-0 flex items-center ps-3.5 pointer-events-none">
                <svg class="w-4 h-4 text-gray-500" xmlns="http://www.w3.org/2000/svg" fill="currentColor" viewBox="0 0 20 16"><path d="m10.036 8.278 9.258-7.79A1.979 1.979 0 0 0 18 0H2A1.987 1.987 0 0 0 .641.541l9.395 7.737Z"/><path d="M11.241 9.817c-.36.275-.801.425-1.255.427-.428 0-.845-.138-1.187-.395L0 2.6V14a2 2 0 0 0 2 2h16a2 2 0 0 0 2-2V2.5l-8.759 7.317Z"/></svg>
              </div>
              <input
                v-model="email"
                type="email"
                class="bg-navy-800 border border-navy-700 text-white text-sm rounded-lg focus:ring-green-500 focus:border-green-500 block w-full ps-10 p-3 placeholder-gray-500"
                placeholder="your@email.com"
              />
            </div>
            <button type="submit" class="px-6 py-3 text-sm font-semibold text-navy-950 rounded-lg bg-gradient-to-r from-green-500 to-green-400 hover:opacity-90 focus:ring-4 focus:ring-green-800 transition-opacity shrink-0">
              Subscribe
            </button>
          </div>
        </form>
        <p class="text-xs text-gray-600 mt-4 font-mono">Join 2,400+ builders shipping real projects on free tiers</p>
      </div>
    </div>
  </section>
</template>
