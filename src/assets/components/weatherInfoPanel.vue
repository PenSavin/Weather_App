<script setup>
defineProps({
  place: {
    type: Object,
    required: true,
  },
})

defineEmits(['close-info'])
</script>

<template>
  <div class="absolute inset-x-0 bottom-0 rounded-t-2xl bg-white p-6 text-slate-900 shadow-2xl">
    <div class="mb-5 flex items-center justify-between">
      <h3 class="text-lg font-bold">Weather details</h3>
      <!-- <button
        type="button"
        class=" rounded-full p-2 text-slate-500 transition hover:bg-slate-100 hover:text-slate-900"
        @click="$emit('close-info')"
      >
        <span class="fa-solid fa-xmark text-lg"></span>
      </button> -->
    </div>

    <div class="grid gap-3 sm:grid-cols-2">
      <div class="rounded-xl bg-slate-100 p-4">
        <p class="text-xs font-medium uppercase text-slate-500">Wind</p>
        <p class="mt-1 text-lg font-semibold">{{ place.current.wind_kph }} kph</p>
      </div>

      <div class="rounded-xl bg-slate-100 p-4">
        <p class="text-xs font-medium uppercase text-slate-500">Feels like</p>
        <p class="mt-1 text-lg font-semibold">{{ place.current.feelslike_c }}&deg;C</p>
      </div>

      <div class="rounded-xl bg-slate-100 p-4">
        <p class="text-xs font-medium uppercase text-slate-500">Humidity</p>
        <p class="mt-1 text-lg font-semibold">{{ place.current.humidity }}%</p>
      </div>

      <div class="rounded-xl bg-slate-100 p-4">
        <p class="text-xs font-medium uppercase text-slate-500">UV index</p>
        <p class="mt-1 text-lg font-semibold">{{ place.current.uv }}</p>
      </div>
    </div>

    <div class="mt-5 flex items-center justify-between gap-4 border-t border-slate-200 pt-5">
      <p class="text-sm text-slate-500">Updated {{ place.current.last_updated }}</p>
      <button
        type="button"
        class="rounded-full bg-slate-900 px-4 py-2 text-sm font-semibold text-white transition hover:bg-slate-700"
        @click="$emit('close-info')"
      >
        Hide
      </button>
    </div>
  </div>
</template>
