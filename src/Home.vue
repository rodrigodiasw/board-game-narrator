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
      <h1>BOARD GAME NARRATOR</h1>
      <p>Sua mesa. Seus jogos.</p>
    </header>

    <section class="games-section">
      <h2>ESCOLHA UM JOGO</h2>

      <div class="games">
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

          <div class="game-info">
            <h3>{{ jogo.nome }}</h3>
            <span>Abrir jogo →</span>
          </div>
        </article>
      </div>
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
  padding: 50px 30px 70px;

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

/* Cabeçalho */

.header {
  text-align: center;
  margin-bottom: 45px;
}

.header h1 {
  margin: 0;

  color: #f2f0eb;

  font-size: clamp(2rem, 5vw, 3.2rem);
  font-weight: 700;
  letter-spacing: 0.08em;
}

.header p {
  margin: 10px 0 0;

  color: #b9b6ae;

  font-size: 16px;
}

/* Título da seção */

.games-section {
  width: min(1100px, 100%);
  margin: 0 auto;
}

.games-section > h2 {
  margin: 0 0 28px;

  color: #c9a45c;

  font-size: 14px;
  font-weight: 700;
  letter-spacing: 0.15em;

  text-align: center;
}

/* Grade */

.games {
  display: grid;

  grid-template-columns: repeat(3, minmax(180px, 260px));

  justify-content: center;

  gap: 28px;
}

/* Card */

.game-card {
  min-width: 0;

  overflow: hidden;

  background: #17191d;

  border: 1px solid #34363b;
  border-radius: 10px;

  box-shadow:
    0 10px 25px rgba(0, 0, 0, 0.45);

  cursor: pointer;

  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease,
    border-color 0.2s ease;
}

.game-card:hover {
  transform: translateY(-6px);

  border-color: #c9a45c;

  box-shadow:
    0 15px 35px rgba(0, 0, 0, 0.65);
}

/* Capa */

.cover {
  width: 100%;

  aspect-ratio: 1199 / 1312;

  overflow: hidden;

  background: #22252d;
}

.cover img {
  width: 100%;
  height: 100%;

  display: block;

  object-fit: cover;

  transition: transform 0.3s ease;
}

.game-card:hover .cover img {
  transform: scale(1.03);
}

/* Informações */

.game-info {
  padding: 14px 16px 16px;
}

.game-info h3 {
  margin: 0;

  color: #f2f0eb;

  font-size: 15px;
  font-weight: 600;

  line-height: 1.3;
}

.game-info span {
  display: block;

  margin-top: 8px;

  color: #c9a45c;

  font-size: 12px;
}

/* Tablet */

@media (max-width: 750px) {
  .home {
    padding: 35px 20px 50px;
  }

  .header {
    margin-bottom: 35px;
  }

  .header h1 {
    font-size: 30px;
  }

  .games {
    grid-template-columns: repeat(3, minmax(0, 1fr));

    gap: 20px 12px;
  }
}

/* Celular */

@media (max-width: 500px) {
  .home {
    padding: 30px 14px 45px;
  }

  .header {
    margin-bottom: 30px;
  }

  .header h1 {
    font-size: 24px;
    letter-spacing: 0.05em;
  }

  .header p {
    font-size: 14px;
  }

  .games-section > h2 {
    margin-bottom: 20px;

    font-size: 12px;
  }

  .games {
    grid-template-columns: repeat(2, minmax(0, 1fr));

    gap: 16px;
  }

  .game-info {
    padding: 10px 12px 12px;
  }

  .game-info h3 {
    font-size: 12px;
  }

  .game-info span {
    margin-top: 6px;
    font-size: 10px;
  }
}
</style>