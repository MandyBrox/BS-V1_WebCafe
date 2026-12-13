<script setup>
import NavBar from './components/NavBar.vue'
import Carrusel from './components/Carrusel.vue'
import Carta from './components/Carta.vue'
import Horario from './components/Horario.vue'
import PieDePagina from './components/PieDePagina.vue'
</script>

<template>
  <NavBar />

  <main>
    <section id="inicio">
      <Carrusel />
    </section>

    <section id="carta">
      <Carta />
    </section>

    <section id="horarios">
      <Horario />
    </section>
  </main>

  <section id="contacto">
    <PieDePagina />
  </section>
</template>