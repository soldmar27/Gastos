# App "Gastos" para iPhone

Web app sin conexión para apuntar gastos y generar el informe mensual que importa el Excel
`Documentos\Finanzas\Finanzas personales.xlsx`.

## Archivos
- `index.html`: la app completa.
- `manifest.webmanifest`, `icon-180.png`, `icon-512.png`: icono y nombre en la pantalla de inicio.
- `sw.js`: guarda la app en el iPhone para que funcione sin conexión.

## Publicarla (una sola vez, gratis, sin instalar nada)
1. Crea una cuenta en github.com si no tienes una.
2. Arriba a la derecha, pulsa **+** y después **New repository**. Ponle de nombre `gastos`, déjalo como **Public** y pulsa **Create repository**.
   (El repositorio público solo contiene el código. Tus gastos nunca salen del iPhone.)
3. En el repositorio, pulsa **uploading an existing file**, arrastra los 5 archivos de arriba (no hace falta este LEEME) y pulsa **Commit changes**.
4. Ve a **Settings**, luego **Pages**. En "Source" elige **Deploy from a branch**, en la rama elige **main** y la carpeta **/(root)**, y pulsa **Save**.
5. En 1 o 2 minutos la app estará en `https://TU-USUARIO.github.io/gastos/`.

## Instalarla en el iPhone
1. Abre esa dirección en **Safari**, con conexión a internet.
2. Pulsa el botón **Compartir** y después **Añadir a pantalla de inicio**.
3. A partir de ahí, ábrela **siempre desde el icono "Gastos"**, nunca desde una pestaña de Safari.
   En Ajustes, el apartado "Modo app" debe decir "sí ✓".
4. Para comprobar que funciona sin conexión: activa el modo avión y ábrela.

## Por qué no se pierden los datos
- La app abierta desde el icono guarda los datos aparte de Safari, así que limpiar el historial de Safari no debería afectarla.
- Como seguro adicional: **Ajustes → Exportar copia** guarda un archivo `.json` en la app Archivos.
  La app te avisa si llevas más de 7 días sin hacer copia. Para recuperar los datos: **Ajustes → Restaurar desde copia**.
- El CSV que generas al cerrar cada periodo también queda guardado en el Excel.

## Uso mensual
1. Día a día: abre la app desde el icono, escribe el importe, toca la categoría y pulsa Guardar.
2. Al cobrar la nómina: en **Ajustes → He cobrado la nómina** se crea el nuevo periodo y, si quieres, se apunta la nómina como ingreso.
3. En **Periodo**, elige el periodo que acabas de cerrar y pulsa **Generar informe (CSV)**. Guárdalo o envíatelo.
4. En Excel, adjunta o pega el informe en Claude y dile: "Importa este informe".

## Cambiar algo de la app
- Las categorías están al principio del script de `index.html` (`CATS`) y deben coincidir con la hoja Config del Excel.
- Después de cambiar cualquier archivo, sube el número de `CACHE` en `sw.js` (por ejemplo, `gastos-v2`) y vuelve a subir los archivos a GitHub.
  El iPhone descarga la nueva versión la siguiente vez que abras la app con conexión.
