# Portafolios Web

Mi Portafolios personal. Una página de una sola vista donde presento quién soy, mi formación, las tecnologías que manejo y una selección de mis proyectos.

🔗 **Demo en vivo:** https://portafolio-fawn-xi-59.vercel.app/

## Características

- **Diseño responsive**, con ajustes específicos para móvil (breakpoint a 760 px).
- **Modo claro y oscuro** automático según la preferencia del sistema (`prefers-color-scheme`).
- **Carrusel infinito de tecnologías** (HTML5, CSS, JavaScript, Java, PHP, Python, Git y GitHub) con animación CSS.
- **Scroll suave** entre secciones desde el menú de navegación.
- **Respeta `prefers-reduced-motion`**: las animaciones se desactivan si el usuario lo prefiere.
- Compatible con pantallas con notch (`safe-area-inset`).

## Secciones

| Sección         | Contenido                                                       |
| --------------- | --------------------------------------------------------------- |
| **Inicio**      | Foto, título y carrusel de tecnologías                          |
| **Sobre mí**    | Presentación personal y estadísticas                            |
| **Proyectos**   | Tarjetas con enlace al repositorio de cada proyecto             |
| **Experiencia** | Formación académica                                             |
| **Contacto**    | Enlace directo por correo electrónico                           |

## Proyectos destacados

- [**Parque temático Fantasía al anochecer**](https://github.com/joelmartiin/Parque-tematico-Fantasia-al-Anochecer): web de venta de tickets para un parque temático.
- [**Juego Memory Pokémon**](https://github.com/joelmartiin/PracticaJS-joelmartiin): juego de memoria con cartas de Pokémon.

## Tecnologías

- HTML5
- CSS3 (variables CSS, grid, flexbox, media queries)
- JavaScript
- [Vite](https://vitejs.dev/) como herramienta de desarrollo y build
- [Vercel](https://vercel.com/) para el despliegue
- Tipografía [Inter Tight](https://fonts.google.com/specimen/Inter+Tight) (Google Fonts)

## Requisitos

- [Node.js](https://nodejs.org/) 20 o superior
- [pnpm](https://pnpm.io/installation) (`npm install -g pnpm`)

## Instalación y uso

```bash
# 1. Clonar el repositorio
git clone https://github.com/joelmartiin/Portafolios-web.git
cd Portafolios-web

# 2. Instalar dependencias
pnpm install

# 3. Arrancar el servidor de desarrollo
pnpm dev
```

La web estará disponible en `http://localhost:5173`.

### Scripts disponibles

| Comando        | Descripción                                    |
| -------------- | ---------------------------------------------- |
| `pnpm dev`     | Servidor de desarrollo con recarga en caliente |
| `pnpm build`   | Genera la versión de producción en `dist/`     |
| `pnpm preview` | Previsualiza la build de producción en local   |

## Estructura del proyecto

```
Portafolios-web/
├── public/              # Archivos estáticos: favicon, logos e iconos de tecnologías (SVG)
├── src/
│   ├── assets/          # Imágenes del portafolio (foto de perfil, capturas de proyectos)
│   ├── reset.css        # Reset de estilos
│   ├── style.css        # Estilos principales (temas claro/oscuro, layout, responsive)
│   └── main.js          # Entrada de JavaScript
├── index.html           # Página principal
├── package.json         # Dependencias y scripts
└── pnpm-lock.yaml       # Versiones exactas de las dependencias
```

## Personalización

- **Colores y tema:** se controlan con las variables CSS de `:root` en `src/style.css` (`--bg`, `--ink`, `--mut`, `--pill`, `--line`, `--page`). Los valores del modo oscuro están en el bloque `@media (prefers-color-scheme: dark)`.
- **Proyectos:** añade o edita las tarjetas `<a class="card">` dentro de `<section id="proyectos">` en `index.html`, y guarda la imagen en `src/assets/`.
- **Tecnologías del carrusel:** añade el icono SVG en `public/` y un nuevo `<span class="pill">` dentro de `.group` en `index.html`. El script del final del HTML duplica el grupo automáticamente para crear el bucle infinito.

## Despliegue

El proyecto está desplegado en Vercel. Para desplegarlo tú mismo:

1. Importa el repositorio en [Vercel](https://vercel.com/new).
2. Framework preset: **Vite**.
3. Build command: `pnpm build`. Output directory: `dist`.

## Contacto

**Joel Martín Otero**

- 📧 [joelmartinotero@gmail.com](mailto:joelmartinotero@gmail.com)
- 💻 [GitHub: @joelmartiin](https://github.com/joelmartiin)
