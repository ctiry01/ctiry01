# AGENTS.md

## Descripción del proyecto

Este repositorio contiene la web personal estática de Cristian Tiry (`tiry-dev.com`). Está construida con Astro 4, TypeScript y Tailwind CSS y se publica en un bucket S3 compartido detrás de CloudFront.

La web principal ocupa la raíz del dominio, pero el prefijo `/apps/` del bucket contiene otros proyectos independientes que no forman parte de este repositorio. La preservación de esos proyectos durante el deploy es un requisito crítico.

## Stack y comandos

- Node.js 22 en CI.
- Astro 4 con salida estática.
- Tailwind CSS 3.
- npm y `package-lock.json`.
- `npm ci`: instala las dependencias exactas del lockfile.
- `npm run dev`: inicia el servidor local.
- `npm run build`: ejecuta `astro check` y genera la web en `dist/`.
- `npm run preview`: sirve el build estático localmente.

Antes de entregar cambios de código, ejecutar como mínimo:

```sh
npm run build
git diff --check
```

El layout utiliza `astro-font` para obtener Sora desde Google Fonts durante el build. En entornos con red restringida, el build puede fallar con `ENOTFOUND fonts.googleapis.com`; esto no implica necesariamente un error en las páginas y puede requerir acceso de red.

## Estructura relevante

- `src/pages/index.astro`: página personal principal (`/`).
- `src/pages/soporte/index.astro`: página de soporte remoto (`/soporte/`).
- `src/pages/apps/index.astro`: catálogo de juegos y proyectos (`/apps/`).
- `src/layouts/Layout.astro`: documento HTML y contenedor compartido. Acepta `lang`, `backgroundClass` y `containerClass` opcionales.
- `src/components/`: componentes de la página principal.
- `public/assets/`: imágenes, fondos e iconos estáticos.
- `.github/workflows/main.yml`: build, despliegue a S3 e invalidación de CloudFront.

Astro genera rutas con directorio e `index.html`, por ejemplo `src/pages/apps/index.astro` produce `dist/apps/index.html`.

## Rutas y contenido actual

### `/`

Perfil personal de Cristian con avatar, descripción profesional y enlaces sociales.

### `/soporte/`

Página sencilla para facilitar la descarga de TeamViewer QuickSupport a clientes, familiares y amigos. Contiene dos descargas oficiales directas:

- Windows 64 bits: `https://download.teamviewer.com/download/TeamViewerQS_x64.exe`
- macOS: `https://download.teamviewer.com/download/TeamViewerQS.dmg`

Debe seguir siendo clara para usuarios poco técnicos e incluir la advertencia de aceptar conexiones únicamente de personas reconocidas.

### `/apps/`

Landing de proyectos con la misma estética general que `/` y `/soporte/`: fondo horizon claro, bordes negros marcados, superficies blancas y acentos cyan. La identidad visual propia de cada proyecto debe limitarse a su tarjeta. Los proyectos se declaran en el array `projects` situado al principio de `src/pages/apps/index.astro`. Para añadir uno nuevo, añadir un objeto con `name`, `description`, `href`, `tags` y `status`; mantener la cuadrícula responsive y el acceso completo por teclado.

Proyectos publicados actualmente:

- Kitty Color Sort: `/apps/kitty-color-sort/`
- Es un juego casual de puzles para ordenar líquidos con gatos por colores.
- Su identidad usa fondo azul noche, acentos amarillos y violetas, tubos de colores y formas redondeadas.

- Home Garage: `/apps/home-garage/`
- App para llevar el mantenimiento de todos los vehículos de casa (historial, avisos por uso o fecha y ajustes). Estado: próximamente en iOS y Android.
- Su identidad es la de su landing: fondo crema `#FBF8F3`, tinta `#1D1B18`, acento amarillo `#FFC83D`, títulos en Fraunces y texto en Figtree (`@fontsource-variable/*`, importadas solo en `src/pages/apps/index.astro`), logo en `public/assets/svg/icons/home-garage.svg` y etiqueta de estado en tinta con punto amarillo. La vista previa (`public/assets/img/home-garage.jpg`) muestra las tarjetas de «Qué hace»: avisos, contador e historial.

Cada tarjeta toma sus colores de un objeto completo en `themes` (al principio de `src/pages/apps/index.astro`), con clases de Tailwind escritas enteras.

Kitty Color Sort y Home Garage son proyectos independientes. Sus archivos no están en este repositorio y no deben copiarse, borrarse ni reemplazarse desde aquí.

## Despliegue a S3: regla crítica

El bucket de `${{ secrets.AWS_S3_BUCKET_NAME }}` tiene esta estructura conceptual:

```text
/
├── index.html                 # Esta web
├── soporte/                   # Esta web
├── _astro/ y assets/          # Esta web
└── apps/
    ├── index.html             # Landing generada por este repositorio
    ├── kitty-color-sort/      # Proyecto independiente
    └── futuros-proyectos/     # Proyectos independientes
```

El sync principal debe conservar siempre esta protección:

```sh
aws s3 sync ./dist s3://BUCKET --delete --exclude "apps/*"
```

En AWS CLI, lo excluido también queda fuera del borrado causado por `--delete`. No quitar el `--exclude`, no ejecutar un sync destructivo específico contra `s3://BUCKET/apps/` y no sustituir el paso por otro que pueda eliminar proyectos independientes.

Como el `--exclude` también omite la landing del catálogo, el workflow publica después únicamente este archivo:

```sh
aws s3 cp ./dist/apps/index.html s3://BUCKET/apps/index.html --content-type "text/html"
```

Esta subida individual es intencionada. Si la landing de `/apps/` empieza a necesitar archivos propios adicionales dentro de ese prefijo, subirlos mediante operaciones `cp` explícitas y acotadas. Los recursos generados bajo `/_astro/` ya se publican con el sync principal.

Después del despliegue se invalida CloudFront. Las regiones configuradas actualmente para S3 y la acción de CloudFront son distintas; no cambiarlas sin confirmar la infraestructura real.

## Convenciones de implementación

- Mantener las páginas estáticas siempre que no exista una necesidad real de JavaScript en cliente.
- Reutilizar `Layout.astro` para metadatos, fuente y estructura común.
- Especificar `lang="es"` en las páginas en español.
- Usar rutas absolutas desde la raíz para contenido público y navegación interna.
- Priorizar HTML semántico, estados `focus-visible`, contraste y diseño responsive.
- Tailwind detecta clases de forma estática: no construir nombres de clase completos mediante interpolación dinámica. Usar alternativas completas en ternarios cuando sean necesarias.
- No editar manualmente `dist/`, `.astro/` ni `node_modules/`; son artefactos generados e ignorados por Git.
- No introducir secretos ni valores concretos de AWS. El workflow usa GitHub Secrets.
- Preservar cambios no relacionados que ya existan en el árbol de trabajo.

## Criterios para futuros proyectos

Al incorporar una nueva app al catálogo:

1. Confirmar su URL final bajo `/apps/nombre-proyecto/`.
2. Añadirla al array `projects` de la landing.
3. Adaptar o añadir una vista previa ligera sin importar el bundle del proyecto independiente.
4. Verificar que la tarjeta funciona en móvil, escritorio y navegación por teclado.
5. Ejecutar el build y comprobar que `dist/apps/index.html` contiene el enlace correcto.
6. No ampliar el alcance destructivo del deploy de S3.
