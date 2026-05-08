<script setup>
import { computed, ref } from 'vue'
import BorderLineDivider from './borderLineDivider.vue'
import WeatherForecastDay from './weatherForecastDay.vue'
import WeatherInfoPanel from './weatherInfoPanel.vue'

const props = defineProps({
  place: {
    type: Object,
    required: true,
  },
})

const emit = defineEmits(['remove-place'])
const showDetails = ref(false)

const cardTheme = computed(() => (props.place.current.is_day === 1 ? 'bg-day' : 'bg-night'))
const iconUrl = computed(() => `https:${props.place.current.condition.icon}`)

const removePlace = (name) => {
  showDetails.value = false
  emit('remove-place', name)
}
</script>

<template>
  <article :class="cardTheme" class="relative overflow-hidden rounded-2xl p-6 text-white shadow-lg">
    <div class="flex items-start justify-between gap-4">
      <div>
        <p class="text-sm font-medium text-white/70">{{ place.location.country }}</p>
        <h2 class="mt-1 text-3xl font-bold">{{ place.location.name }}</h2>
        <p class="mt-1 text-sm text-white/75">{{ place.location.localtime }}</p>
      </div>

      <button
        type="button"
        class="rounded-full bg-white/15 px-3 py-1 text-sm font-medium text-white transition hover:bg-white/25"
        @click="removePlace(place.location.name)"
      >
        Remove
      </button>
    </div>

    <div class="mt-8 flex items-center justify-between gap-6">
      <div>
        <p class="text-6xl font-bold leading-none">{{ Math.round(place.current.temp_c) }}&deg;C</p>
        <p class="mt-3 text-lg font-medium text-white/85">{{ place.current.condition.text }}</p>
      </div>

      <img :src="iconUrl" :alt="place.current.condition.text" class="h-24 w-24" />
    </div>

    <BorderLineDivider />

    <div class="space-y-3">
      <WeatherForecastDay v-for="day in place.forecast.forecastday" :key="day.date" :day="day" />
    </div>

    <div class="mt-6 flex justify-end">
      <button
        type="button"
        class="rounded-full bg-white px-4 py-2 text-sm font-semibold text-slate-900 transition hover:bg-white/90"
        @click="showDetails = true"
      >
        More details
      </button>
    </div>

    <WeatherInfoPanel
      v-if="showDetails"
      :place="place"
      @close-info="showDetails = false"
      @remove-place="removePlace"
    />
  </article>
</template>

<style scoped>
.bg-day {
  background:
    radial-gradient(circle at 85% 10%, rgb(255 255 255 / 0.3), transparent 26rem),
    linear-gradient(135deg, #0ea5e9, #2563eb);
}

.bg-night {
  background:
    radial-gradient(circle at 85% 10%, rgb(129 140 248 / 0.35), transparent 24rem),
    linear-gradient(135deg, #020617, #312e81);
}
</style>
