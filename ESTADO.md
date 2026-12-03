# ESTADO

Estado: reel de la feria ganadera aprobado por el creador (proyectos/2026-12-03-feria-ganadera/salida/final-v15.mp4 y final-v15-1080x1920.mp4) y estilo "estilo-educativo-dinamico" marcado como aprobado con ese reel de referencia.

## Qué se hizo
- 2026-11-25 · Instalación completa en Windows (doctor 13 de 13). Fuentes de Inter hechas en esta máquina (sha256 distinto del registrado; anchos y métricas iguales).
- 2026-11-25 · `/entrenar-estilo` "educativo dinámico" con 3 reels de Instagram; perfil v1 en `estilo/estilos/estilo-educativo-dinamico/`.
- 2026-12-03 · Reel de la feria ganadera (anuncio de Crocanty en la Expo Girardot): 4 tomas iPhone HDR → SDR (zscale + tonemap hable), voz limpia con DeepFilterNet (total), unidas en `proyectos/_crudos-preparados/feria-ganadera/feria-ganadera-crudo.mov`.
- 2026-12-03 · Biblioteca de SFX: 5 paquetes CC0 de Kenney (bajados desde Chrome porque kenney.nl ya no da el zip directo; sha256 iguales a los fijados) + síntesis propia: 108 originales.
- 2026-12-03 · Edición: texto vivo (11 titulares, varios detrás de la persona), subtítulos 1–2 palabras en el pecho, 2 animaciones de CODE ART en recuadro 16:9 bajo la barbilla, píldora "ENTRADAS GRATIS", final en blanco y negro con voz de megáfono (base-fx.mp4), sin el "ya" ni pausas largas.
- 2026-12-03 · revisor-qa sobre v13 (21 de 27 checks): v14 corrige el cuadro vacío al inicio de cada subtítulo vivo (`src/reel/TextoVivo.tsx`, opacidad con `entra(g + 1, 2)`), 3 titulares fuera de x 135–945, el choque de la píldora con un subtítulo y 3 pares de SFX muy juntos. Marcas confirmadas por el creador.
- 2026-12-03 · El creador vio el final "como trabado": `herramientas/base.ts` botaba cuadros al acelerar (×1.1); ahora mezcla cuadros con `framerate=fps=30` (prueba nueva en `pruebas/unit/velocidad.test.ts`, 44 de 44 pasan). Base, cara, silueta y base-fx rehechos; final v14 re-renderizado.
- 2026-12-03 · Arreglos de Windows en el código: `herramientas/editar.ts` (lanza las etapas con node + tsx cli en win32) y `herramientas/sfx/catalogar.ts` (Pixabay opcional sin carpeta; tar en vez de unzip en win32).

## Qué sigue
- Pendiente del editor (Falta herramienta en el perfil): subtítulos vivos en MAYÚSCULAS y ancho de titulares en mayúsculas en `anchoTexto`.
- Hacer `/empezar` para completar `creador.json` (nombre, @).
- Aprobar los pops de Kenney escuchando `out/f3-sfx/hoja-pop.wav` (opcional).

## Decisiones
- 2026-11-25 · Creador: velocidad ×1.1, cortes suaves, stickers/memes/capturas a criterio de Claude, SFX sí.
- 2026-11-25 · Subtítulos en Inter ExtraBold MAYÚSCULAS, 1–2 palabras, pegados al pecho.
- 2026-12-03 · Creador: cámara casi quieta y fondo a la vista (base con `--sin-encuadre`, sin zooms).
- 2026-12-03 · Creador: animaciones en recuadro con él a la vista; para que quepa bajo la barbilla se bajó la franja de subtítulos de la plantilla (`estilo/estilo.json`, y≈1546).
- 2026-12-03 · Creador: sin pausas largas ni voces ajenas → aires del estilo con umbral 24 dB y voces sueltas < 0.8 s fuera.
- 2026-12-03 · En Windows no hay sandbox: el creador lo apagó solo en su máquina con `.claude/settings.local.json`.
