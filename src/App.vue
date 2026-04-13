<script setup>
import { ref, onMounted } from 'vue'
import PersonCard from './components/PersonCard.vue'

// Daten hier
const persons = ref([])

onMounted(async () => {

  try {
    const response = await fetch('https://fakerapi.it/api/v2/persons?_quantity=10')
    const data = await response.json()
    persons.value = data.data
  } catch (err) {
    console.log("Fehler beim Laden:", err)
  }

})

</script>




<template>

  <div class="container">

    <PersonCard
      v-for="p in persons"
      :key="p.id"
      :person="p"
    />

  </div>

</template>


<style>

.container {
  display: flex;
  flex-wrap: wrap;
}

</style>
