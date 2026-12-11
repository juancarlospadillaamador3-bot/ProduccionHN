# Proyecto 2: Sass, NPM y salida a producción

## Estructura
- `scss/styles.scss`: variables amarillo, rojo y verde, además del mixin con márgenes, padding y colores.
- `css/styles.css`: CSS compilado y listo para el navegador.
- `package.json`: contiene los scripts `scss` y `build`.
- `distri/`: carpeta de salida a producción generada por el script `build`.

## Comandos
Abre una terminal dentro de esta carpeta y ejecuta:

```bash
npm install
npm run scss
npm run build
```

El comando `npm run scss` revisa/compila los archivos de `scss/` y genera su CSS en `css/`.
El comando `npm run build` compila Sass y prepara la versión de producción dentro de `distri/`.

Para probar el sitio, abre `index.html` en el navegador. Para publicar, puedes subir el contenido de `distri/` a tu servidor o configurar el despliegue desde esa carpeta.
