# Maria Market LF – Sitio básico para verificación de Meta/WhatsApp

Este sitio está listo para desplegar en **Vercel** y configurar un **subdominio** en Namecheap.

## Estructura
- `index.html` — Página principal con información de empresa y contacto.
- `privacy.html` — Política de Privacidad.
- `terms.html` — Términos y Condiciones.
- `styles.css` — Estilos.
- `vercel.json` — Configuración mínima para Vercel.

## Despliegue en Vercel (rápido)
1. Crea un repositorio o sube estos archivos a Vercel (botón **New Project** → **Import**).
2. Framework preset: **Other** (estático). Output: raíz del proyecto.
3. Una vez desplegado, Vercel te dará un dominio temporal (ej: `*.vercel.app`).

## Conectar subdominio en Namecheap
1. En Namecheap → **Domain List** → **Manage** → **Advanced DNS**.
2. En **Host Records** agrega:
   - **Type:** CNAME
   - **Host:** (tu subdominio, p. ej. `app` si quieres `app.midominio.com`)
   - **Value/Target:** `cname.vercel-dns.com.`
   - **TTL:** Automatic
3. En Vercel → tu proyecto → **Settings** → **Domains** → **Add** → ingresa `app.midominio.com`.
4. Espera a que Vercel valide el CNAME. (DNS puede tardar en propagarse.)

## Actualiza el dominio en los archivos
- Reemplaza `subdominio.tudominio.com` por tu subdominio real en `index.html` (meta OG URL).

## Siguiente paso en Meta
- En Business Manager, actualiza el campo “Sitio web” con tu dominio/subdominio activo.
- (Opcional) Verifica el dominio: **Brand Safety → Domains** y sigue el método recomendado por Meta.
- Usa la política de privacidad publicada en `/privacy.html` como referencia al apelar.

## Contacto
- Email: mariamarket2025@ecoservicios.net
