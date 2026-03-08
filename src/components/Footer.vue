<template>
  <footer class="border-t border-navy-800">
    <div class="max-w-screen-xl mx-auto px-4 py-12">
      <div class="grid grid-cols-2 gap-8 sm:gap-6 md:grid-cols-4 mb-12">
        <div>
          <h2 class="mb-4 text-sm font-semibold text-white uppercase">Learn</h2>
          <ul class="text-gray-500 space-y-2.5">
            <li><a href="#" class="hover:text-gray-300 text-sm transition-colors">Tutorials</a></li>
            <li><a href="#" class="hover:text-gray-300 text-sm transition-colors">Showcases</a></li>
            <li><a href="#" class="hover:text-gray-300 text-sm transition-colors">YouTube</a></li>
            <li><a href="#" class="hover:text-gray-300 text-sm transition-colors">TikTok</a></li>
          </ul>
        </div>
        <div>
          <h2 class="mb-4 text-sm font-semibold text-white uppercase">Tools</h2>
          <ul class="text-gray-500 space-y-2.5">
            <li><a href="#" class="hover:text-gray-300 text-sm transition-colors">worker-kv-rest</a></li>
            <li><a href="#" class="hover:text-gray-300 text-sm transition-colors">upstash-vue</a></li>
            <li><a href="#" class="hover:text-gray-300 text-sm transition-colors">sheets-db</a></li>
            <li><a href="#" class="hover:text-gray-300 text-sm transition-colors">freetier-deploy</a></li>
          </ul>
        </div>
        <div>
          <h2 class="mb-4 text-sm font-semibold text-white uppercase">Powered By</h2>
          <ul class="text-gray-500 space-y-2.5">
            <li><a href="#" class="hover:text-gray-300 text-sm transition-colors">Cloudflare Workers</a></li>
            <li><a href="#" class="hover:text-gray-300 text-sm transition-colors">Upstash Redis</a></li>
            <li><a href="#" class="hover:text-gray-300 text-sm transition-colors">Google Sheets</a></li>
            <li><a href="#" class="hover:text-gray-300 text-sm transition-colors">Apps Script</a></li>
            <li><a href="#" class="hover:text-gray-300 text-sm transition-colors">Vue.js</a></li>
          </ul>
        </div>
        <div>
          <h2 class="mb-4 text-sm font-semibold text-white uppercase">Connect</h2>
          <ul class="text-gray-500 space-y-2.5">
            <li><a href="#" class="hover:text-gray-300 text-sm transition-colors">GitHub</a></li>
            <li><a href="#" class="hover:text-gray-300 text-sm transition-colors">Discord</a></li>
            <li><a href="#" class="hover:text-gray-300 text-sm transition-colors">Newsletter</a></li>
            <li><a href="#" class="hover:text-gray-300 text-sm transition-colors">Contact</a></li>
          </ul>
        </div>
      </div>

      <div class="flex flex-col sm:flex-row items-center justify-between pt-8 border-t border-navy-800">
        <div class="flex items-center gap-2 mb-4 sm:mb-0">
          <div class="w-6 h-6 rounded bg-gradient-to-br from-green-500 to-green-400 flex items-center justify-center">
            <span class="text-xs font-bold text-navy-950">NS</span>
          </div>
          <span class="text-sm text-gray-500">NoStackApps &copy; {{ new Date().getFullYear() }}. All rights reserved.</span>
        </div>
        <p class="text-xs text-gray-600 font-mono">Start small. Ship fast. Spend nothing.</p>
      </div>
    </div>
  </footer>
</template>
