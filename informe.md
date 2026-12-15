# Informe · Práctica UD4 · Vídeo y audio con FFmpeg

Nombre y apellidos: Javier Olaya Molina
Grupo:

Este informe es lo único que se entrega. Copia los comandos tal como los has escrito
y los datos tal como los muestra la herramienta. Los pesos se anotan en kB.

## 1. Entorno

Primera línea de `ffmpeg -version`:

```
ffmpeg version 9.1-full_build-www.gyan.dev Copyright (c) 2000-2026 the FFmpeg developers
```

Salida de la comprobación de los cuatro codificadores
(`ffmpeg -encoders | grep -E "libx264|libvpx-vp9|libmp3lame|libopus"` en Linux,
`ffmpeg -encoders | findstr "libx264 libvpx-vp9 libmp3lame libopus"` en Windows):

```
 V....D libx264              libx264 H.264 / AVC / MPEG-4 AVC / MPEG-4 part 10 (codec h264)
 V....D libx264rgb           libx264 H.264 / AVC / MPEG-4 AVC / MPEG-4 part 10 RGB (codec h264)
 V....D libvpx-vp9           libvpx VP9 (codec vp9)
 A....D libmp3lame           libmp3lame MP3 (MPEG audio layer 3) (codec mp3)
 A....D libopus              libopus Opus (codec opus)
```

## 2. Material de partida (ffprobe)

Datos que muestra `ffprobe -hide_banner` para cada archivo.

| Archivo | Contenedor | Códec | Resolución o canales | Duración | Tasa de bits | Peso |
|---------|------------|-------|----------------------|----------|--------------|------|
| entrada.mov | mov,mp4,m4a,3gp,3g2,mj2 (qt) | h264 (High) / aac (LC) | 1280x720 (30 fps) / mono (44100 Hz) | 00:00:15.00 | 3537 kb/s (vídeo 3367 kb/s, audio 160 kb/s) | 6476,8 kB (6.632.255 B) |
| entrada.wav | wav | pcm_s16le | 1 channel (mono, 44100 Hz) | 00:00:40.00 | 705 kb/s | 3445,4 kB (3.528.044 B) |

## 3. Conversiones

Una fila por archivo. «Códec según ffprobe» es lo que muestra `ffprobe` sobre el archivo
resultante, no lo que pediste en el comando.

| Archivo | Comando (una sola línea) | Códec según ffprobe | Peso | % del original |
|---------|--------------------------|---------------------|------|----------------|
| video.mp4 | `ffmpeg -i entrada.mov -c:v libx264 -crf 23 -preset medium -c:a aac -b:a 128k video.mp4` | h264 (High) / aac (LC) | 1679,9 kB (1.720.182 B) | 25,94 % |
| video.webm | `ffmpeg -i entrada.mov -c:v libvpx-vp9 -crf 30 -b:v 0 -c:a libopus -b:a 96k video.webm` | vp9 (Profile 0) / opus | 901,9 kB (923.527 B) | 13,92 % |
| audio.mp3 | `ffmpeg -i entrada.wav -c:a libmp3lame -q:a 4 audio.mp3` | mp3 (mp3float) | 349,0 kB (357.347 B) | 10,13 % |
| audio.opus | `ffmpeg -i entrada.wav -c:a libopus -ac 1 -b:a 32k audio.opus` | opus | 178,3 kB (182.607 B) | 5,18 % |

El porcentaje del vídeo se calcula sobre `entrada.mov` y el del audio sobre `entrada.wav`.

## 4. Recorte, redimensionado y fotograma

| Archivo | Comando (una sola línea) | Resultado según ffprobe (duración y resolución) |
|---------|--------------------------|--------------------------------------------------|
| recorte.mp4 | `ffmpeg -ss 2 -i entrada.mov -t 8 -vf scale=640:-2 -c:v libx264 -crf 23 -c:a aac -b:a 128k recorte.mp4` | Duración: 00:00:08.00; Resolución: 640x360; Códecs: h264 (High) / aac (LC); Peso: 295,9 kB (302.986 B) |
| poster.jpg | `ffmpeg -ss 3 -i entrada.mov -frames:v 1 poster.jpg` | Duración: 00:00:00.04 (1 fotograma); Resolución: 1280x720; Códec: mjpeg (Baseline); Peso: 38,5 kB (39.418 B) |

## 5. Efecto de -crf

Vídeo sin audio (`-an`) codificado con H.264 y cuatro valores de `-crf`. Reprodúcelos y
compáralos antes de contestar.

| -crf | Peso | ¿Se nota la pérdida de calidad? |
|------|------|---------------------------------|
| 18 | 4272,0 kB (4.374.569 B) | No. Conserva con fidelidad la textura granulada del cielo y las montañas, bordes definidos y degradado suave alrededor del sol. |
| 23 | 1434,4 kB (1.468.833 B) | Prácticamente imperceptible. Mantiene la nitidez de bordes y degradados; apenas se suaviza ligeramente el grano fino respecto a `-crf 18`. |
| 28 | 532,6 kB (545.339 B) | Sí, pérdida leve. Se alisa la textura fina en cielo y laderas, aparece ligero *banding* en el halo solar y un leve suavizado en los contornos. |
| 35 | 221,6 kB (226.894 B) | Sí, pérdida evidente. Desaparece casi todo el grano fino (zonas lavadas), *banding* marcado en el cielo y alrededor del sol, y artefactos de bloques (*blocking*) en los bordes de montañas y vegetación. |

Conclusión: Al aumentar el valor de `-crf`, el peso del archivo cae de forma muy acusada (de 4272,0 kB con `-crf 18` a 1434,4 kB con `-crf 23`, 532,6 kB con `-crf 28` y apenas 221,6 kB con `-crf 35`). La pérdida empieza a percibirse a partir de `-crf 28` (suavizado de texturas y ligero *banding* en degradados), volviéndose muy notoria en `-crf 35`. Para publicar en la web elegiría `-crf 23` (o en todo caso un rango `23–25`), porque reduce el peso a aproximadamente un tercio respecto a `-crf 18` manteniendo una calidad visual prácticamente idéntica al original sin artefactos apreciables.

## 6. Contenido de la carpeta

Pega la salida de `ls -l` (Linux) o de `dir` (Windows), entre las tres comillas.

```
 El volumen de la unidad C no tiene etiqueta.
 El número de serie del volumen es: D847-0A21

 Directorio de C:\Users\lourd\Documents\Ciclo\2º Año\Diseño\multimedia - practica2

14/12/2026  19:24    <DIR>          .
14/12/2026  19:18    <DIR>          ..
14/12/2026  19:23           357.347 audio.mp3
14/12/2026  19:23           182.607 audio.opus
11/12/2026  09:46         6.632.255 entrada.mov
11/12/2026  09:46         3.528.044 entrada.wav
11/12/2026  09:46             2.330 informe.md
14/12/2026  19:23            39.418 poster.jpg
14/12/2026  19:23           302.986 recorte.mp4
14/12/2026  19:24         4.374.569 v18.mp4
14/12/2026  19:24         1.468.833 v23.mp4
14/12/2026  19:24           545.339 v28.mp4
14/12/2026  19:24           226.894 v35.mp4
14/12/2026  19:23         1.720.182 video.mp4
14/12/2026  19:24           923.527 video.webm
              13 archivos     20.304.331 bytes
               2 dirs  48.275.423.232 bytes libres
```
