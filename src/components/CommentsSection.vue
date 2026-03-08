<script setup>
import { ref, computed } from 'vue'

const subscriberEmail = ref('')
const isSubscriber = ref(false)
const commentText = ref('')
const comments = ref([
  {
    author: 'Alex K.',
    date: 'Feb 6, 2026',
    text: 'This is exactly how I set up notifications for my side project. Upstash queues are underrated.',
  },
  {
    author: 'Priya M.',
    date: 'Feb 5, 2026',
    text: 'Curious how this handles retries when a Worker times out mid-delivery. Any fallback logic?',
  },
  {
    author: 'Jordan T.',
    date: 'Feb 4, 2026',
    text: 'Shipped something similar for my small business — the Sheets template layer is genius for non-technical teammates.',
  },
])

const commentCount = computed(() => comments.value.length)

function unlockComments() {
  if (subscriberEmail.value.includes('@')) {
    isSubscriber.value = true
  }
}

function postComment() {
  if (!commentText.value.trim()) return
  comments.value.unshift({
    author: 'You',
    date: 'Just now',
    text: commentText.value.trim(),
  })
  commentText.value = ''
}
</script>

<template>
  <section class="px-4 pb-16">
    <div class="max-w-screen-xl mx-auto">
      <div class="bg-navy-900 border border-navy-700 rounded-xl p-6 md:p-8">
        <div class="flex items-center justify-between mb-6">
          <h3 class="text-lg font-bold text-white flex items-center gap-2">
            <svg class="w-5 h-5 text-green-400" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z"/></svg>
            Discussion
            <span class="text-sm font-normal text-gray-500">({{ commentCount }})</span>
          </h3>
          <span v-if="isSubscriber" class="tag-pill px-2.5 py-0.5 rounded text-xs font-mono">Subscriber</span>
        </div>

        <!-- Gate: not yet verified -->
        <div v-if="!isSubscriber" class="text-center py-8">
          <div class="w-12 h-12 rounded-xl bg-green-500/10 border border-green-500/20 flex items-center justify-center mx-auto mb-4">
            <svg class="w-5 h-5 text-green-400" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"/></svg>
          </div>
          <p class="text-sm text-gray-400 mb-1">Comments are for subscribers only</p>
          <p class="text-xs text-gray-500 mb-5">Enter your subscriber email to join the discussion</p>
          <form class="max-w-sm mx-auto flex gap-3" @submit.prevent="unlockComments">
            <input
              v-model="subscriberEmail"
              type="email"
              placeholder="your@email.com"
              class="bg-navy-800 border border-navy-700 text-white text-sm rounded-lg focus:ring-green-500 focus:border-green-500 block w-full p-2.5 placeholder-gray-500 flex-1"
            />
            <button type="submit" class="px-5 py-2.5 text-sm font-semibold text-navy-950 rounded-lg bg-gradient-to-r from-green-500 to-green-400 hover:opacity-90 transition-opacity shrink-0">
              Unlock
            </button>
          </form>
        </div>

        <!-- Unlocked: comments visible + compose -->
        <div v-else>
          <!-- Compose -->
          <form class="mb-6" @submit.prevent="postComment">
            <textarea
              v-model="commentText"
              rows="3"
              placeholder="Share your thoughts..."
              class="bg-navy-800 border border-navy-700 text-white text-sm rounded-lg focus:ring-green-500 focus:border-green-500 block w-full p-3 placeholder-gray-500 resize-none mb-3"
            ></textarea>
            <div class="flex justify-end">
              <button type="submit" class="px-5 py-2 text-sm font-semibold text-navy-950 rounded-lg bg-gradient-to-r from-green-500 to-green-400 hover:opacity-90 transition-opacity">
                Post Comment
              </button>
            </div>
          </form>

          <!-- Comment list -->
          <div class="space-y-4">
            <div v-for="(c, i) in comments" :key="i" class="border-t border-navy-700 pt-4">
              <div class="flex items-center gap-2 mb-2">
                <div class="w-7 h-7 rounded-full bg-green-500/10 border border-green-500/20 flex items-center justify-center">
                  <span class="text-xs text-green-400 font-bold">{{ c.author.charAt(0) }}</span>
                </div>
                <span class="text-sm font-medium text-white">{{ c.author }}</span>
                <span class="text-xs text-gray-500">{{ c.date }}</span>
              </div>
              <p class="text-sm text-gray-400 leading-relaxed pl-9">{{ c.text }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
