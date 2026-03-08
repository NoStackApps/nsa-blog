<script setup>
const stack = [
  { label: 'CF', sublabel: 'Edge & API', cost: 'Free: 100K req/day' },
  { label: 'Up', sublabel: 'Redis & Kafka', cost: 'Free: 10K cmd/day' },
  { label: '\u25A6', sublabel: 'Sheets as DB', cost: 'Free: 10M cells' },
  { label: 'GAS', sublabel: 'Backend Logic', cost: 'Free: 6 min/exec' },
  { label: 'Vue', sublabel: 'Frontend', cost: 'Free: open source' },
]
</script>

<template>
  <section class="px-4 pb-20">
    <div class="max-w-screen-xl mx-auto">
      <div class="bg-navy-900 border border-navy-700 rounded-xl p-8 md:p-12">
        <div class="text-center mb-10">
          <h2 class="text-2xl font-bold text-white mb-2">The Free Tier Toolkit</h2>
          <p class="text-sm text-gray-400">Five services. All free tiers. No infrastructure. Enough to build real products.</p>
        </div>

        <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-5 gap-6 max-w-4xl mx-auto">
          <div v-for="item in stack" :key="item.label" class="text-center">
            <div class="w-16 h-16 rounded-xl bg-green-500/10 border border-green-500/20 flex items-center justify-center mx-auto mb-3">
              <span class="font-mono text-green-400 font-bold">{{ item.label }}</span>
            </div>
            <p class="text-sm text-white font-medium">{{ item.sublabel }}</p>
            <p class="text-xs text-green-400 font-mono mt-0.5">{{ item.cost }}</p>
          </div>
        </div>

        <div class="text-center mt-10">
          <div class="inline-flex items-center gap-3 px-6 py-3 rounded-full border border-navy-700 bg-navy-950/60">
            <span class="font-mono text-sm text-gray-400">Total monthly cost:</span>
            <span class="font-mono text-2xl font-bold gradient-text">$0</span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
