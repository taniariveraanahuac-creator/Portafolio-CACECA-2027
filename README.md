# Plan de acción CACECA — EIN Anáhuac Cancún (sitio público)

Sitio estático con el plan de acción y los tutoriales por licenciatura. Se publica en **GitHub Pages** con tu propio dominio. No lleva base de datos ni claves: es la cara pública del proyecto. La **captura de evidencias** se hace en la app de seguimiento (el artefacto de Claude), cuyo enlace va en el botón del sitio.

## Qué hay aquí
- `index.html` — el sitio (un solo archivo, autónomo).
- `CNAME` — tu dominio propio (edítalo).
- `.nojekyll` — evita que GitHub procese el sitio.

## Pasos para publicarlo con tu dominio

1. **Crea el repositorio.** En github.com → *New repository* → nombre p. ej. `seguimiento-caceca` → *Public* → *Create*.
2. **Sube los archivos.** En el repo → *Add file → Upload files* → arrastra `index.html`, `CNAME` y `.nojekyll` → *Commit changes*.
3. **Activa GitHub Pages.** Repo → *Settings → Pages* → en *Branch* elige `main` y carpeta `/ (root)` → *Save*. En 1–2 min queda en `https://TU-USUARIO.github.io/seguimiento-caceca/`.
4. **Conecta tu dominio.** Primero edita `CNAME` y pon tu dominio (ej. `seguimiento.anahuac-cancun.mx`). Luego, con tu proveedor de dominio (GoDaddy, Namecheap, etc.) crea un registro **CNAME** que apunte `seguimiento` → `TU-USUARIO.github.io`. (Para un dominio raíz sin subdominio, usa registros **A** a las IP de GitHub: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153.)
5. **Verifica HTTPS.** En *Settings → Pages*, cuando aparezca tu dominio, marca *Enforce HTTPS*. GitHub emite el certificado solo (puede tardar unos minutos).
6. **Pega el enlace de la app.** Abre `index.html` y reemplaza `REEMPLAZA-CON-TU-ENLACE` por el enlace de tu app de seguimiento (el artefacto). Vuelve a subir el archivo.

## Dónde guardar las evidencias
GitHub **no** es el lugar para los archivos de evidencia: un repositorio público las dejaría a la vista, tiene límite de 100 MB por archivo y no es un gestor documental. Guarda las evidencias en el **SharePoint / OneDrive / Google Drive institucional** y comparte el **enlace** desde la app (en «Mis evidencias» y en el «Buzón»). Así quedan protegidas por los permisos de la Anáhuac y la app solo guarda el vínculo.

Si en algún momento quieres la app completa (con claves y datos compartidos) alojada en tu propio dominio, eso necesita un backend (p. ej. Firebase o Supabase). Pídemelo y lo preparo.
