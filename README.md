# CORTADITO ☕

Página web responsive para una cafetería ficticia, desarrollado con Vue 3 y Bootstrap 5 para un proyecto de clase.

## Descripción

Cortadito es una página web diseñada para presentar una cafetería de barrio, mostrar su carta de productos y facilitar a los clientes información sobre sus horarios y ubicación.

El diseño utiliza una paleta de colores cálidos inspirada en el café y se adapta a diferentes tamaños de pantalla: móvil, tablet y escritorio.

## Tecnologías utilizadas

- **Vue 3:** desarrollo de la interfaz mediante componentes.
- **Vite:** entorno de desarrollo y compilación.
- **Bootstrap 5:** diseño responsive y componentes interactivos.
- **HTML5 y CSS3:** estructura y estilos personalizados.
- **JavaScript:** lógica de la aplicación.

## Funcionalidades

- Barra de navegación fija con menú desplegable en dispositivos móviles.
- Carrusel de imágenes con diferentes versiones para escritorio y móvil.
- Carta de productos generada dinámicamente mediante `v-for`.
- Componentes reutilizables para mostrar cada producto mediante props.
- Etiquetas dinámicas para destacar productos nuevos y veganos mediante `v-if`.
- Tabla con los horarios de apertura.
- Apartado de contacto con dirección, teléfono, correo electrónico y mapa de Google Maps.
- Diseño responsive adaptado a distintos dispositivos.

## Estructura del proyecto

```text
src/
├── assets/
│   ├── fonts/
│   └── imágenes del proyecto
├── components/
│   ├── NavBar.vue
│   ├── Carrusel.vue
│   ├── Carta.vue
│   ├── Producto.vue
│   ├── Horario.vue
│   └── PieDePagina.vue
├── App.vue
├── main.js
└── style.css
```

## Instalación y ejecución

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/MandyBrox/BS-V1_WebCafe 
   ```

2. Entrar en la carpeta del proyecto:

   ```bash
   cd BS-V1_WebCafe
   ```

3. Instalar las dependencias:

   ```bash
   npm install
   ```

4. Iniciar el servidor de desarrollo:

   ```bash
   npm run dev
   ```

5. Abrir en el navegador la dirección local que muestra Vite en la terminal.

## Diseño responsive

La aplicación se ha probado en tres tamaños de pantalla:

- **Móvil:** menú desplegable, una tarjeta por fila y contenido organizado verticalmente.
- **Tablet:** distribución de dos columnas en la carta y en el apartado de contacto.
- **Escritorio:** distribución de tres columnas en la carta y dos columnas en el apartado de contacto.

## Documentación y recursos externos

Para el desarrollo del proyecto se ha utilizado documentación técnica y asistencia de ChatGPT como apoyo para resolver dudas, comprender conceptos y elaborar o adaptar algunos fragmentos de código.

Los fragmentos propuestos se han revisado, adaptado e integrado en el proyecto, procurando comprender su funcionamiento y poder explicar las decisiones tomadas.

Documentación oficial:

- [Vue.js](https://vuejs.org/guide/introduction.html)
- [Bootstrap 5](https://getbootstrap.com/docs/5.3/getting-started/introduction/)
- [Vite](https://vite.dev/guide/)
