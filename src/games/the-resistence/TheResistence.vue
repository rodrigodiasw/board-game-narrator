<script setup>
import { ref, computed } from 'vue'
import { personagens } from './personagens'

defineEmits(['voltar'])

const selecionados = ref([])
const emReproducao = ref(false)
const indiceAtual = ref(0)

const fila = computed(() => {
  return personagens
    .filter(personagem => selecionados.value.includes(personagem.id))
    .filter(personagem => personagem.video)
    .sort((a, b) => a.ordem - b.ordem)
})

const personagemAtual = computed(() => {
  return fila.value[indiceAtual.value]
})

function alternarPersonagem(id) {
  if (selecionados.value.includes(id)) {
    selecionados.value = selecionados.value.filter(
      item => item !== id
    )
  } else {
    selecionados.value.push(id)
  }
}

function iniciarNoite() {
  if (fila.value.length === 0) {
    alert('Selecione pelo menos um personagem.')
    return
  }

  indiceAtual.value = 0
  emReproducao.value = true
}

function proximoVideo() {
  if (indiceAtual.value < fila.value.length - 1) {
    indiceAtual.value++
  } else {
    emReproducao.value = false
  }
}

function finalizarNoite() {
  emReproducao.value = false
  indiceAtual.value = 0
}
</script>

<template>
  <main class="game">
    <button
      v-if="!emReproducao"
      class="back-button"
      @click="$emit('voltar')"
    >
      ← Voltar
    </button>

    <h1>Salem 1692</h1>

    <div v-if="!emReproducao">
      <h2>Selecione o acontecimento</h2>

      <div class="cards">
        <div
          v-for="personagem in personagens"
          :key="personagem.id"
          class="card"
          :class="{
            selecionada: selecionados.includes(personagem.id)
          }"
          @click="alternarPersonagem(personagem.id)"
        >
          <img
            :src="personagem.imagem"
            :alt="personagem.nome"
          >

          <div
            v-if="selecionados.includes(personagem.id)"
            class="check"
          >
            ✓
          </div>
        </div>
      </div>

      <button
        class="start-button"
        @click="iniciarNoite"
      >
        ▶ Iniciar Narração
      </button>
    </div>

    <div v-else class="player">
      <h2>{{ personagemAtual.nome }}</h2>

      <video
        :src="personagemAtual.video"
        controls
        autoplay
        @ended="proximoVideo"
      />

      <p>
        {{ indiceAtual + 1 }} / {{ fila.length }}
      </p>

      <button @click="finalizarNoite">
        Encerrar noite
      </button>
    </div>
  </main>
</template>

<style scoped>
.game {
  width: 100%;
  max-width: 1000px;
  margin: 0 auto;
  padding: 20px;
}

.back-button {
  margin-bottom: 20px;
}

.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(140px, 180px));
  gap: 16px;
  margin-top: 20px;
}

.card {
  position: relative;
  width: 100%;
  cursor: pointer;
  border: 3px solid transparent;
  border-radius: 8px;
  overflow: hidden;
}

.card img {
  display: block;
  width: 100%;
  height: auto;
}

.card.selecionada {
  border-color: #42b883;
}

.check {
  position: absolute;
  top: 8px;
  right: 8px;
  width: 28px;
  height: 28px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #42b883;
  color: white;
  border-radius: 50%;
  font-weight: bold;
}

.start-button {
  margin-top: 25px;
}

.player video {
  display: block;
  width: 100%;
  max-width: 800px;
  height: auto;
}

@media (max-width: 600px) {
  .game {
    padding: 15px;
  }

  .cards {
    grid-template-columns: repeat(2, 1fr);
    gap: 10px;
  }
}
</style>