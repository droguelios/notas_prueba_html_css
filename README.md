# notas_prueba_html_css
# 📘 Guía Completa de CSS

## Índice
1. [Flexbox](#flexbox)
2. [Grid](#grid)
3. [Animaciones](#animaciones)
4. [Responsive Design](#responsive-design)
5. [Recursos Adicionales](#recursos-adicionales)

---

## 🎯 Flexbox

Flexbox es perfecto para layouts en **una dimensión** (fila o columna).

### Conceptos Básicos

```css
.contenedor {
    display: flex;
    /* Dirección del eje principal */
    flex-direction: row; /* row | column | row-reverse | column-reverse */
    
    /* Alineación horizontal (eje principal) */
    justify-content: flex-start; /* flex-start | center | flex-end | space-between | space-around | space-evenly */
    
    /* Alineación vertical (eje cruzado) */
    align-items: stretch; /* stretch | flex-start | center | flex-end | baseline */
    
    /* Permitir saltos de línea */
    flex-wrap: nowrap; /* nowrap | wrap | wrap-reverse */
    
    /* Espacio entre elementos */
    gap: 20px;
}
```

### Propiedades de los Hijos

```css
.hijo {
    /* Capacidad de crecer */
    flex-grow: 1; /* Número: cuánto puede crecer */
    
    /* Capacidad de encogerse */
    flex-shrink: 1; /* Número: cuánto puede encogerse */
    
    /* Tamaño base */
    flex-basis: 200px; /* Tamaño inicial antes de distribuir espacio */
    
    /* Atajo para grow, shrink y basis */
    flex: 1 1 200px; /* grow shrink basis */
    
    /* Alineación individual */
    align-self: center; /* Sobrescribe align-items del padre */
}
```

### Ejemplos Prácticos

**Centrar perfectamente:**
```css
.centrado {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
}
```

**Navbar horizontal:**
```css
.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1rem 2rem;
}
```

**Cards en fila con espacio igual:**
```css
.cards {
    display: flex;
    gap: 20px;
}

.card {
    flex: 1; /* Todos ocupan el mismo espacio */
}
```

---

## 🎨 Grid

Grid es perfecto para layouts en **dos dimensiones** (filas y columnas).

### Conceptos Básicos

```css
.contenedor {
    display: grid;
    
    /* Definir columnas */
    grid-template-columns: 200px 1fr 2fr; /* 3 columnas: fija, flexible, más flexible */
    grid-template-columns: repeat(3, 1fr); /* 3 columnas iguales */
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); /* Responsive automático */
    
    /* Definir filas */
    grid-template-rows: 100px auto 200px;
    
    /* Espacio entre celdas */
    gap: 20px; /* row-gap y column-gap */
    
    /* Áreas con nombre */
    grid-template-areas:
        "header header header"
        "sidebar content content"
        "footer footer footer";
}
```

### Propiedades de los Hijos

```css
.hijo {
    /* Posicionar en columnas */
    grid-column: 1 / 3; /* Desde línea 1 hasta 3 */
    grid-column: span 2; /* Ocupar 2 columnas */
    
    /* Posicionar en filas */
    grid-row: 1 / 3;
    grid-row: span 2;
    
    /* Usar áreas nombradas */
    grid-area: header;
    
    /* Alineación individual */
    justify-self: center; /* Horizontal */
    align-self: center; /* Vertical */
}
```

### Ejemplos Prácticos

**Layout básico:**
```css
.layout {
    display: grid;
    grid-template-columns: 250px 1fr;
    grid-template-rows: auto 1fr auto;
    gap: 20px;
    min-height: 100vh;
}

.header { grid-column: 1 / -1; } /* Ocupa todas las columnas */
.sidebar { grid-row: 2; }
.main { grid-row: 2; }
.footer { grid-column: 1 / -1; }
```

**Galería responsive:**
```css
.galeria {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
}
```

**Dashboard complejo:**
```css
.dashboard {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    grid-template-rows: repeat(3, 200px);
    gap: 15px;
}

.widget-grande {
    grid-column: span 2;
    grid-row: span 2;
}
```

---

## ✨ Animaciones

### Transiciones

Para cambios suaves de propiedades.

```css
.elemento {
    /* Propiedad básica */
    transition: all 0.3s ease;
    
    /* Transición específica */
    transition: background-color 0.3s ease, transform 0.5s ease-in-out;
    
    /* Propiedades individuales */
    transition-property: opacity, transform;
    transition-duration: 0.3s, 0.5s;
    transition-timing-function: ease, ease-in-out;
    transition-delay: 0s, 0.2s;
}

.elemento:hover {
    background-color: blue;
    transform: scale(1.1);
}
```

**Timing functions comunes:**
- `ease` - Lento al inicio y final
- `ease-in` - Lento al inicio
- `ease-out` - Lento al final
- `ease-in-out` - Muy lento al inicio y final
- `linear` - Velocidad constante
- `cubic-bezier(0.4, 0, 0.2, 1)` - Personalizado

### Animaciones con @keyframes

Para animaciones más complejas y repetitivas.

```css
/* Definir la animación */
@keyframes aparecer {
    0% {
        opacity: 0;
        transform: translateY(20px);
    }
    100% {
        opacity: 1;
        transform: translateY(0);
    }
}

/* Aplicar la animación */
.elemento {
    animation: aparecer 0.5s ease forwards;
    
    /* Propiedades completas */
    animation-name: aparecer;
    animation-duration: 1s;
    animation-timing-function: ease;
    animation-delay: 0.2s;
    animation-iteration-count: infinite; /* 1, 2, 3, infinite */
    animation-direction: normal; /* normal | reverse | alternate | alternate-reverse */
    animation-fill-mode: forwards; /* none | forwards | backwards | both */
    animation-play-state: running; /* running | paused */
}
```

### Ejemplos de Animaciones

**Fade in:**
```css
@keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
}

.fade-in {
    animation: fadeIn 0.5s ease;
}
```

**Bounce:**
```css
@keyframes bounce {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-20px); }
}

.bounce {
    animation: bounce 1s ease infinite;
}
```

**Rotación continua:**
```css
@keyframes girar {
    from { transform: rotate(0deg); }
    to { transform: rotate(360deg); }
}

.girando {
    animation: girar 2s linear infinite;
}
```

**Pulso:**
```css
@keyframes pulso {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.05); }
}

.pulso {
    animation: pulso 2s ease infinite;
}
```

**Slide in desde la izquierda:**
```css
@keyframes slideInLeft {
    from {
        transform: translateX(-100%);
        opacity: 0;
    }
    to {
        transform: translateX(0);
        opacity: 1;
    }
}

.slide-in {
    animation: slideInLeft 0.6s ease;
}
```

---

## 📱 Responsive Design

### Media Queries

```css
/* Móvil primero (Mobile First) */
.elemento {
    width: 100%;
}

/* Tablet y más grande */
@media (min-width: 768px) {
    .elemento {
        width: 50%;
    }
}

/* Desktop */
@media (min-width: 1024px) {
    .elemento {
        width: 33.333%;
    }
}

/* Desktop grande */
@media (min-width: 1440px) {
    .elemento {
        width: 25%;
    }
}
```

### Breakpoints Comunes

```css
/* Móvil pequeño */
@media (max-width: 480px) { }

/* Móvil */
@media (max-width: 768px) { }

/* Tablet */
@media (min-width: 768px) and (max-width: 1024px) { }

/* Desktop */
@media (min-width: 1024px) { }

/* Desktop grande */
@media (min-width: 1440px) { }

/* Ultra wide */
@media (min-width: 1920px) { }
```

### Otras Media Queries Útiles

```css
/* Orientación */
@media (orientation: portrait) { }
@media (orientation: landscape) { }

/* Modo oscuro */
@media (prefers-color-scheme: dark) {
    body {
        background: #000;
        color: #fff;
    }
}

/* Animaciones reducidas */
@media (prefers-reduced-motion: reduce) {
    * {
        animation: none !important;
        transition: none !important;
    }
}

/* Resolución de pantalla */
@media (min-resolution: 2dppx) { /* Pantallas retina */ }
```

### Unidades Responsive

```css
.elemento {
    /* Relativo al viewport */
    width: 50vw; /* 50% del ancho del viewport */
    height: 100vh; /* 100% del alto del viewport */
    font-size: 5vmin; /* 5% del lado más pequeño */
    font-size: 5vmax; /* 5% del lado más grande */
    
    /* Relativo a la fuente raíz */
    padding: 2rem; /* Relativo al font-size del html */
    
    /* Relativo al elemento padre */
    width: 50%; /* 50% del padre */
    font-size: 1.2em; /* 1.2x el tamaño del padre */
    
    /* Responsive con clamp */
    font-size: clamp(1rem, 2vw, 3rem); /* Mínimo, preferido, máximo */
    width: clamp(300px, 50%, 800px);
}
```

### Contenedores Responsive

```css
/* Container con max-width */
.container {
    width: 100%;
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
}

/* Grid responsive automático */
.grid-responsive {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
}

/* Flex que cambia a columna en móvil */
.flex-responsive {
    display: flex;
    gap: 20px;
}

@media (max-width: 768px) {
    .flex-responsive {
        flex-direction: column;
    }
}
```

### Imágenes Responsive

```css
/* Imagen que se adapta */
img {
    max-width: 100%;
    height: auto;
}

/* Imagen con object-fit */
.imagen-cover {
    width: 100%;
    height: 300px;
    object-fit: cover; /* cover | contain | fill | none | scale-down */
    object-position: center;
}

/* Imágenes diferentes según tamaño */
/* En HTML: */
/*
<picture>
    <source media="(min-width: 1024px)" srcset="imagen-grande.jpg">
    <source media="(min-width: 768px)" srcset="imagen-mediana.jpg">
    <img src="imagen-pequeña.jpg" alt="">
</picture>
*/
```

### Tips Responsive

```css
/* Ocultar en móvil */
@media (max-width: 768px) {
    .desktop-only {
        display: none;
    }
}

/* Mostrar solo en móvil */
.mobile-only {
    display: block;
}

@media (min-width: 769px) {
    .mobile-only {
        display: none;
    }
}

/* Texto responsive */
.texto-responsive {
    font-size: clamp(1rem, 2.5vw, 2rem);
    line-height: 1.5;
}

/* Espaciado responsive */
.seccion {
    padding: clamp(2rem, 5vw, 4rem);
}
```

---

## 🎓 Recursos Adicionales

### Herramientas Útiles

- **Flexbox Froggy** - Juego para aprender Flexbox: https://flexboxfroggy.com
- **Grid Garden** - Juego para aprender Grid: https://cssgridgarden.com
- **Can I Use** - Compatibilidad de propiedades CSS: https://caniuse.com
- **CSS Tricks** - Guías y tutoriales: https://css-tricks.com
- **Cubic Bezier Generator** - Crear timing functions: https://cubic-bezier.com

### Cheat Sheets

```css
/* Centrar absolutamente */
.centrado-absoluto {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
}

/* Aspect ratio */
.aspecto-16-9 {
    aspect-ratio: 16 / 9;
}

/* Truncar texto */
.truncar {
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
}

/* Truncar múltiples líneas */
.truncar-lineas {
    display: -webkit-box;
    -webkit-line-clamp: 3;
    -webkit-box-orient: vertical;
    overflow: hidden;
}

/* Smooth scroll */
html {
    scroll-behavior: smooth;
}

/* Variables CSS */
:root {
    --color-primario: #007bff;
    --espaciado: 20px;
}

.elemento {
    color: var(--color-primario);
    padding: var(--espaciado);
}
```

---

## 🚀 Ejemplo Completo

```css
/* Layout responsive con Grid y Flex */
.page {
    display: grid;
    grid-template-rows: auto 1fr auto;
    min-height: 100vh;
}

.header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1rem 2rem;
    background: var(--color-primario);
    animation: slideDown 0.5s ease;
}

@keyframes slideDown {
    from {
        transform: translateY(-100%);
        opacity: 0;
    }
    to {
        transform: translateY(0);
        opacity: 1;
    }
}

.main {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 2rem;
    padding: 2rem;
}

.card {
    background: white;
    padding: 2rem;
    border-radius: 10px;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.card:hover {
    transform: translateY(-5px);
    box-shadow: 0 10px 20px rgba(0,0,0,0.1);
}

@media (max-width: 768px) {
    .header {
        flex-direction: column;
        gap: 1rem;
    }
    
    .main {
        grid-template-columns: 1fr;
        padding: 1rem;
    }
}
```

---

¡Practica y experimenta! CSS es más fácil cuando lo usas en proyectos reales. 💪
