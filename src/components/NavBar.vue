<script setup>
import logo from '../assets/cafelogo-bw.png'
</script>

<template>
  <nav class="navbar navbar-expand-lg bg-cafe fixed-top">
    <div class="container">
        <a class="navbar-brand text-white d-flex align-items-center gap-2 logo-text" href="#inicio">
            <img :src="logo" alt="Logo de Cortadito" class="img-fluid" style="width: 60px;" />
            CORTADITO
        </a>

        <button
        class="navbar-toggler"
        type="button"
        data-bs-toggle="collapse"
        data-bs-target="#menu"
        aria-controls="menu"
        aria-expanded="false"
        aria-label="Abrir navegación"
        >
        <span class="navbar-toggler-icon"></span>
        </button>

        <div class="collapse navbar-collapse" id="menu">
        <ul class="navbar-nav ms-auto">
            <li class="nav-item">
            <a class="nav-link text-white" href="#inicio">Inicio</a>
            </li>
            <li class="nav-item">
            <a class="nav-link text-white" href="#carta">Nuestra carta</a>
            </li>
            <li class="nav-item">
            <a class="nav-link text-white" href="#horarios">Horarios</a>
            </li>
            <li class="nav-item">
            <a class="nav-link text-white" href="#contacto">Contacto</a>
            </li>
        </ul>
        </div>
    </div>
  </nav>
</template>