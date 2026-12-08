<script setup>
defineEmits(['selecionar-jogo'])
</script>

<template>
  <main class="home">
    <h1>Board Game Narrator</h1>

    <p class="subtitle">
      Escolha o jogo
    </p>

    <div class="games">
      <button
        class="game-card"
        @click="$emit('selecionar-jogo', 'one-night')"
      >
        <div class="game-card-content">
          <h2>One Night</h2>
          <p>Ultimate Werewolf</p>
        </div>
      </button>

      <button
        class="game-card"
        @click="$emit('selecionar-jogo', 'salem-1692')"
      >
        <div class="game-card-content">
          <h2>Salem 1692</h2>
          <p>Narrador</p>
        </div>
      </button>
    </div>
  </main>
</template>

<style scoped>
.home {
  width: 100%;
  max-width: 1000px;
  min-height: 100vh;
  margin: 0 auto;
  padding: 40px 20px;
  text-align: center;
}

h1 {
  margin-bottom: 10px;
}

.subtitle {
  margin-bottom: 30px;
  font-size: 20px;
}

.games {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 20px;
}

.game-card {
  min-height: 220px;
  border: 0;
  border-radius: 12px;
  cursor: pointer;
  padding: 20px;
  background: #2a2a2a;
  color: white;
  transition: transform 0.2s, box-shadow 0.2s;
}

.game-card:hover {
  transform: translateY(-4px);
}

.game-card h2 {
  margin: 0 0 8px;
}

.game-card p {
  margin: 0;
}

@media (max-width: 600px) {
  .home {
    padding: 30px 15px;
  }

  .games {
    grid-template-columns: 1fr;
  }

  .game-card {
    min-height: 160px;
  }
}
</style>