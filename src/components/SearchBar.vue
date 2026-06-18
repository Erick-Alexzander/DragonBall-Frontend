<template>
  <div class="search-container">
    <q-input
      v-model="search"
      outlined
      rounded
      bg-color="white"
      placeholder="Buscar personaje..."
      @update:model-value="$emit('search', search)"
    >
      <template v-slot:prepend>
        <q-icon name="search" />
      </template>
    </q-input>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const search = ref('')
</script>

<style scoped>
.search-container {
  max-width: 500px;
  margin: 0 auto 35px;
  padding: 0 20px;
}
</style>