<template>
  <div class="card">
    <div class="image-box">
      <img :src="character.image" :alt="character.name" />
    </div>

    <div class="info">
      <h3>{{ character.name }}</h3>

      <p class="race">
        {{ character.race }} - {{ character.gender }}
      </p>

      <p class="label">Base KI:</p>
      <p class="value">{{ character.ki }}</p>

      <p class="label">Total KI:</p>
      <p class="value">{{ character.maxKi }}</p>

      <p class="label">Affiliation:</p>
      <p class="value">{{ character.affiliation }}</p>
    </div>
  </div>
</template>

<script setup>
defineProps({
  character: {
    type: Object,
    required: true
  }
})
</script>

<style scoped>
.card {
  width: 250px;
  background: #3b3f47;
  border-radius: 8px;
  overflow: hidden;
  transition: 0.3s;
}

.card:hover {
  transform: scale(1.05);
}

.image-box {
  height: 330px;
  background-image: url('https://web.dragonball-api.com/images-compress/89980.webp');
  background-size: cover;
  background-position: center;
  display: flex;
  justify-content: center;
  align-items: flex-end;
}

.image-box img {
  max-height: 330px;
  max-width: 95%;
  object-fit: contain;
}

.info {
  padding: 12px;
}

.info h3 {
  color: white;
  font-size: 22px;
  margin: 0;
  font-weight: bold;
}

.race {
  color: #ffc72c;
  font-weight: bold;
  margin: 5px 0 12px;
}

.label {
  color: white;
  font-weight: bold;
  margin: 8px 0 0;
}

.value {
  color: #ffc72c;
  font-weight: bold;
  margin: 0;
}
</style>