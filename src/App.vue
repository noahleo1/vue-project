<script setup>
import { ref, onMounted } from 'vue'
import PersonCard from './components/PersonCard.vue'

//  daten  api hier
const persons = ref([])
onMounted(async () => {

  const res = await fetch('http://localhost:8055/items/persons')
  // const res = await fetch('https://fakerapi.it/api/v2/persons?_quantity=10')
  const data = await res.json()
  persons.value = data.data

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
