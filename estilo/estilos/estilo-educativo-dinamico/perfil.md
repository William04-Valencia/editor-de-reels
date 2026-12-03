# Estilo Educativo dinámico

Perfil vivo del estilo. **Manda sobre el borrador del director y sobre lo que diga `/editar` cuando choquen.** Los valores que lee el código están en `perfil.json` (misma carpeta), sección `motor`.

- **Estado:** aprobado (2026-12-03)
- **Versión:** 1
- **De dónde sale:** 3 reels de referencia que nombró el creador (ver `fuentes.json`). Los 3 son de la misma cuenta.
- **Reel de referencia:** `proyectos/2026-12-03-feria-ganadera/salida/final-v15.mp4` (edición v15): 20.2 s, 67 palabras (199/min), 11 titulares (32.7/min), 3 píldoras, 2 recuadros de CODE ART, 36 subtítulos, 12 SFX, −14.1 LUFS / −1.5 dBTP, validar 9 de 9 reglas (4 N/A), QA 5 de 5 checks (2 N/A). n=1 reel.

## Reglas vigentes

### Storytelling (lo decide el director, Claude)
- **Gancho en los primeros 3 s:** un problema que le duele al que ve, o una escena actuada que lo interrumpe. En ref-1 abre con el problema ("cortes aburridos" que no enganchan); en ref-3, con una escena de dos personas que termina en "VENDER MÁS".
- **Promesa con número:** "tres cosas", "5 niveles". Dice cuánto viene.
- **Pasos numerados**, cada uno con su titular grande ("PRIMERO", "DOS", "El número cuatro"), y en cada paso el texto en pantalla sigue la explicación.
- **Cierre:** llamado a seguir la cuenta o a ir al link, con el @ en amarillo abajo (ref-1 y ref-2) o el link en pantalla (ref-3).

### Ritmo y cortes
- Velocidad: **×1.1**, sin cambiar el tono de la voz (decisión del creador, 2026-11-25). Las referencias ya editadas van a ~258 palabras por minuto (n=3); al probar en tu crudo comparamos tu ritmo final con ese número.
- Qué se corta: **cortes suaves**, se quitan las pausas de más de 0.3 s (decisión del creador, 2026-11-25). También se quitan las partes donde te repites o te corriges.
- **Sin huecos largos ni voces ajenas** (corrección del creador, 2026-12-03): la voz cuenta desde 24 dB sobre el piso (con la voz limpia del todo, el piso queda en ~−80 dB y los roces se colaban como voz), y se cortan las voces sueltas de menos de 0.8 s sin palabras tuyas (el "ya" de quien graba).
- **La cámara casi quieta y el fondo a la vista** (corrección del creador, 2026-12-03): sin el acercamiento automático de `encuadre.ts` (base con `--sin-encuadre`) y con muy pocos zooms, solo en un golpe que lo pida. El ritmo lo dan los cambios de lugar entre tomas, los textos y las animaciones. Las referencias cambian de plano cada ~2 s (toma mediana 2.04 s, n=3), pero eso sale de grabar en varios lugares, no de zooms.

### Texto en pantalla
- **Subtítulos:** 1 a 2 palabras, blanco con borde gris fino, pegados al pecho (debajo de la barbilla: barbilla + 115 px). Letra: Inter ExtraBold (la más cercana a la sans gruesa de ref-2 y ref-3). Se arman con `herramientas/vivo.ts` (subtítulos pegados a ti). Mientras hay un recuadro de animación bajan a y ≈ 1546. Las referencias van en MAYÚSCULAS (2 de 3), pero el subtítulo vivo del editor todavía no las aplica: el primer reel salió en minúsculas (ver "Falta herramienta").
- **Palabras clave grandes:** amarillo (#FCCF02) con borde o sombra oscura, MAYÚSCULAS, muy grandes (alto de mayúscula ~90 px base, unas 2 veces el subtítulo). Casi siempre con 1 o 2 palabras blancas chicas arriba que las presentan ("SI LAS" → "PERSONAS"). Entran de golpe, sin rebote.
- **Texto detrás de la persona, cuando sea necesario:** cuando la palabra clave cruza la cabeza o el cuerpo, va **detrás** de tu silueta (titular vivo con `detras: true`). Si cabe sin cruzar, va encima, arriba de la cabeza.
- Ritmo de capas de texto grandes (amarillas y blancas): **~18 por minuto**.
- Titular fijo todo el video: **no**. Cada sección tiene su titular y se va.

### Stickers, logos y memes
- Zona segura y si se vale tapar la cara: los subtítulos y titulares no tapan boca ni ojos; lo que cruza la cabeza va detrás.
- El creador dejó stickers, memes y capturas **a criterio de Claude** (2026-11-25). Criterio:
  - **Stickers:** ~2 por minuto, solo donde refuercen una idea (un logo cuando nombras una marca, un ícono en un paso). Nunca encima de una palabra clave grande.
  - **Memes:** máximo 1 por reel, en un momento de humor o de contraste (como el de ref-2). Solo de los que el creador agregue con permiso.
  - **Capturas de pantalla:** como insert cuando la frase habla de algo que se puede mostrar (un post, una métrica, una app), como en ref-2.
- Logos: de marcas que nombres, con `herramientas/stickers/logo.ts` (Simple Icons CC0 o svgl MIT).

### Sonido
- SFX **sí** (decisión del creador, 2026-11-25): un golpe o un whoosh en las **palabras clave grandes** y en los **cambios de toma o punch-in**. Nunca en cada subtítulo. En las referencias no había evidencia de sonidos al aparecer el texto: esto es decisión del creador, no medición.
- Fuentes permitidas: las que el creador agregue a `biblioteca/sfx/` con licencia.
- Variedad: sin repetir un mismo sonido en las últimas 5 apariciones con sonido, ni la misma categoría más de 2 veces seguidas.

### Demos de pantalla
- Grabaciones de pantalla a pantalla completa con flechas y notas (ref-1 muestra la línea de tiempo del editor). Tema: oscuro.

## Lo que NO va
- Cajas o píldoras de fondo detrás del texto (no se vieron en ninguna de las 3 hojas; `medir-capas.ts` encontró 0 tarjetas con caja en los 3 reels). Excepción pedida por el creador (2026-12-03): una **píldora de aviso** aparte (p. ej. "ENTRADAS GRATIS"), abajo en y 1450, que se vuelve a abrir en cada cambio de toma y se esconde mientras hay un recuadro.
- Rebote o "pop" al entrar (0 cuadros de pop en 25 capas medidas).
- Un titular que se queda todo el video.

## Falta herramienta
Lo que el estilo pide y el editor todavía no sabe hacer, con una propuesta de cómo construirlo.
- **Subtítulos vivos en MAYÚSCULAS.** Propuesta: campo `mayusculas` en `SubtitulosVivos` (`src/estilo/texto-vivo.ts`) con `textTransform: uppercase` en `src/reel/TextoVivo.tsx`, y que `validar.ts` mida el ancho en mayúsculas.
- **Ancho de los titulares en mayúsculas.** `anchoTexto` usa 0.52 em medido en minúsculas: en mayúsculas se queda corto (EMPRENDIMIENTOS a 100 px estima 780 y mide 946), así que `validar.ts` no ve cuando un titular se sale de x 135–945 y el render no lo achica. Mientras tanto: titulares de más de ~14 letras a ≤ 84 px.
- **Transición de barrido con desenfoque de movimiento** entre tomas (ref-1). Propuesta: un `Efecto` nuevo `tipo: "barrido"` de 4–6 cuadros en el corte: desplazamiento lateral de la toma + desenfoque direccional, en `src/reel/` junto a `Desenfoque.tsx`.
- **Destello de luz naranja** entre tomas (ref-2). Propuesta: `Efecto` `tipo: "destello"` de 6–10 cuadros: degradado naranja con mezcla "screen" que sube y baja.
- **Sacudida de cámara** en golpes de énfasis. Propuesta: `Efecto` `tipo: "sacudida"`: traslación pseudoaleatoria de 6–12 px base durante 6–8 cuadros.
- **Letra serif retro amarilla** de ref-1. No hay una OFL parecida en `biblioteca/fuentes/`. La más cercana disponible es Instrument Serif; si se quiere esa voz, hay que bajar una OFL de Google Fonts y registrarla en `biblioteca/LICENCIAS.md`.
- **Tomas de dron, contrapicado, caminando y en varios lugares**: eso es de **grabación**, no de edición. El editor no lo puede inventar. Guía para grabar: el mismo guion en 3–4 lugares o ángulos distintos, cambiando cada 1–2 frases.

## Números de referencia
Cada número con su n y su fuente. Lo que no se midió va como N/A con lo que falta.

| Qué | Valor | n | Fuente |
|---|---|---|---|
| Cambios de toma por minuto | 21.5 (ref-1 22.0 · ref-2 21.5 · ref-3 15.1) | 3 reels | `ritmo.json` |
| Toma mediana | 2.04 s (1.52 · 2.04 · 3.16) | 3 reels | `ritmo.json` |
| Subtítulo: y del centro (base 1920) | 1024 (1017 · N/A · 1030) | 2 reels, 20 eventos | `subtitulos.json` |
| Subtítulo: alto de mayúscula | ~41 px base (39.7 · 42.4) | 2 reels, 20 eventos | `subtitulos.json` |
| Subtítulo: palabras por evento (p50) | 1 a 2.5 (2.5 · N/A · 1) | 2 reels, 20 eventos | `subtitulos.json` |
| Subtítulo: duración (p50) | 0.44 a 0.72 s | 2 reels, 20 eventos | `subtitulos.json` |
| Subtítulo: mayúsculas | 2 de 3 reels (ref-1 0 % · ref-3 100 % · ref-2 visto a ojo) | 3 reels | `subtitulos.json` + `hoja.jpg` |
| Subtítulo: color | blanco (#FEFDFC · #FCFEFC), borde gris 3.75–4.5 px | 2 reels | `subtitulos.json` |
| Palabra clave: color | amarillo #FCCF02, borde #1E191B ~16 px | 1 reel, 2 eventos (n bajo) | ref-2 `subtitulos.json` |
| Palabra clave: alto de mayúscula | ~90 px base | 1 reel, 2 eventos (n bajo) | ref-2 `subtitulos.json` |
| Capas de texto grandes por minuto | 18.0 (18.0 · 10.8 · 23.1) | 3 reels, 45 capas | `overlays.json` (clases sticker + tarjeta) |
| Entrada de las capas | de golpe: pop 0 cuadros, escala inicial 1 | 3 reels, 25 capas | `overlays.json` |
| SFX al aparecer | 0 % · 16.7 % · 15.2 % (al azar: 3.5 · 15 · 10.8 %) | 3 reels, 64 eventos | `overlays.json` |
| Texto detrás de la persona | visto: "PERSONAS" con la cabeza encima | 1 cuadro (ref-2, 44.6 s) | revisado a ojo |
| Tomas de otro lugar por minuto | 20.0 · 2.2 · 6.2 | 3 reels | `overlays.json` (inserts) |
| Velocidad del habla (ya editada) | ~258 palabras/min (256.9 · 268.7 · 257.8) | 3 reels, 667 palabras | whisper de `medir-capas.ts` (palabras ÷ duración del audio) |
| Titular fijo | no hay en ninguno | 3 reels | `capas.json` (ninguna línea de arriba se repite en ≥ 70 % de las lecturas) |
| Tarjetas con caja | 0 | 3 reels | `capas.json` |

Nota de medición: `overlays.ts` clasifica las palabras clave amarillas como "sticker" porque son de color vivo. En las hojas de contacto de ref-1 no hay stickers de verdad, así que esa cuenta se leyó como capas de texto.

## Historial de entrenamiento
Frases literales del creador, con fecha. No se borra.
- 2026-11-25: "Me gustan los efectos que hacen, el storytelling usado, las transiciones, los efectos de cámara, los efectos del texto detrás de las personas cuando sea necesario."
- 2026-11-25 · Velocidad: "×1.1 un poco más rápido".
- 2026-11-25 · Pausas: "Suave".
- 2026-11-25 · Stickers y memes: "memes, stockers y capturas que tu consideres".
- 2026-11-25 · Sonidos: "con sonidos y efectos, explicame como agregarlos para que los cargues".
- 2026-12-03 · Cámara (reel de la feria ganadera): "quiero que salgan los elementos del fondo, no hagas tantos cambios en la camara".
- 2026-12-03 · Frase final del reel de la feria: "cuando digo "porque son nuestros clientes" ponlo blanco y negro y con un efecto de sonido de megafono pero sin subirle tanto el volumen". Aprobó la muestra: "Así está bien".
- 2026-12-03 · Borrador v8 del reel de la feria: "veo unas pausas muy largas y un error en la grabación, se oye una voz diciendo "ya"".
- 2026-12-03 · Borrador v12: "solo sería un aviso constante pero no aburridor que diga "entradas gratis"".
- 2026-12-03 · Marcas: confirmó "Cremhelado" (una palabra) y "Distrihelados Sucre".
- 2026-12-03 · Final v14: "veo el video como trabado" (era la aceleración botando cuadros; se arregló en `base.ts`).
- 2026-12-03 · Final v15: "Sí, lo apruebo". El estilo pasa a **aprobado**.
