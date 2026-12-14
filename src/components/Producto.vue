<script setup>
  defineProps({
    nombre: String,
    descripcion: String,
    precio: Number,
    imagen: String,
    nuevo: Boolean,
    vegano: Boolean
  })
</script>

<template>
  <div class="card h-100 border-0">
    <img :src="imagen" class="card-img-top img-fluid" :alt="nombre">

    <div class="card-body">
      <h5 class="card-title fw-bold" style="color: var(--color-cafe);">{{ nombre }}</h5>
      <p class="card-text">{{ descripcion }}</p>
      <p class="fw-bold">{{ precio }} €</p>
      <div class="mb-2">
        <span v-if="nuevo" class="badge text-bg-success me-2">Nuevo</span>
        <span v-if="vegano" class="badge text-bg-success">Vegano</span>
      </div>
    </div>
  </div>
</template>