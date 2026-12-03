# Plan de acción CACECA — EIN Anáhuac Cancún (sitio público)

Sitio estático de una sola página con el plan de acción y los tutoriales por licenciatura. Se publica gratis en **GitHub Pages**. No lleva base de datos ni claves: es la cara pública del proyecto. La **captura de evidencias** se hace en la app de seguimiento, a la que enlaza el botón del sitio.

## Archivos
- `index.html` — el sitio completo (un solo archivo, autónomo).
- `README.md` — esto.

## Pasos

1. **Crea el repositorio.** github.com → botón **New** → *Repository name*: `seguimiento-caceca` → **Public** → **Create repository**. No marques "Add a README".
2. **Sube el sitio.** En el repo → **Add file → Upload files** → arrastra `index.html` (y `README.md` si quieres) → **Commit changes**.
3. **Activa GitHub Pages.** **Settings → Pages** → en *Source* elige **Deploy from a branch** → *Branch*: `main`, carpeta `/ (root)` → **Save**.
4. **Pruébalo.** En 1–2 minutos queda en `https://taniariveraanahuac-creator.github.io/seguimiento-caceca/`. Esta dirección es gratis y ya es pública.

## Si quieres un dominio propio (opcional)

GitHub Pages **no vende dominios**: el `.github.io` es gratis, pero un dominio propio (p. ej. `seguimiento-caceca.mx`) se compra aparte en un registrador (GoDaddy, Namecheap, Cloudflare…). Cuando ya lo tengas:

5. **Avisa a GitHub.** En el repo → **Add file → Create new file** → nombre exacto `CNAME` (sin extensión) → escribe dentro solo tu dominio, p. ej. `seguimiento.midominio.mx` → **Commit**.
6. **Apunta el DNS.** Con tu registrador: para un subdominio crea un registro **CNAME** de `seguimiento` → `taniariveraanahuac-creator.github.io`. Para el dominio raíz, crea 4 registros **A** a: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
7. **HTTPS.** En **Settings → Pages**, cuando aparezca tu dominio verificado, marca **Enforce HTTPS**.

> No subas el archivo `CNAME` antes de tener el dominio: GitHub intentaría servir ese dominio y la dirección `.github.io` dejaría de funcionar.

## Dónde guardar las evidencias
GitHub **no** es el lugar para los archivos de evidencia: un repositorio público las dejaría a la vista, hay límite de 100 MB por archivo y no es un gestor documental. Guarda las evidencias en el **SharePoint / OneDrive / Google Drive institucional** y comparte el **enlace** desde la app (en «Mis evidencias» y en el «Buzón»). Así quedan protegidas por los permisos de la Anáhuac y la app solo guarda el vínculo.
