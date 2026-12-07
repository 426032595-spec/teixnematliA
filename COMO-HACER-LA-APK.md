# Teixnematli para Android

Esta carpeta es un proyecto listo para convertir Teixnematli en una app de Android (APK).
La app completa está en `www/index.html`. Todo lo demás es lo que Android necesita para empaquetarla.

## Opción A: que GitHub haga la APK por ti (no instalas nada)

1. Crea una cuenta gratis en github.com (si no tienes).
2. Pulsa **New repository**, ponle de nombre `teixnematli` y créalo (puede ser privado).
3. En el repositorio nuevo pulsa **uploading an existing file** y arrastra **todo el contenido de esta carpeta**,
   incluida la carpeta oculta `.github` (en Windows, activa "Ver elementos ocultos"; en Mac, pulsa Cmd+Mayús+punto).
   Pulsa **Commit changes**.
4. Ve a la pestaña **Actions**. Verás "Compilar APK" trabajando (tarda unos 5 minutos).
   Si te pide permiso para activar Actions, acéptalo y pulsa **Run workflow**.
5. Cuando tenga la palomita verde, entra en esa ejecución y, abajo en **Artifacts**, descarga **Teixnematli-APK**.
   Es un .zip: dentro está `app-debug.apk`.
6. Pasa el `.apk` a tu celular (por Drive, WhatsApp o cable) y ábrelo.
   Android te pedirá permitir "Instalar apps desconocidas" para esa app: acéptalo y pulsa Instalar.

## Opción B: con Android Studio en tu computadora

1. Instala Node.js 24 o más reciente y Android Studio.
2. En una terminal, dentro de esta carpeta: `npm install` y luego `npx cap sync android`.
3. `npx cap open android` abre el proyecto en Android Studio.
4. Menú **Build > Build App Bundle(s) / APK(s) > Build APK(s)**. El APK queda en
   `android/app/build/outputs/apk/debug/app-debug.apk`.
   También puedes conectar tu celular por USB y pulsar Run para instalarla directo.

## Actualizar la app más adelante

Reemplaza `www/index.html` por la versión nueva de la app (renombrada a `index.html`)
y vuelve a subirlo a GitHub (o repite `npx cap sync android` y compila).
Si instalas la nueva APK encima de la anterior, tus notas se conservan.

## Cosas importantes

- Tus notas viven dentro de la app en el celular. Haz respaldos desde el menú ⋯ > Respaldo y exportar:
  en Android se abre el menú de compartir para guardarlos en Drive, mandarlos por WhatsApp, etc.
- Para pasar tus notas de la computadora al celular: exporta la materia (te da un .zip) y en el celular usa
  «Importar copia…» con ese .zip, sin descomprimirlo.
- Esta APK es de prueba ("debug"): sirve para instalarla tú. Para publicarla en Google Play hace falta
  firmarla con una llave propia y una cuenta de desarrollador.
- Datos técnicos: identificador `com.teixnematli.app`, Capacitor 9, Android 8.0 o más reciente.
