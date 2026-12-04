# PS Audio Cutter Pro Android

Editor de audio independiente, desarrollado en Kotlin con WebView local, para Android 8 o superior.

**Funciones beta**: importar audio, cortar fragmentos, dividir por X partes, dividir por duración, eliminar silencios largos y guardar MP3 (128/192/256 kbps). El procesamiento se realiza localmente, sin subir grabaciones a servidores.

El codificador LameJS se descarga durante la **compilación** desde su repositorio público y se incluye en el APK, para que la aplicación instalada trabaje sin internet. Licencia LGPL-3.0: https://github.com/zhuker/lamejs

**Compilación**: Acciones > Compilar PS Audio Cutter APK > última ejecución > Artefactos > PS-Audio-Cutter-Pro-APK. Dentro del ZIP aparecerá app-debug.apk solamente cuando la compilación termine correctamente.

**Estado**: Proyecto beta, todavía sin APK comprobado en un teléfono real. El navegador Android puede no decodificar todos los formatos. Para entrevistas extensas, el procesamiento en memoria puede requerir mucha RAM. El archivo original nunca se modifica.

La marca tipográfica Pepe Simancas Capa está incluida. El PNG oficial no se incorpora en esta primera subida del repositorio.

## Modo «Preparar para Google Pinpoint»

Añadido el 4 de diciembre de 2026. Desde el editor elige fragmentos de **15, 30, 45, 60, 90 o 110 minutos** y solapamiento de **0, 2 o 5 segundos**. Genera un ZIP con MP3 numerados, un archivo `INDICE_Pinpoint.csv` con los tiempos de la grabación original y un `LEEME_Pinpoint.txt`. Esta función **no sube archivos ni realiza transcripciones automáticamente**: debes extraer los MP3 y subirlos a https://journaliststudio.google.com/pinpoint/.

Según la ayuda oficial de Pinpoint, los archivos de audio deben durar como máximo dos horas y ser menores de 8 GB: https://support.google.com/pinpoint/answer/11991982?hl=es-419. El modo Pinpoint conserva las pausas y no altera la grabación original. Las partes se procesan en la memoria del teléfono; en grabaciones de varias horas la versión Windows ofrece mayor estabilidad y menor consumo de RAM.
