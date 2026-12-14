<script setup>
  import capuchino from '../assets/capuchino.webp'
  import cafeleche from '../assets/cafeleche.webp'
  import cruasan from '../assets/cruasan.webp'
  import tiramisu from '../assets/tiramisu.webp'
  import matchalatte from '../assets/matchalatte.webp'
  import tartazanahoria from '../assets/tartazanahoria.webp'
  import bocadillovegetal from '../assets/bocadillovegetal.webp'
  import tartaalmendra from '../assets/tartaalmendra.webp'
  import cookiechocolate from '../assets/cookiechocolate.webp'

  import Producto from './Producto.vue'

  const productos = [
    {
      nombre: 'Capuchino',
      descripcion: 'Café espresso con leche vaporizada y una suave capa de espuma.',
      precio: 2.80,
      imagen: capuchino,
      nuevo: false,
      vegano: false
    },
    {
      nombre: 'Café con leche',
      descripcion: 'Nuestro café espresso acompañado de leche cremosa.',
      precio: 2.20,
      imagen: cafeleche,
      nuevo: false,
      vegano: false
    },
    {
      nombre: 'Cruasán',
      descripcion: 'Cruasán de mantequilla, recién horneado y crujiente.',
      precio: 2.50,
      imagen: cruasan,
      nuevo: false,
      vegano: false
    },
    {
      nombre: 'Tiramisú',
      descripcion: 'Postre italiano con café, mascarpone y cacao.',
      precio: 4.50,
      imagen: tiramisu,
      nuevo: false,
      vegano: false
    },
    {
      nombre: 'Matcha latte',
      descripcion: 'Té matcha japonés mezclado con leche cremosa.',
      precio: 3.80,
      imagen: matchalatte,
      nuevo: true,
      vegano: true
    },
    {
      nombre: 'Tarta de zanahoria',
      descripcion: 'Bizcocho casero de zanahoria con cobertura de crema.',
      precio: 4.20,
      imagen: tartazanahoria,
      nuevo: false,
      vegano: false
    },
    {
      nombre: 'Bocadillo vegetal',
      descripcion: 'Pan crujiente con vegetales frescos y salsa especial.',
      precio: 5.50,
      imagen: bocadillovegetal,
      nuevo: false,
      vegano: true
    },
    {
      nombre: 'Tarta de almendra',
      descripcion: 'Tarta artesanal de almendra con un toque de canela.',
      precio: 4.00,
      imagen: tartaalmendra,
      nuevo: false,
      vegano: false
    },
    {
      nombre: 'Cookie de chocolate',
      descripcion: 'Galleta casera con trozos de chocolate.',
      precio: 2.80,
      imagen: cookiechocolate,
      nuevo: true,
      vegano: false
    }
  ]
</script>

<template>
  <section id="carta" class="container py-5">
    <h2 class="text-center mb-4">Nuestra carta</h2>

    <div class="row g-4">

      <div v-for="producto in productos" :key="producto.nombre" class="col-12 col-md-6 col-lg-4">
        <Producto 
            :nombre="producto.nombre"
            :descripcion="producto.descripcion"
            :precio="producto.precio"
            :imagen="producto.imagen"
            :nuevo="producto.nuevo"
            :vegano="producto.vegano"
        />
      </div>

    </div>
  </section>
</template>