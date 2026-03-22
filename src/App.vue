<script setup>
import { ref , onMounted } from 'vue';

const id = ref(0);
const name = ref('');
onMounted( async () => {
  // const response = await fetch("http://127.0.0.1:8787")
  // name.value = await response.text()
  fetch('https://worker-api.motedee02.workers.dev/show-employees')
  .then(res => res.json())
  .then(data => {
    data.forEach(d => {
      id.value = d['id'];
      name.value = d['name'];
    });
  })
});
</script>

<template>
  <table border="1">
    <thead>
      <tr>
        <th>No</th>
        <th>Name</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>{{ id ?? 0 }}</td>
        <td>{{ name ?? 'NULL' }}</td>
      </tr>
    </tbody>
  </table>
</template>

<style scoped>
  table{
    border-collapse: collapse;
  }
  tr th, tr td{
    text-align: left;
    padding: 5px;
  }
</style>
