<template>
  <div class="card">

    <h2>
      {{ person.firstname }} {{ person.lastname }}
    </h2>

    <p>
      {{ person.email }}
    </p>

  </div>
</template>


<script setup>



defineProps({
  person: Object
})

</script>


<style>

.card {
  border: 1px solid #ccc;
  padding: 12px;
  margin: 10px;
  border-radius: 8px;

  width: 250px;
}

</style>