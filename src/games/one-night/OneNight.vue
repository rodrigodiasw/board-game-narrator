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
      ← Voltar aos jogos
    </button>

    <header class="game-header">
      <h1>One Night Ultimate Werewolf</h1>

      <p v-if="!emReproducao">
        Escolha os personagens que participarão desta noite
      </p>
    </header>

    <section v-if="!emReproducao" class="selection">
      <div class="section-title">
        <span>PERSONAGENS</span>

        <span class="selected-count">
          {{ selecionados.length }} selecionado(s)
        </span>
      </div>

      <div class="cards">
        <article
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

          <div class="card-overlay"></div>

          <div
            v-if="selecionados.includes(personagem.id)"
            class="check"
          >
            ✓
          </div>

          <div class="card-name">
            {{ personagem.nome }}
          </div>
        </article>
      </div>

      <div class="action">
        <button
          class="start-button"
          @click="iniciarNoite"
        >
          <span>▶</span>
          Iniciar noite
        </button>
      </div>
    </section>

    <section v-else class="player">
      <div class="player-header">
        <span class="player-label">NARRAÇÃO</span>

        <h2>{{ personagemAtual.nome }}</h2>

        <p>
          {{ indiceAtual + 1 }} de {{ fila.length }}
        </p>
      </div>

      <div class="video-wrapper">
        <video
          :src="personagemAtual.video"
          controls
          autoplay
          @ended="proximoVideo"
        />
      </div>

      <button
        class="finish-button"
        @click="finalizarNoite"
      >
        Encerrar noite
      </button>
    </section>
  </main>
</template>

<style scoped>
* {
  box-sizing: border-box;
}

.game {
  min-height: 100vh;
  width: 100%;

  padding: 30px 30px 60px;

  background:
    radial-gradient(
      circle at center,
      rgba(255, 255, 255, 0.025),
      transparent 60%
    ),
    linear-gradient(
      rgba(255, 255, 255, 0.015) 1px,
      transparent 1px
    ),
    linear-gradient(
      90deg,
      rgba(255, 255, 255, 0.015) 1px,
      transparent 1px
    ),
    #101114;

  background-size:
    auto,
    32px 32px,
    32px 32px,
    auto;

  color: #f2f0eb;
}

/* Voltar */

.back-button {
  display: inline-flex;
  align-items: center;

  padding: 8px 12px;

  border: 1px solid #34363b;
  border-radius: 6px;

  background: #17191d;
  color: #b9b6ae;

  font-size: 13px;

  cursor: pointer;

  transition:
    color 0.2s ease,
    border-color 0.2s ease,
    background 0.2s ease;
}

.back-button:hover {
  color: #f2f0eb;
  border-color: #c9a45c;
  background: #1e2126;
}

/* Cabeçalho */

.game-header {
  max-width: 1100px;
  margin: 25px auto 40px;

  text-align: center;
}

.game-header h1 {
  margin: 0;

  color: #f2f0eb;

  font-size: clamp(1.8rem, 4vw, 2.8rem);
  font-weight: 700;

  letter-spacing: 0.04em;
}

.game-header p {
  margin: 10px 0 0;

  color: #b9b6ae;

  font-size: 15px;
}

/* Seleção */

.selection {
  width: min(1100px, 100%);
  margin: 0 auto;
}

.section-title {
  display: flex;
  align-items: center;
  justify-content: space-between;

  margin-bottom: 18px;

  padding-bottom: 10px;

  border-bottom: 1px solid #34363b;

  color: #c9a45c;

  font-size: 13px;
  font-weight: 700;

  letter-spacing: 0.12em;
}

.selected-count {
  color: #77756f;

  font-size: 11px;
  font-weight: 500;

  letter-spacing: 0;
}

/* Cartas */

.cards {
  display: grid;

  grid-template-columns: repeat(5, minmax(0, 1fr));

  gap: 16px;
}

.card {
  position: relative;

  overflow: hidden;

  aspect-ratio: 2 / 3;

  border: 2px solid #34363b;
  border-radius: 8px;

  background: #17191d;

  cursor: pointer;

  box-shadow:
    0 8px 20px rgba(0, 0, 0, 0.4);

  transition:
    transform 0.2s ease,
    border-color 0.2s ease,
    box-shadow 0.2s ease;
}

.card:hover {
  transform: translateY(-5px);

  border-color: #77756f;

  box-shadow:
    0 14px 28px rgba(0, 0, 0, 0.6);
}

.card img {
  width: 100%;
  height: 100%;

  display: block;

  object-fit: cover;

  transition: transform 0.3s ease;
}

.card:hover img {
  transform: scale(1.04);
}

/* Carta selecionada */

.card.selecionada {
  border-color: #c9a45c;

  box-shadow:
    0 0 0 1px #c9a45c,
    0 12px 30px rgba(0, 0, 0, 0.65);
}

.card.selecionada::after {
  content: '';

  position: absolute;
  inset: 0;

  border: 3px solid rgba(201, 164, 92, 0.35);

  pointer-events: none;
}

/* Overlay inferior */

.card-overlay {
  position: absolute;

  left: 0;
  right: 0;
  bottom: 0;

  height: 35%;

  background: linear-gradient(
    transparent,
    rgba(0, 0, 0, 0.8)
  );

  pointer-events: none;
}

/* Nome */

.card-name {
  position: absolute;

  left: 10px;
  right: 10px;
  bottom: 10px;

  color: #f2f0eb;

  font-size: 13px;
  font-weight: 600;

  line-height: 1.2;

  text-shadow:
    0 2px 4px rgba(0, 0, 0, 0.9);

  pointer-events: none;
}

/* Check */

.check {
  position: absolute;

  top: 8px;
  right: 8px;

  z-index: 2;

  width: 30px;
  height: 30px;

  display: flex;
  align-items: center;
  justify-content: center;

  border: 2px solid #f2f0eb;
  border-radius: 50%;

  background: #c9a45c;

  color: #101114;

  font-size: 17px;
  font-weight: 900;

  box-shadow:
    0 3px 8px rgba(0, 0, 0, 0.5);
}

/* Botão iniciar */

.action {
  display: flex;
  justify-content: center;

  margin-top: 35px;
}

.start-button {
  min-width: 220px;

  padding: 14px 24px;

  border: 1px solid #c9a45c;
  border-radius: 7px;

  background: #c9a45c;
  color: #101114;

  font-size: 14px;
  font-weight: 700;

  letter-spacing: 0.04em;

  cursor: pointer;

  box-shadow:
    0 8px 20px rgba(0, 0, 0, 0.4);

  transition:
    transform 0.2s ease,
    background 0.2s ease,
    box-shadow 0.2s ease;
}

.start-button span {
  margin-right: 7px;
}

.start-button:hover {
  transform: translateY(-2px);

  background: #dfbb72;

  box-shadow:
    0 12px 25px rgba(0, 0, 0, 0.55);
}

/* Player */

.player {
  width: min(900px, 100%);
  margin: 0 auto;

  text-align: center;
}

.player-header {
  margin-bottom: 25px;
}

.player-label {
  display: block;

  margin-bottom: 8px;

  color: #c9a45c;

  font-size: 11px;
  font-weight: 700;

  letter-spacing: 0.15em;
}

.player-header h2 {
  margin: 0;

  color: #f2f0eb;

  font-size: clamp(1.5rem, 4vw, 2.2rem);
}

.player-header p {
  margin: 8px 0 0;

  color: #77756f;

  font-size: 13px;
}

.video-wrapper {
  overflow: hidden;

  border: 1px solid #34363b;
  border-radius: 10px;

  background: #000;

  box-shadow:
    0 15px 35px rgba(0, 0, 0, 0.65);
}

.player video {
  display: block;

  width: 100%;
  height: auto;
}

.finish-button {
  margin-top: 25px;

  padding: 11px 22px;

  border: 1px solid #34363b;
  border-radius: 6px;

  background: #17191d;
  color: #b9b6ae;

  font-size: 13px;

  cursor: pointer;

  transition:
    color 0.2s ease,
    border-color 0.2s ease,
    background 0.2s ease;
}

.finish-button:hover {
  color: #f2f0eb;
  border-color: #c9a45c;
  background: #1e2126;
}

/* Tablet */

@media (max-width: 900px) {
  .cards {
    grid-template-columns: repeat(4, minmax(0, 1fr));
  }
}

/* Celular */

@media (max-width: 600px) {
  .game {
    padding: 20px 14px 45px;
  }

  .game-header {
    margin: 20px auto 30px;
  }

  .game-header h1 {
    font-size: 24px;
  }

  .game-header p {
    font-size: 13px;
  }

  .cards {
    grid-template-columns: repeat(3, minmax(0, 1fr));

    gap: 10px;
  }

  .card {
    border-radius: 6px;
  }

  .card-name {
    left: 7px;
    right: 7px;
    bottom: 7px;

    font-size: 10px;
  }

  .check {
    top: 5px;
    right: 5px;

    width: 25px;
    height: 25px;

    font-size: 14px;
  }

  .section-title {
    font-size: 11px;
  }

  .selected-count {
    font-size: 10px;
  }

  .start-button {
    width: 100%;
  }
}
</style>