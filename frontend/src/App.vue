<script setup>
import { ref, onMounted } from 'vue'

const message = ref('Chargement...')
const dbStatus = ref(null)

onMounted(async () => {
  try {
    const res = await fetch('http://api.localhost/')
    const data = await res.json()
    message.value = data.message

    const dbRes = await fetch('http://api.localhost/db-status')
    const dbData = await dbRes.json()
    dbStatus.value = dbData
  } catch (err) {
    message.value = "Erreur de connexion au backend : " + err.message
  }
})
</script>

<template>
  <div class="container">
    <h1>Hello World Vue.js</h1>
    
    <div class="card">
      <h2>Message Backend :</h2>
      <p class="message">{{ message }}</p>
    </div>

    <div class="card" v-if="dbStatus">
      <h2>Statut BDD :</h2>
      <p :class="['status', dbStatus.status]">
        {{ dbStatus.status === 'connected' ? '✅ Connectée' : '❌ Non connectée' }}
      </p>
      <p v-if="dbStatus.message" class="error-msg">{{ dbStatus.message }}</p>
    </div>
  </div>
</template>