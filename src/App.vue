<script setup>
import { ref } from 'vue'

import Home from './Home.vue'
import OneNight from './games/one-night/OneNight.vue'
import Salem1692 from './games/salem-1692/Salem1692.vue'
import TheResistence from './games/the-resistence/TheResistence.vue'

const jogoAtual = ref(null)

function abrirJogo(jogo) {
  jogoAtual.value = jogo
}

function voltarHome() {
  jogoAtual.value = null
}
</script>

<template>
  <Home
    v-if="jogoAtual === null"
    @selecionar-jogo="abrirJogo"
  />

  <OneNight
    v-else-if="jogoAtual === 'one-night'"
    @voltar="voltarHome"
  />

  <Salem1692
    v-else-if="jogoAtual === 'salem-1692'"
    @voltar="voltarHome"
  />
  <TheResistence
    v-else-if="jogoAtual === 'the-resistence'"
    @voltar="voltarHome"
  />

</template>