# Cómo publicar el sitio de 6 LEGAL en GitHub Pages (gratis)

No necesita saber programar ni instalar nada: todo se hace desde el navegador.

## Antes de empezar: complete los datos de la política

1. Abra `politica-datos.html` con el Bloc de notas o VS Code.
2. Al inicio hay un bloque `const FIRMA={ ... }`. Llene razón social, NIT, domicilio, responsable de datos, fecha de entrada en vigor y, si quiere, teléfono.
3. Revise los plazos de conservación (`1 año` y `10 años`): son una propuesta, decídanlos ustedes.
4. Guarde y abra la página en el navegador. Lo que falte aparece resaltado en amarillo, con un aviso arriba. Cuando no quede nada pendiente, el aviso desaparece.
5. En `index.html` busque los comentarios `EDITAR` y complete redes sociales, WhatsApp y enlace de pagos (`SU_USUARIO`, `SU_PAGINA`, `ENLACE_DE_PAGO_O_BANCO`). Confirme también las seis áreas de práctica.

## Paso 1. Cree la cuenta
1. Entre a https://github.com y pulse **Sign up**.
2. Use el correo de la firma (juridicoseislegal@gmail.com), cree un usuario (por ejemplo `6legal` o `seislegal`) y verifique el correo.
3. Active la verificación en dos pasos: **Settings → Password and authentication**.

## Paso 2. Cree el repositorio
1. Arriba a la derecha pulse **+ → New repository**.
2. **Repository name:** `6legal` (o el nombre que prefiera).
3. Marque **Public**. La versión gratuita de GitHub Pages exige repositorio público, así que cualquiera podrá ver el código del sitio. **Nunca suba documentos de clientes.**
4. Marque **Add a README file** y pulse **Create repository**.

## Paso 3. Suba los archivos
1. **Descomprima** el ZIP en su computador. GitHub no descomprime archivos.
2. En el repositorio pulse **Add file → Upload files**.
3. Arrastre **el contenido** de la carpeta `6legal` (no la carpeta misma): `index.html`, `politica-datos.html`, `.nojekyll`, `README.md`, `TUTORIAL-GITHUB-PAGES.md` y la carpeta `assets`. Si `.nojekyll` no aparece por ser archivo oculto, no pasa nada: el sitio funciona igual.
4. Compruebe que `index.html` quede en la raíz del repositorio, no dentro de otra carpeta.
5. Abajo pulse **Commit changes**.

## Paso 4. Active GitHub Pages
1. Vaya a **Settings → Pages** (menú izquierdo).
2. En **Build and deployment → Source** elija **Deploy from a branch**.
3. En **Branch** elija `main` y la carpeta `/ (root)`. Pulse **Save**.
4. Espere de 1 a 3 minutos y recargue la página de Settings → Pages. Aparecerá el enlace:
   `https://SU_USUARIO.github.io/6legal/`
5. Abra el enlace y pruebe las secciones, el enlace a la política y el formulario.

## Paso 5. Active el formulario
1. Con el sitio ya publicado, envíe una consulta de prueba.
2. FormSubmit enviará un correo de **activación** a juridicoseislegal@gmail.com (revise también spam). Pulse el botón de confirmación.
3. Envíe otra consulta de prueba: ya debe llegar al correo. El formulario no funciona abriendo el archivo desde el computador, solo con el sitio publicado.

## Cómo hacer cambios después
- **Un cambio pequeño:** abra el archivo en GitHub, pulse el lápiz (**Edit**), modifique y pulse **Commit changes**. El sitio se actualiza en 1 o 2 minutos.
- **Reemplazar archivos:** **Add file → Upload files** y suba el archivo con el mismo nombre.

## Dominio propio (opcional, por ejemplo 6legal.com.co)
1. Compre el dominio en un registrador (GoDaddy, Namecheap, etc.).
2. En **Settings → Pages → Custom domain** escriba el dominio y pulse **Save**.
3. En el panel DNS del registrador cree estos registros:
   - 4 registros **A** con nombre `@` apuntando a: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - 1 registro **CNAME** con nombre `www` apuntando a `SU_USUARIO.github.io`
4. Espere la propagación (puede tardar horas) y marque **Enforce HTTPS** en Settings → Pages.
5. Cuando tenga dominio, el dato «Sitio web» de la política se completa solo.

## Lista de revisión antes de dar el enlace a clientes
- [ ] Datos de la firma completos en la política (sin amarillo).
- [ ] Redes sociales, WhatsApp y pagos con enlaces reales.
- [ ] Las seis áreas confirmadas por todos los socios.
- [ ] Formulario activado y prueba recibida en el correo.
- [ ] Revisión final de la política por los socios.
- [ ] Si agregan analítica, cookies o nuevos proveedores, actualizar el numeral 18 y el 17 de la política.

## Problemas frecuentes
- **Error 404:** `index.html` no está en la raíz o el nombre tiene mayúsculas. Debe llamarse exactamente `index.html`.
- **El logo no aparece:** la carpeta `assets` no se subió completa.
- **No llegan consultas:** falta confirmar el correo de activación de FormSubmit.
- **Cambios que no se ven:** espere 2 minutos y recargue con Ctrl + F5.
