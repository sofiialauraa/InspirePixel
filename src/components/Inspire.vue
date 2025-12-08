<script setup>
import axios from "axios";
import { ref, onMounted } from "vue";
import Card from "./Card.vue";

const imagens = ref([]);
async function requisicaoApi(){
  const resposta = await axios.get("https://picsum.photos/v2/list?page=3&limit=30");
  return resposta.data;
}

onMounted(async()=>{imagens.value = await requisicaoApi()})
</script>
<template>
  <h2>Inspire-se</h2>
  <section class="inspire">
    <Card
      v-for="imagem in imagens" 
      :key="imagem.id"
      :imagem="imagem.download_url"
    />
  </section>
</template>
<style scoped lang="scss">
.inspire, h2{
    display: flex;
    justify-content: space-between;
    gap: 10px;
    margin: 2rem;
}
</style>