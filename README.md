# PopDeco - Página en Construcción

Sitio temporal para PopDeco mientras se construye el sitio completo.

## Instalación

```bash
npm install
```

## Desarrollo

```bash
npm run dev
```

## Build para producción

```bash
npm run build
```

## Despliegue en Cloudflare Pages

1. Conecta tu repositorio a Cloudflare Pages
2. Configuración del build:
   - Build command: `npm run build`
   - Build output directory: `dist`
   - Framework preset: Astro

## Estructura

```
/
├── public/
│   └── frames-background.png  # Imagen de fondo
├── src/
│   └── pages/
│       └── index.astro        # Página principal
├── astro.config.mjs
└── package.json
```
