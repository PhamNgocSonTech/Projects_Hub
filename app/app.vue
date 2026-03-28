<template>
  <div class="h-screen flex items-center justify-center bg-gray-900">
    <button class="px-6 py-3 bg-emerald-700 text-white rounded-xl shadow-lg hover:bg-emerald-600 transition-colors" @click="store.increment">
      Counter: {{ store.count }}
    </button>
  </div>
</template>

<script setup>
 const store = useCounterStore()
</script>