<template>
  <nav>
    <router-link to="/">Inicio</router-link>
    <router-link to="/contenido">Contenido</router-link>
    <router-link to="/formulario">Formulario</router-link>
  </nav>
  <router-view />
</template>

<style scoped>
nav {
  display: flex;
  gap: 1rem;
  padding: 1rem;
  background: #1e1329;
}

a {
  color: white;
  text-decoration: none;
}
</style>

