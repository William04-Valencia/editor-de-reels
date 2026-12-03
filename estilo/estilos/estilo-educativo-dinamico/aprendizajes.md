# Aprendizajes del estilo Educativo dinámico

Lo técnico que se aprendió entrenándolo. Las reglas finales están en `perfil.md`; aquí va **cómo se llegó a ellas** y **cómo se hace cada cosa**.

## Recorrido por versiones

| Versión | Qué cambió | Qué dijo el creador |
|---|---|---|

## Cómo se hace cada cosa
- 2026-11-25 · Referencias: `referencia.ts` bajó los 3 reels de Instagram con yt-dlp, sin cookies y sin problema. Los links se guardaron sin los parámetros de rastreo (`utm_source`, etc.).
- 2026-11-25 · `medir.ts` mide bien los subtítulos chicos que se quedan en una franja fija (ref-1 y ref-3, n=10 cada uno). En ref-2 los subtítulos se mueven junto a la cabeza y solo agarró 2 palabras clave amarillas: para ese reel, los subtítulos se leyeron a ojo en `hoja.jpg`.
- 2026-11-25 · `overlays.ts` cuenta las palabras clave amarillas como "sticker" (color vivo). Para este estilo, sticker + tarjeta = capas de texto grandes.
- 2026-11-25 · El texto detrás de la persona se confirmó sacando un cuadro con ffmpeg (ref-2, 44.6 s): la cabeza tapa la última letra de "PERSONAS".
- Para armar una versión: `herramientas/vivo.ts <slug> --desde N --notas proyectos/<slug>/notas-director.estilo-educativo-dinamico.json` (subtítulos pegados al pecho, palabras clave y titulares `detras: true`).

- 2026-11-25 · `medir-capas.ts` (repetido con las variables de whisper cargadas a mano): sin titular fijo y 0 tarjetas con caja en los 3 reels, como se veía en las hojas. Su transcripción da la velocidad del habla: 128, 249 y 290 palabras en 29.9, 55.6 y 67.5 s. Tardó 136, 232 y 448 s (whisper large-v3 en CPU).

- 2026-12-03 · Primer reel (feria ganadera, `proyectos/2026-12-03-feria-ganadera`, final v13): los titulares se arman con `herramientas/vivo.ts` y `notas-director.estilo-educativo-dinamico.json` (ancla a la coronilla con dy −55 a −150 y `detras: true`). Cuando la cara está muy cerca de la cámara no hay lugar arriba: ahí van con `detras: false` para que se lean.
- 2026-12-03 · Las tarjetas normales del director no caben en tomas donde la cara queda en la mitad de abajo del cuadro: este estilo va sin tarjetas (`sin_tarjetas`) y con texto vivo.
- 2026-12-03 · Animaciones de CODE ART: se piden en 1080×1920 con todo lo importante en la franja y 700–1308, se recortan a 1080×608 (`crop=1080:608:0:700`) y entran como insert `tarjeta` de 760×428 centrado en y 1285, sin audio y con un whoosh.
- 2026-12-03 · Aviso fijo: una píldora de texto vivo en y 1450, partida en tramos que se vuelven a abrir en cada cambio de toma; se esconde mientras hay un recuadro.
- 2026-12-03 · Efectos por tramo que el editor no trae (blanco y negro, voz de megáfono): se hacen sobre una copia de la base (`base-fx.mp4`, ffmpeg `hue=s=0` + filtro de megáfono con cruce de 40 ms) y la EDL apunta a esa copia.

- 2026-12-03 · Video "trabado" con velocidad ×1.1: `base.ts` aceleraba con `setpts=PTS/F,fps=30` y botaba 1 de cada ~11 cuadros (un salto cada 10 cuadros en la base). Ahora usa `framerate=fps=30` (mezcla los dos cuadros vecinos): en la base quedan solo los saltos de los cambios de toma. Si una etapa sale "vigente" después de cambiar código, `--forzar`.

## Qué no funcionó
- 2026-11-25 · La primera vez, `medir-capas.ts` falló en los 3 reels: no encontró whisper-cli porque `EDITOR_WHISPER_CLI` y `EDITOR_VAD_CLI` se fijaron con setx y el proceso de Claude Code era anterior. Se arregla cargándolas desde el registro de usuario o reiniciando Claude Code.
- 2026-11-25 · En Windows, con `sandbox.enabled: true` en `.claude/settings.json`, Claude Code no deja correr ningún comando (no hay sandbox). El creador creó `.claude/settings.local.json` con `"sandbox": {"enabled": false}`.

## Costos
Lo que se gastó (Apify, Gemini u otros), con la fecha y el sí del creador.

| Fecha | Servicio | Qué | Costo |
|---|---|---|---|
