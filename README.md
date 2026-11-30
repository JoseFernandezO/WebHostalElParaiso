# Hostal El Paraíso

Landing informativa en Astro. Firebase se usa únicamente para Hosting; no hay base de datos ni sistema de reservas.

## Desarrollo

```bash
npm install
npm run dev
```

## Publicación

El proyecto Firebase ya está configurado como `hostalelparaiso-alfa` en `.firebaserc`.

1. Ejecuta `npm run build`.
2. Ejecuta `npx firebase-tools deploy --only hosting` con sesión iniciada en Firebase CLI.

Sitio publicado: https://hostalelparaiso-alfa.web.app

El número de WhatsApp y los datos principales están al inicio de `src/pages/index.astro`. Confirma que el teléfono publicado en Facebook (+591 63796633) recibe WhatsApp antes de publicar. Las fotos de Facebook están en `public/images`; las imágenes de habitaciones son referenciales y se pueden sustituir por originales.
