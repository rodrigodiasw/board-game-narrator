<script setup>
defineEmits(['selecionar-jogo'])

const jogos = [
  {
    id: 'one-night',
    nome: 'One Night Ultimate Werewolf',
    imagem: `${import.meta.env.BASE_URL}games/one-night/capa.jpg`,
  },
  {
    id: 'salem-1692',
    nome: 'Salem 1692 (Rixa é a Bruxa)',
    imagem: `${import.meta.env.BASE_URL}games/salem-1692/capa.jpg`,
  },
  {
    id: 'the-resistence',
    nome: 'The Resistence (Soneka é sempre o espião)',
    imagem: `${import.meta.env.BASE_URL}games/the-resistence/capa.jpg`,
  },
]
</script>

<template>
  <main class="home">
    <header class="header">
      <h1>Board Game Narrator</h1>
      <p>Escolha um jogo para começar</p>
    </header>

    <section class="games">
      <article
        v-for="jogo in jogos"
        :key="jogo.id"
        class="game-card"
        @click="$emit('selecionar-jogo', jogo.id)"
      >
        <div class="cover">
          <img
            :src="jogo.imagem"
            :alt="jogo.nome"
          >
        </div>

        <h2>{{ jogo.nome }}</h2>
      </article>
    </section>
  </main>
</template>

<style scoped>
* {
  box-sizing: border-box;
}

.home {
  min-height: 100vh;
  width: 100%;
  padding: 40px 30px;
  background: #111318;
  color: #fff;
}

.header {
  text-align: center;
  margin-bottom: 35px;
}

.header h1 {
  margin: 0 0 8px;
  font-size: 36px;
  font-weight: 700;
}

.header p {
  margin: 0;
  color: #9da2ad;
  font-size: 15px;
}

/* Grade dos jogos */
.games {
  width: 100%;
  max-width: 1200px;
  margin: 0 auto;

  display: grid;

  grid-template-columns: repeat(5, 1fr);

  gap: 24px 18px;
}

/* Card */
.game-card {
  min-width: 0;
  cursor: pointer;

  transition:
    transform 0.2s ease,
    opacity 0.2s ease;
}

.game-card:hover {
  transform: translateY(-5px);
}

/* Capa */
.cover {
  width: 100%;

  aspect-ratio: 1199 / 1312;

  border-radius: 6px;
  overflow: hidden;

  background: #22252d;

  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.35);
}

.cover img {
  width: 100%;
  height: 100%;

  display: block;

  object-fit: cover;

  transition: transform 0.25s ease;
}

.game-card:hover .cover img {
  transform: scale(1.04);
}

/* Nome do jogo */
.game-card h2 {
  margin: 8px 2px 0;

  font-size: 14px;
  font-weight: 500;

  line-height: 1.3;

  color: #e5e7eb;

  text-align: left;
}

/* Desktop menor */
@media (max-width: 1000px) {
  .games {
    grid-template-columns: repeat(4, 1fr);
  }
}

/* Tablet */
@media (max-width: 750px) {
  .home {
    padding: 30px 20px;
  }

  .games {
    grid-template-columns: repeat(3, 1fr);
    gap: 20px 12px;
  }

  .header h1 {
    font-size: 30px;
  }
}

/* Celular */
@media (max-width: 500px) {
  .home {
    padding: 25px 12px;
  }

  .header {
    margin-bottom: 25px;
  }

  .header h1 {
    font-size: 25px;
  }

  .header p {
    font-size: 14px;
  }

  .games {
    grid-template-columns: repeat(3, 1fr);
    gap: 18px 8px;
  }

  .game-card h2 {
    margin-top: 6px;
    font-size: 11px;
  }

  .cover {
    border-radius: 4px;
  }
}
</style>