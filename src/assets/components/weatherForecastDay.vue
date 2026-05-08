<script setup>
import { computed } from 'vue'

const props = defineProps({
  day: {
    type: Object,
    required: true,
  },
})

const weekday = computed(() =>
  new Date(props.day.date).toLocaleDateString('en-US', {
    weekday: 'short',
  }),
)

const iconUrl = computed(() => `https:${props.day.day.condition.icon}`)
</script>

<template>
  <div class="grid grid-cols-[1fr_auto_1fr] items-center rounded-xl bg-white/12 px-4 py-3 text-sm">
    <p class="font-semibold">{{ weekday }}</p>

    <img :src="iconUrl" :alt="day.day.condition.text" class="h-9 w-9" />

    <p class="text-right font-semibold">
      {{ Math.round(day.day.maxtemp_c) }} / {{ Math.round(day.day.mintemp_c) }}&deg;C
    </p>
  </div>
</template>
