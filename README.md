# Formulario de datos del conductor (BigMat)

Página estática para rellenar y firmar el documento "Datos del conductor" y descargar el PDF rellenado. No necesita servidor ni base de datos: todo se ejecuta en el navegador de quien la abre.

## Archivos

- `index.html`: el formulario, la firma y la lógica para generar el PDF.
- `DATOS_CONDUCTOR.pdf`: el PDF original, sin modificar. La página lo lee desde esta misma carpeta, así que los dos archivos tienen que ir juntos.
- `README.md`: estas instrucciones (opcional subirlo).

## Subir a GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `datos-conductor`). Puede ser público o privado; ver la nota de privacidad más abajo.
2. Sube los archivos `index.html` y `DATOS_CONDUCTOR.pdf` a la raíz del repositorio. Desde la web: **Add file → Upload files**, arrástralos y confirma con **Commit changes**.
3. Ve a **Settings → Pages**. En **Build and deployment**, elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guarda.
4. Espera uno o dos minutos. La URL será `https://TU-USUARIO.github.io/datos-conductor/`.

Si el repositorio es privado, GitHub Pages solo está disponible con plan de pago; en cuenta gratuita, usa un repositorio público.

## Actualizar

Si cambias el PDF original, sustituye `DATOS_CONDUCTOR.pdf` por el nuevo. Si cambian las posiciones de los campos XXX, hay que ajustar las coordenadas en la función `rellenarPdf` de `index.html`.

## Notas

- **Privacidad:** la página no guarda ni envía datos. Pero si el repositorio es público, cualquiera con la URL puede abrir el formulario (no ve los datos de otros). Si el documento es interno, usa un repositorio privado con Pages o un hosting interno.
- **Descarga:** funciona en navegadores de escritorio y móvil modernos. Si el navegador bloquea las descargas automáticas, hay que permitirlas para esa URL.
- **Fuente:** los datos se escriben en Helvetica; el original usa otra tipografía en los campos XXX, así que pueden verse ligeramente distintos aunque queden en la misma posición.
- **Sin probar:** no he podido renderizar el PDF generado en esta sesión. Antes de usarlo, haz una prueba con datos ficticios y revisa que cada texto cae dentro de su hueco.
