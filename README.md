# ☕ Ratio

Calculadora de café, recetas, bitácora diaria y resumen mensual. Es una app web sencilla que funciona sin internet y se puede instalar en el celular.

**Página de descarga:** https://cbastianlo.github.io/Coffee-App/descargar/ (resumen de la app, APK para Android e instrucciones para iPhone/iPad).

## Qué incluye

- **Calculadora**: elige el método, los gramos de café y el ratio, y te da el agua (o al revés: cuánta agua/bebida quieres → cuánto café usar).
  - **Filtrado**: V60, Chemex, Kalita Wave, Origami, Melitta, Kono, fondo plano (April/Orea/Stagg), chorreador de tela, cafetera de goteo, percoladora.
  - **Inmersión**: prensa francesa, AeroPress, Clever, Hario Switch, sifón, café de olla.
  - **Espresso (máquina)**: ristretto, espresso, lungo, turbo shot, americano/long black, cortado, flat white, cappuccino, latte.
  - **Frío**: cold brew concentrado (con dilución), cold brew listo para tomar, cold drip/Kyoto, japonés con hielo.
  - **Otros**: moka, turco/cezve, phin vietnamita.
  - Muestra la bebida aproximada, el bloom, el hielo, la leche, la molienda, la temperatura y el tiempo, más un **paso a paso con temporizador**.
- **Recetas**: 20 recetas incluidas, más las tuyas (botón *Guardar receta* en la calculadora).
- **Bitácora**: registra cada preparación (café, gramos, agua, molienda, temperatura, tiempo, calificación, sabores y notas).
- **Resumen mensual**: total de preparaciones, días con café, gramos usados, calificación promedio, método favorito, calendario del mes, gráfica de los últimos 12 meses, cafés del mes y mejores preparaciones.

## Cómo abrirla

**Opción fácil (GitHub Pages)**: en GitHub ve a *Settings → Pages*, elige la rama y la carpeta `/ (root)` y guarda. En un par de minutos tendrás tu enlace: **https://cbastianlo.github.io/Coffee-App/**.

**Para instalarla en el celular**: abre ese enlace y elige *Agregar a pantalla de inicio* (en iPhone, desde el botón Compartir de Safari; en Android, desde el menú de Chrome).

También puedes descargar `index.html` y abrirlo directo en el navegador.

## iPhone y iPad

En iPhone/iPad, Ratio se instala desde Safari como app de pantalla de inicio (sin App Store, gratis y sin vencimiento):

1. Abre el enlace de la app en **Safari** (por ejemplo `https://cbastianlo.github.io/Coffee-App/`).
2. Toca **Compartir** (el cuadro con la flecha hacia arriba) → **Agregar a pantalla de inicio** → **Agregar**.
3. Ábrela desde el ícono **Ratio**: se ve a pantalla completa y funciona sin internet.

Detalles:
- *Exportar copia* abre la hoja de **Compartir** para guardarla en **Archivos**, iCloud Drive, AirDrop o WhatsApp. *Importar copia* la toma desde Archivos.
- Mientras corre el temporizador, la pantalla no se apaga (iOS 16.4 o más reciente).
- La app del ícono guarda sus datos aparte de Safari: si ya usabas la versión de Safari, exporta allí e importa en la app.

## App para Android (APK)

El archivo **`apk/Ratio.apk`** es la app instalable para Android.

1. En el celular, descarga `Ratio.apk` (desde GitHub, o si tienes Pages activo: `https://cbastianlo.github.io/Coffee-App/apk/Ratio.apk`).
2. Ábrelo. Android pedirá permiso para **instalar apps de origen desconocido** desde el navegador o el administrador de archivos: acéptalo.
3. Si aparece un aviso de *Play Protect*, toca **Instalar de todas formas** (pasa con cualquier app que no venga de Play Store).

La app funciona sin internet. **Ojo:** sus datos son independientes de los del navegador. Para pasar tu bitácora: en el navegador usa *Exportar copia* y en la app *Importar copia*.

### Para desarrolladores: compilar el APK

El proyecto está en `android/` (WebView que carga la app web, copiada de la raíz en cada compilación). Requiere JDK 17+ y el Android SDK (plataforma 35).

```bash
cd android
echo "sdk.dir=/ruta/al/android-sdk" > local.properties
export MICAFE_KEYSTORE=/ruta/micafe-firma.jks MICAFE_KEYSTORE_PASSWORD=... MICAFE_KEY_ALIAS=micafe MICAFE_KEY_PASSWORD=...
./gradlew assembleRelease   # → app/build/outputs/apk/release/app-release.apk
```

Las actualizaciones deben firmarse **con el mismo keystore** (no está en el repositorio); si no, Android obliga a desinstalar y se pierden los datos.

## Tus datos

Todo se guarda **en el navegador del dispositivo** donde usas la app. Para no perder nada:

- En **Bitácora → Copia de seguridad** usa *Exportar copia (.json)* de vez en cuando.
- Para pasar tus datos a otro dispositivo, exporta en uno e *Importar copia* en el otro.
- *Exportar bitácora (.csv)* la abre en Excel o Google Sheets.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | Toda la app |
| `manifest.webmanifest`, `icon*.png`, `icon.svg` | Nombre e ícono al instalarla |
| `sw.js` | Hace que funcione sin internet |
| `apple-touch-icon.png` | Ícono en iPhone/iPad |
| `apk/Ratio.apk` | App instalable para Android |
| `android/` | Proyecto de Android que genera el APK |
