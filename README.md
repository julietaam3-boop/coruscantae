# CoruscantÆ — Reliquias del Multiverso

Tienda online de objetos mágicos con estética de **fantasía espacial / medieval futurista**.  
Proyecto universitario de e-commerce. Desarrollado en HTML, CSS y JavaScript puro — un único archivo listo para GitHub Pages.

---

## Vista previa

Fondo galáctico animado con nebulosas, estrellas en tres capas de profundidad y estrellas fugaces. Paleta: oro cósmico, cian plasma y violeta arcano sobre espacio profundo. Tipografía Cinzel Decorative + Inter.

---

## Características

### Fondo galáctico inmersivo (Canvas 2D)
- 360 estrellas en 3 capas de paralaje con movimiento vertical suave y parpadeo individual
- 6 nebulosas de colores distintos (rosa, azul, teal, violeta, dorado) con degradados radiales
- 2 capas de polvo cósmico ultrasutil
- Estrellas fugaces generadas aleatoriamente con cola con degradado
- El canvas se redimensiona automáticamente

### Catálogo de productos
- 22 artefactos mágicos ficticios en 6 categorías: Espadas, Armaduras, Pociones, Grimorios, Artefactos, Reliquias
- Cada producto muestra: nombre, categoría, rareza, descripción, precio (en Oro Cósmico) y stock
- Indicador de stock con código de color: verde (amplio) / dorado (disponible) / naranja (escaso) / gris (agotado)
- Efecto glow en hover por categoría

### Carrito de compras
- Botón en el header con badge contador animado
- Panel lateral deslizante (drawer) con:
  - Lista de productos seleccionados con emoji, nombre, categoría y rareza
  - Controles de cantidad (+ / −) con validación de stock máximo
  - Precio parcial por ítem
  - Total general en Oro Cósmico
  - Botón "Vaciar carrito"
  - Botón "Proceder al teletransporte"
- Cierre con Escape, clic en overlay, o botón ✕

### Filtros y búsqueda
- Filtro por categoría en tiempo real
- Buscador por nombre y descripción
- Mensaje de "sin resultados" cuando no hay coincidencias

### Identidad visual
- Dos anillos de runas vikingas girando en el hero (animación CSS)
- Toast de confirmación en cada acción del carrito
- Diseño responsive: mobile, tablet y desktop
- Respeta `prefers-reduced-motion`
- Header sticky con blur glassmorphism

---

## Estructura del registro de productos

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | INTEGER (PK) | Identificador único autoincremental |
| nombre | VARCHAR(150) | Nombre del artefacto |
| cat | VARCHAR(60) | Categoría |
| rar | VARCHAR(20) | Rareza (Común / Raro / Épico / Legendario / Mítico) |
| e | VARCHAR(10) | Emoji representativo |
| desc | TEXT | Descripción del objeto |
| pr | DECIMAL(10,2) | Precio en Oro Cósmico |
| st | INTEGER | Unidades en stock |

---

## Cómo usar

### Abrir localmente
Doble clic en `index.html`. No requiere servidor ni dependencias.

### Publicar en GitHub Pages
1. Crear repositorio en GitHub
2. Subir `index.html` y `README.md`
3. Ir a **Settings → Pages → Source: main branch → / (root)**
4. URL: `https://tu-usuario.github.io/nombre-del-repo/`

---

## Tecnologías
- HTML5 semántico
- CSS3 (custom properties, grid, flexbox, backdrop-filter, animaciones)
- JavaScript vanilla (Canvas 2D API, sin dependencias)
- Google Fonts: Cinzel Decorative, Cinzel, Inter

---

*© 3847 Consorcio Arcano-Espacial*
