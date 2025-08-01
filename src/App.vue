<script setup>
</script>

<template>
  <header>
    <!-- SVG Bunga dengan animasi -->
    <div class="flower">
      <svg viewBox="0 0 200 200" width="125" height="125" xmlns="http://www.w3.org/2000/svg" class="animated-flower">
        <circle cx="100" cy="100" r="20" fill="#FFD700" />
        <g fill="#FF69B4">
          <ellipse cx="100" cy="60" rx="20" ry="30" />
          <ellipse cx="100" cy="140" rx="20" ry="30" />
          <ellipse cx="60" cy="100" rx="30" ry="20" />
          <ellipse cx="140" cy="100" rx="30" ry="20" />
          <ellipse cx="75" cy="75" rx="20" ry="30" transform="rotate(-45 75 75)" />
          <ellipse cx="125" cy="75" rx="20" ry="30" transform="rotate(45 125 75)" />
          <ellipse cx="75" cy="125" rx="20" ry="30" transform="rotate(45 75 125)" />
          <ellipse cx="125" cy="125" rx="20" ry="30" transform="rotate(-45 125 125)" />
        </g>
      </svg>
    </div>

    <div class="wrapper">
      <h1>Happy Girlfriend Day Sayang 💖</h1>
    </div>
  </header>

  <main>
    <p class="message">
      You make my world blossom every day 🌷
    </p>
  </main>
</template>

<style scoped>
header {
  line-height: 1.5;
  text-align: center;
  margin-bottom: 2rem;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.flower {
  margin-bottom: 1rem;
}

/* Animasi: goyang halus seperti bernafas */
.animated-flower {
  animation: sway 4s ease-in-out infinite;
  transform-origin: center;
}

@keyframes sway {
  0% { transform: scale(1) rotate(0deg); }
  25% { transform: scale(1.05) rotate(2deg); }
  50% { transform: scale(1) rotate(0deg); }
  75% { transform: scale(1.05) rotate(-2deg); }
  100% { transform: scale(1) rotate(0deg); }
}

.wrapper h1 {
  font-size: 1.8rem;
  color: #d6336c;
}

.message {
  text-align: center;
  font-size: 1.2rem;
  color: #444;
  padding: 1rem;
  max-width: 600px;
  margin: 0 auto;
}
</style>
