<script setup>
import { computed, ref } from 'vue'
import SearchBar from './assets/components/searchBar.vue'
import WeatherCard from './assets/components/weatherCard.vue'

const places = ref([])

const today = computed(() =>
  new Date().toLocaleDateString('en-US', {
    weekday: 'long',
    year: 'numeric',
    month: 'long',
    day: 'numeric',
  }),
)

const addPlace = (data) => {
  if (!data?.location || !data?.current || !data?.forecast) {
    console.error(data?.error?.message || 'Invalid weather data')
    return
  }

  const alreadySaved = places.value.some((place) => place.location.name === data.location.name)

  if (!alreadySaved) {
    places.value.unshift(data)
  }
}

const removePlace = (name) => {
  places.value = places.value.filter((place) => place.location.name !== name)
}
</script>

<template>
  <main class="min-h-screen bg-slate-100 px-4 py-8 text-slate-950">
    <section class="mx-auto w-full max-w-6xl">
      <div class="mb-8 text-center">
        <p class="text-sm font-medium text-slate-500">{{ today }}</p>
        <h1 class="mt-2 text-4xl font-bold tracking-tight">Weather Dashboard</h1>
      </div>

      <SearchBar @place-data="addPlace" />

      <div v-if="places.length" class="mt-8 grid gap-6 lg:grid-cols-2">
        <WeatherCard
          v-for="place in places"
          :key="place.location.name"
          :place="place"
          @remove-place="removePlace"
        />
      </div>

      <div v-else class="mx-auto mt-10 max-w-md rounded-xl border border-slate-200 bg-white p-6 text-center shadow-sm">
        <p class="text-sm text-slate-500">Search for a city to add its current weather and forecast.</p>
      </div>
    </section>
  </main>
</template>
