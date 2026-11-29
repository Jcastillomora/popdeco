# PopDeco - Proyecto en Construcción

## Descripción del Proyecto

Página temporal "en construcción" para **PopDeco**, una pequeña empresa de arte. Este sitio estático se despliega en Cloudflare Pages mientras se desarrolla el sitio web completo.

## Tecnologías

- **Framework**: Astro 4.16.0
- **Deployment**: Cloudflare Pages
- **Tipografías**: Google Fonts
  - Playfair Display (títulos)
  - Montserrat (texto)
- **Tipo**: Sitio estático (SSG)

## Estructura del Proyecto

```
Popdeco/
├── public/
│   └── Gemini_Generated_Image_2tttkp2tttkp2ttt.jpg  # Imagen de fondo con marcos decorativos
├── src/
│   └── pages/
│       └── index.astro                              # Página principal "en construcción"
├── astro.config.mjs                                  # Configuración de Astro
├── package.json                                      # Dependencias y scripts
├── tsconfig.json                                     # Configuración TypeScript
└── README.md                                         # Documentación del proyecto
```

## Comandos Disponibles

```bash
# Instalar dependencias
npm install

# Desarrollo local (http://localhost:4321)
npm run dev

# Build para producción
npm run build

# Preview del build
npm run preview
```

## Diseño y Estilo

### Paleta de Colores
- Texto principal: `#2c2c2c`
- Texto secundario: `#555`
- Fondo del contenedor: `rgba(255, 255, 255, 0.9)`

### Tipografías
- **Título "PopDeco"**: `Playfair Display` (serif elegante)
- **Subtítulo**: `Montserrat` (sans-serif moderna)

### Layout
- Contenido centrado vertical y horizontalmente
- Imagen de marcos decorativos como fondo completo
- Contenedor con transparencia y sombra
- Diseño responsive

## Despliegue en Cloudflare Pages

### Configuración del Build
- **Framework preset**: Astro
- **Build command**: `npm run build`
- **Build output directory**: `dist`
- **Root directory**: `/`

### Proceso de Despliegue
1. Push a GitHub: https://github.com/Jcastillomora/popdeco.git
2. Cloudflare Pages detecta cambios automáticamente
3. Ejecuta build y despliega

### IMPORTANTE
- Este es un sitio **estático** (no SSR)
- NO usar `@astrojs/cloudflare` adapter (ya removido)
- Cloudflare Pages puede desplegar sitios estáticos de Astro sin adaptador

## Convenciones del Proyecto

### Archivos y Directorios
- Componentes Astro en `src/pages/`
- Assets estáticos en `public/`
- Imágenes accesibles como `/nombre-archivo.ext`

### Git
- **Commits en español** con estilo resumido
- Mensajes concisos y directos (ej: "Agrega CLAUDE.md con documentación")
- NO usar mensajes largos ni múltiples líneas
- NO incluir firmas de "Generated with Claude Code"
- Push directo a `master` branch

**Ejemplo de commit correcto:**
```bash
git commit -m "Agrega página de construcción con Astro"
```

**Ejemplo de commit incorrecto (muy largo):**
```bash
git commit -m "Initial commit: PopDeco construcción page

- Astro setup with Cloudflare Pages adapter
- Under construction page...
(demasiado texto)
"
```

### Código
- Usar español en textos visibles al usuario
- Comentarios en español
- Variables y funciones en camelCase
- Usar comillas simples en HTML/CSS donde sea posible

## Notas de Desarrollo

### Google Fonts
Las fuentes están precargadas con `preconnect` para mejor performance:
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
```

### Responsive Design
- Breakpoint móvil: `768px`
- Tamaños de fuente ajustados automáticamente
- Padding adaptativo

### Background Image
- Archivo actual: `Gemini_Generated_Image_2tttkp2tttkp2ttt.jpg`
- Configuración: `cover`, `center`, `fixed`
- Si se cambia la imagen, actualizar la ruta en `src/pages/index.astro:26`

## Próximos Pasos (Para Sitio Completo)

Cuando se desarrolle el sitio completo de PopDeco, considerar:
- Sistema de gestión de contenido para productos/portfolio
- Galería de imágenes optimizada
- Información de contacto y formularios
- Integración con redes sociales
- SEO optimizado para búsquedas locales
- Catálogo de productos/servicios de arte

## Contacto y Repositorio

- **GitHub**: https://github.com/Jcastillomora/popdeco.git
- **Empresa**: PopDeco (empresa de arte)

## Troubleshooting

### Error: `@astrojs/cloudflare adapter required`
✅ Ya resuelto. No usar adaptador para sitios estáticos.

### Cambiar imagen de fondo
1. Colocar nueva imagen en `public/`
2. Actualizar URL en `src/pages/index.astro:26`
3. Commit y push

### Cambiar tipografías
1. Actualizar link de Google Fonts en `<head>`
2. Modificar `font-family` en estilos CSS
3. Verificar que las fuentes carguen correctamente
