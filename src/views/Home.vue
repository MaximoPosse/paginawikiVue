<template>
  <section class="home">
    <img src="@/assets/sabrina.webp" alt="Sabrina Carpenter" class="cover" />
    <h1>Sabrina Carpenter</h1>
    <p>Cantante, compositora y actriz con un estilo pop muy reconocible.</p>
    <router-link to="/contenido">Ver contenido</router-link>
  </section>
</template>

<style scoped>
.home {
  padding: 2rem 1rem 4rem;
  text-align: center;
}

.cover {
  width: min(100%, 520px);
  height: 420px;
  object-fit: cover;
  border-radius: 20px;
  display: block;
  margin: 0 auto 1.5rem;
  box-shadow: 0 12px 30px rgba(0, 0, 0, 0.25);
}
 
h1 {
  font-size: 2.5rem;
  margin-bottom: 1rem;
}

p {
  margin-bottom: 1.5rem;
  color: #f3e9ff;
}

a {
  color: #1d132b;
  background: #f7d8ed;
  padding: 0.7rem 1rem;
  border-radius: 999px;
  text-decoration: none;
  font-weight: 700;
}
</style>
