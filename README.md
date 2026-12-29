# CAPBROS Links

Página de enlaces oficiales de CAPBROS PR.

## Deployment

- Worker: `links`
- Production branch: `main`
- Custom domain: `links.capbrospr.com`
- Static assets: `public/`
- Build command: none
- Deploy command: `npx wrangler deploy`
- Root directory: `/`

La página no requiere base de datos, dependencias de frontend ni variables privadas. Editar `public/index.html` para actualizar enlaces y contenido. El archivo `wrangler.jsonc` configura el Worker existente.

Después de autorizar el repositorio en Cloudflare, un commit en `main` activa el despliegue de producción.
