<p align="center">
  <img src="cartube.svg" alt="Cartube" width="96" />
</p>

<h1 align="center">Cartube</h1>

<p align="center">
  App multimedia (vídeos, música, TV, deportes y cine) para <b>Android, Android TV, Windows y LG webOS</b>, con una sola versión para todas las plataformas.
</p>

> **Este repositorio es solo un escaparate.** Cartube es un proyecto de **uso privado**: ni el código fuente ni los instaladores se publican (el motivo está al final).

---

## En cifras

- **4 plataformas** desde un único número de versión: Android y Android TV (un mismo APK), Windows (instalador) y LG webOS (IPK).
- **Versión 1.0.19**, después de unas 40 entregas versionadas entre la 0.9.3 y la 1.0.19.
- Android: **63 ficheros Kotlin**, con pruebas unitarias y de instrumentación.

## Arquitectura

| Plataforma | Tecnología |
|---|---|
| **Android / Android TV** | Kotlin, Jetpack Compose, Media3 (ExoPlayer), OkHttp, Coil. Interfaz adaptada a móvil, tablet y mando de TV |
| **LG webOS** | JavaScript empaquetado con esbuild para Chromium 87, servicio Node 12 en la tele, Shaka Player y MSE + mp4box para reproducir por fragmentos |
| **Windows** | Electron con `contextIsolation`, `sandbox` y CSP: sin Node en el renderer y con puentes IPC. Reutiliza la interfaz de webOS con una capa propia para PC (barra lateral, reproductor de escritorio, atajos de teclado) |

```
            ┌──────────── VERSION común + scripts/sync-version ────────────┐
            │                                                               │
   Android / Android TV (Kotlin)      Windows (Electron)       LG webOS (JS + Node)
            │                                │                         │
            └──── mesh local cifrada ────────┘                         │
            │                                │                         │
            └──────── actualizaciones firmadas (Cloudflare Worker) ────┘
```

## Lo más interesante técnicamente

### 🔁 Mesh entre dispositivos, sin cuenta ni servidor
Los dispositivos de casa se invitan con un **código temporal** y, en la misma wifi, comparten historial, progreso, listas, suscripciones y ajustes, **borrados incluidos**.
- Descubrimiento por UDP y sincronización por TCP en la red local.
- **Emparejamiento con ECDH (P‑256)**: del secreto compartido y el código de invitación se deriva una clave con HMAC‑SHA256, y los datos viajan cifrados con **AES‑GCM**.
- Revisiones por hash del estado, para saber qué hay que sincronizar, y *tombstones* para que un borrado no "resucite" al sincronizar.
- Misma implementación en Kotlin (Android) y en Node (Windows), compatibles entre sí.

### 📦 Actualizaciones automáticas firmadas
- Un **Cloudflare Worker** sirve un manifiesto con destinos separados (Android, Android TV, Windows y webOS) y los paquetes de cada versión.
- El manifiesto va **firmado con RSA‑SHA256** y las apps llevan fijada la clave pública. Cada paquete trae tamaño y **SHA‑256** firmados, y se rechaza cualquier firma inválida, origen ajeno o descarga incompleta.
- En Android también se comprueba que el APK nuevo tenga la **misma firma** que el instalado, incluido un camino de compatibilidad para Android 9.
- Nunca se instala nada sin que el usuario lo confirme. En la LG, que no permite autoinstalarse, la app detecta la versión nueva y explica cómo instalarla desde el PC.

### 🎬 Reproducción en cada plataforma
- **Android:** Media3, con YouTube en 4K usando VP9 por hardware en lugar de AV1 por software, y una versión adaptada del extractor Matroska de Media3 (Apache‑2.0) para MKV.
- **LG webOS:** reproducción por fragmentos con MSE y mp4box (búfer acotado y *seek* por generaciones), Shaka para DASH y MKV/HEVC con el reproductor nativo.
- **Enviar a la tele** desde el móvil: cola o reproducción directa, mando desde el móvil, subtítulos (SRT, SSA y TTML convertidos a VTT) y aprobación con token temporal.
- Detalles como «¿Sigues ahí?» tras 2 h sin interacción, para que no suene toda la noche.

### 🧰 Proceso de entrega
- `VERSION` única y un script que la propaga y comprueba que todas las plataformas coinciden.
- Flujo de publicación con pruebas *smoke* del ejecutable de Windows antes de subir nada. Si fallan, no se publica.
- Nunca se reutiliza un número ya publicado, para evitar problemas de caché y de firmas.

## ¿Por qué no se publica?

Cartube puede reproducir contenido de **fuentes de terceros** (addons de la comunidad, torrents y listas de TV públicas), cuyo uso legal depende de lo que reproduzca cada persona y del país. Por eso es un proyecto **personal y de uso privado**:

- El código fuente y los instaladores **no son públicos** ni se distribuyen.
- La app no incluye ni recomienda contenido; los torrents son un motor genérico.
- Este escaparate solo enseña la **ingeniería**: arquitectura multiplataforma, sincronización, actualizaciones y reproducción.
