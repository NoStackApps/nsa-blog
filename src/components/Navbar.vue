<script setup>
import { ref } from 'vue'
import ThemeToggle from './ThemeToggle.vue'

const mobileOpen = ref(false)

const links = [
  { label: 'Tutorials', href: '#tutorials' },
  { label: 'Showcases', href: '#showcases' },
  { label: 'Tools', href: '#tools' },
  { label: 'Videos', href: '#videos' },
  { label: 'About', href: '#about' },
]
</script>

<template>
  <nav class="fixed top-0 left-0 right-0 z-50 bg-navy-950/85 backdrop-blur-xl border-b border-navy-700/50">
    <div class="max-w-screen-xl flex flex-wrap items-center justify-between mx-auto px-4 py-3">
      <!-- Logo -->
      <router-link to="/" class="flex items-center space-x-2">
        <div class="w-8 h-8 rounded-lg bg-gradient-to-br from-green-500 to-green-400 flex items-center justify-center">
          <span class="text-navy-950 font-bold text-sm">NS</span>
        </div>
        <span class="text-xl font-bold text-white">NoStack<span class="gradient-text">Apps</span></span>
      </router-link>

      <!-- Right CTA + Mobile toggle -->
      <div class="flex items-center md:order-2 space-x-1">
        <ThemeToggle />
        <a href="https://github.com/nostackapps" target="_blank" rel="noopener" class="text-gray-400 hover:text-white transition-colors p-2" title="GitHub">
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/></svg>
        </a>
        <a href="#newsletter" class="hidden sm:inline-flex text-navy-950 bg-gradient-to-r from-green-500 to-green-400 hover:opacity-90 focus:ring-4 focus:outline-none focus:ring-green-800 font-medium rounded-lg text-sm px-4 py-2 text-center transition-opacity">
          Subscribe
        </a>
        <button
          @click="mobileOpen = !mobileOpen"
          type="button"
          class="inline-flex items-center p-2 w-10 h-10 justify-center text-sm text-gray-400 rounded-lg md:hidden hover:bg-navy-800 focus:outline-none focus:ring-2 focus:ring-navy-600"
        >
          <svg class="w-5 h-5" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 17 14">
            <path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M1 1h15M1 7h15M1 13h15"/>
          </svg>
        </button>
      </div>

      <!-- Desktop + Mobile Menu -->
      <div :class="['items-center justify-between w-full md:flex md:w-auto md:order-1', mobileOpen ? 'block' : 'hidden']">
        <ul class="flex flex-col font-medium p-4 md:p-0 mt-4 rounded-lg md:space-x-1 md:flex-row md:mt-0">
          <li v-for="link in links" :key="link.href">
            <a
              :href="link.href"
              @click="mobileOpen = false"
              class="block py-2 px-3 md:p-2 text-gray-300 rounded-lg hover:bg-white/5 hover:text-white text-sm transition-colors"
            >
              {{ link.label }}
            </a>
          </li>
        </ul>
      </div>
    </div>
  </nav>
</template>
