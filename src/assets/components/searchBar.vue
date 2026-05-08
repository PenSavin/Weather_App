<script setup>
import { reactive } from 'vue'

const API_KEY = 'a0d7f8688566421a82c135445260805'
const emit = defineEmits(['place-data'])

const searchTerm = reactive({
  query: '',
  timeout: null,
  results: [],
  isLoading: false,
  error: '',
})

const clearResults = () => {
  searchTerm.results = []
  searchTerm.error = ''
}

const handleSearch = () => {
  clearTimeout(searchTerm.timeout)

  searchTerm.timeout = setTimeout(async () => {
    const query = searchTerm.query.trim()

    if (!query) {
      clearResults()
      return
    }

    searchTerm.isLoading = true
    searchTerm.error = ''

    try {
      const res = await fetch(
        `https://api.weatherapi.com/v1/search.json?key=${API_KEY}&q=${encodeURIComponent(query)}`,
      )
      const data = await res.json()
      searchTerm.results = Array.isArray(data) ? data : []
    } catch (error) {
      console.error(error)
      searchTerm.error = 'Could not load city suggestions.'
      searchTerm.results = []
    } finally {
      searchTerm.isLoading = false
    }
  }, 400)
}

const getWeather = async (place) => {
  searchTerm.isLoading = true
  searchTerm.error = ''

  try {
    const query = `${place.lat},${place.lon}`
    const res = await fetch(
      `https://api.weatherapi.com/v1/forecast.json?key=${API_KEY}&q=${encodeURIComponent(query)}&days=3&aqi=no&alerts=no`,
    )
    const data = await res.json()

    if (!data.location || !data.current || !data.forecast) {
      searchTerm.error = data.error?.message || 'Weather data not found.'
      return
    }

    emit('place-data', data)
    searchTerm.query = ''
    clearResults()
  } catch (error) {
    console.error(error)
    searchTerm.error = 'Could not load weather data.'
  } finally {
    searchTerm.isLoading = false
  }
}
</script>

<template>
  <div class="relative mx-auto w-full max-w-md">
    <form @submit.prevent>
      <div class="flex items-center rounded-xl border border-slate-200 bg-white px-4 py-3 shadow-sm">
        <svg
          class="h-5 w-5 shrink-0 text-slate-400"
          xmlns="http://www.w3.org/2000/svg"
          viewBox="0 0 24 24"
          aria-hidden="true"
        >
          <path
            fill="currentColor"
            d="m19.6 21l-6.3-6.3q-.75.6-1.725.95T9.5 16q-2.725 0-4.612-1.888T3 9.5t1.888-4.612T9.5 3t4.613 1.888T16 9.5q0 1.1-.35 2.075T14.7 13.3l6.3 6.3zM9.5 14q1.875 0 3.188-1.312T14 9.5t-1.312-3.187T9.5 5T6.313 6.313T5 9.5t1.313 3.188T9.5 14"
          />
        </svg>

        <input
          v-model="searchTerm.query"
          type="text"
          placeholder="Search for a city..."
          class="w-full border-0 bg-transparent px-3 text-sm outline-0 placeholder:text-slate-400 focus:ring-0"
          @input="handleSearch"
        />

        <span v-if="searchTerm.isLoading" class="text-xs font-medium text-slate-400">Loading</span>
      </div>
    </form>

    <div
      v-if="searchTerm.query && (searchTerm.results.length || searchTerm.error || !searchTerm.isLoading)"
      class="absolute left-0 right-0 top-full z-20 mt-2 overflow-hidden rounded-xl border border-slate-200 bg-white shadow-lg"
    >
      <button
        v-for="place in searchTerm.results"
        :key="place.id"
        type="button"
        class="block w-full px-4 py-3 text-left text-sm transition hover:bg-slate-50"
        @click="getWeather(place)"
      >
        <span class="font-medium text-slate-900">{{ place.name }}</span>
        <span class="block text-xs text-slate-500">{{ place.region }}, {{ place.country }}</span>
      </button>

      <p v-if="searchTerm.error" class="px-4 py-3 text-sm text-red-600">{{ searchTerm.error }}</p>
      <p v-else-if="!searchTerm.results.length && !searchTerm.isLoading" class="px-4 py-3 text-sm text-slate-500">
        No city found.
      </p>
    </div>
  </div>
</template>
