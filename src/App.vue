<script setup>
  import { ref } from 'vue'
  const url = 'https://ifc.edu.br'
  const atributo = 'href'
  const urlUsuario = ref('')
</script>

<template>
  <div class="container">
    <a v-bind:href="url">Link</a>
    <a v-bind:[atributo]="url">Outro Link</a>
    <input v-model="urlUsuario" type="text" >
    <a v-bind:href="urlUsuario">Link Usuário</a>

  </div>
</template>

<style scoped>
</style>
