# Code_Consult

Página web de un consultor de software, hecha solo con **HTML y CSS** (sin JavaScript). Tiene un diseño oscuro, un menú que lleva a cada sección y cinco enlaces de empresas que abren su propia página con una foto y una descripción corta.

## Qué incluye

- **Menú fijo arriba** con enlaces a las secciones de la misma página (Inicio, Servicios, Proceso, Empresas y Contacto). Usa anclas (`#servicios`, `#proceso`, etc.) y scroll suave desde el CSS.
- **Portada** con título, botones y foto de perfil.
- **Cinco empresas** (NubiaSoft, AndesTech, PaisaCode, CafetalDev y MetroApps). Cada una es un enlace a una página dentro de `paginas/`.
- **Servicios** en tarjetas que cambian de color al pasar el mouse.
- **Proceso** de 4 pasos.
- **Contacto** y pie de página.
- **Diseño adaptable** a celular con `@media (max-width: 800px)`.

## Estructura de carpetas

```
code-consult/
├── index.html
├── css/
│   └── estilos.css
├── img/
│   ├── perfil.jpg
│   ├── empresa1.jpg
│   ├── empresa2.jpg
│   ├── empresa3.jpg
│   ├── empresa4.jpg
│   └── empresa5.jpg
├── paginas/
│   ├── empresa1.html
│   ├── empresa2.html
│   ├── empresa3.html
│   ├── empresa4.html
│   └── empresa5.html
├── bitacora.md
└── README.md
```

## Imágenes

Las fotos no vienen incluidas. Pon tus propias imágenes en la carpeta `img/` con **estos nombres exactos** (las mayúsculas cuentan):

| Archivo | Se usa en |
|---|---|
| `perfil.jpg` | Portada del `index.html` |
| `empresa1.jpg` a `empresa5.jpg` | Cada página de `paginas/` |

Puedes conseguir fotos libres en [Unsplash](https://unsplash.com) o [Pexels](https://www.pexels.com).

## Cómo verla

**Opción 1: directo en el navegador.** Haz doble clic en `index.html`.

**Opción 2: con Live Server (recomendada).**

1. Instala la extensión **Live Server** en VS Code.
2. Abre la carpeta `code-consult` completa con *Archivo → Abrir carpeta*.
3. Clic derecho sobre `index.html` y elige **Open with Live Server**.
4. Cada vez que guardes, la página se recarga sola.

**Opción 3: publicarla con GitHub Pages.**

1. Sube la carpeta a un repositorio de GitHub.
2. Ve a *Settings → Pages*.
3. En *Source* elige la rama `main` y la carpeta `/ (root)`.
4. Espera uno o dos minutos y GitHub te da el enlace.

## Cómo personalizarla

- **Colores:** están en las variables de `:root`, al inicio de `css/estilos.css` (`--fondo`, `--tarjeta`, `--azul`, `--texto`).
- **Textos:** se cambian directo en `index.html`.
- **Una empresa nueva:** copia una página de `paginas/`, cambia el título, la imagen y la descripción, y enlázala desde la sección de empresas del `index.html`.

## Problemas comunes

- **Se ve todo blanco y sin estilos:** revisa que la carpeta se llame `css` y el archivo `estilos.css`. En las páginas de `paginas/` la ruta debe ser `../css/estilos.css`.
- **Imágenes rotas:** revisa que los nombres de los archivos en `img/` coincidan con los del código.
- **Los cambios no aparecen:** presiona `Ctrl + F5` para forzar la recarga.

## Tecnologías

- HTML5
- CSS3 (variables, flexbox, grid, `:hover`, `@media`)

## Autor

Felipe Sarmiento · Medellín, Colombia
Contacto: felipe-370@hotmail.com