<script setup>
import cafe1 from '../assets/cafe1.webp'
import cafe2 from '../assets/cafe2.webp'
import cafe3 from '../assets/cafe3.webp'
import cafe4 from '../assets/cafe4.webp'
import cafe5 from '../assets/cafe5.webp'

import cafe1movil from '../assets/cafe1movil.webp'
import cafe2movil from '../assets/cafe2movil.webp'
import cafe3movil from '../assets/cafe3movil.webp'
import cafe4movil from '../assets/cafe4movil.webp'
import cafe5movil from '../assets/cafe5movil.webp'
</script>

<template>
  <div id="carruselCafe" class="carousel slide carrusel-cafe">
    <div class="carousel-inner">
        <div class="carousel-item active">
        <picture>
            <source media="(max-width: 576px)" :srcset="cafe1movil">
            <img :src="cafe1" class="d-block w-100" alt="Imagen del interior de la cafetería en tonos crema, con sillas y mesas de madera">
        </picture>
        </div>

        <div class="carousel-item">
        <picture>
            <source media="(max-width: 576px)" :srcset="cafe2movil">
            <img :src="cafe2" class="d-block w-100" alt="Camarero retirando el exceso de café con el dedo">
        </picture>
        </div>

        <div class="carousel-item">
        <picture>
            <source media="(max-width: 576px)" :srcset="cafe3movil">
            <img :src="cafe3" class="d-block w-100" alt="Barra de la cafetería con pared de madera">
        </picture>
        </div>

        <div class="carousel-item">
        <picture>
            <source media="(max-width: 576px)" :srcset="cafe4movil">
            <img :src="cafe4" class="d-block w-100" alt="Mesa con tazas de café y manos de dos amigas">
        </picture>
        </div>

        <div class="carousel-item">
        <picture>
            <source media="(max-width: 576px)" :srcset="cafe5movil">
            <img :src="cafe5" class="d-block w-100" alt="Café en una bandeja de madera">
        </picture>
        </div>
    </div>
    
    <button class="carousel-control-prev" type="button" data-bs-target="#carruselCafe" data-bs-slide="prev">
        <span class="carousel-control-prev-icon" aria-hidden="true"></span>
        <span class="visually-hidden">Anterior</span>
    </button>

    <button class="carousel-control-next" type="button" data-bs-target="#carruselCafe" data-bs-slide="next">
        <span class="carousel-control-next-icon" aria-hidden="true"></span>
        <span class="visually-hidden">Siguiente</span>
    </button>
  </div>
</template>