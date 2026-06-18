<template>
  <q-page class="page">
    <nav class="navbar">
      <img
        src="https://web.dragonball-api.com/images-compress/logo_dragonballapi.webp"
        alt="Dragon Ball API"
      />

      <div class="nav-links">
        <span>Docs</span>
        <span>About</span>
        <button>SUPPORT US</button>
      </div>
    </nav>

    <DragonHeader />

    <SearchBar @search="searchCharacters" />

    <div v-if="filteredCharacters.length > 0" class="cards-container">
      <CharacterCard
        v-for="character in filteredCharacters"
        :key="character.id"
        :character="character"
      />
    </div>

    <div v-else class="no-results">
      No se encontraron personajes
    </div>
  </q-page>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import DragonHeader from '../components/DragonHeader.vue'
import SearchBar from '../components/SearchBar.vue'
import CharacterCard from '../components/CharacterCard.vue'

const characters = ref([])
const filteredCharacters = ref([])

const getCharacters = async () => {
  const response = await fetch('https://dragonball-api.com/api/characters?limit=100')
  const data = await response.json()

  characters.value = data.items
  filteredCharacters.value = data.items
}

const searchCharacters = (text) => {
  filteredCharacters.value = characters.value.filter((character) =>
    character.name.toLowerCase().includes(text.toLowerCase())
  )
}

onMounted(() => {
  getCharacters()
})
</script>

<style scoped>
.page {
  background: #272b33;
  min-height: 100vh;
}

.navbar {
  height: 55px;
  background: white;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 22px;
}

.navbar img {
  width: 55px;
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 18px;
}

.nav-links span {
  color: #333;
  font-weight: bold;
}

.nav-links button {
  background: #ffc72c;
  border: none;
  padding: 9px 14px;
  font-weight: bold;
  border-radius: 4px;
  cursor: pointer;
}

.cards-container {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 35px;
  padding: 20px 40px 60px;
}

.no-results {
  color: white;
  text-align: center;
  font-size: 22px;
  margin-top: 40px;
}
</style>