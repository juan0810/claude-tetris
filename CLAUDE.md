# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Proyecto

Tetris en JavaScript vanilla (HTML5 Canvas + CSS). Sin dependencias, sin `package.json`, sin build, sin linter y sin tests. La documentación del proyecto (README) está en español.

## Ejecutar

- Abrir `index.html` directamente, o servir con cualquier servidor estático: `python3 -m http.server 8000` y visitar `http://localhost:8000`.
- No hay comandos de build, lint ni test. Para verificar un cambio hay que jugar en el navegador.

## Arquitectura

Tres archivos: `index.html` (canvas `#board` 300×600, canvas `#next-canvas` 120×120, panel HUD y overlay), `style.css` y `game.js` (toda la lógica, script clásico con `'use strict'`, sin módulos).

Puntos de `game.js` que requieren entender varias partes a la vez:

- **Estado global mutable**: `board, current, next, score, lines, level, paused, gameOver, lastTime, dropAccum, dropInterval, animId` se declaran juntos y los reinicia `init()`. `init()` también es el handler del botón de reinicio.
- **Tablero y piezas**: `board` es una matriz `ROWS×COLS` con `0` o un índice de color 1–7. `PIECES` y `COLORS` se indexan con el mismo número (índice 0 = `null`), así que añadir o cambiar una pieza exige tocar ambos arrays y el `Math.random() * 7` de `randomPiece`.
- **Ciclo de vida de una pieza**: `loop` (por `requestAnimationFrame`) o `softDrop`/`hardDrop` → `lockPiece()` → `merge()` + `clearLines()` + `spawn()`. `spawn()` mueve `next` a `current` y dispara `endGame()` si la nueva pieza ya colisiona.
- **Puntuación/velocidad**: `clearLines` actualiza score, nivel (cada 10 líneas) y `dropInterval = max(100, 1000 - (level-1)*90)`. Soft drop suma 1 punto por fila y hard drop 2 por celda. El `keydown` handler llama a `updateHUD()` al final de cada tecla.
- **Rotación**: `rotateCW` + wall kicks horizontales simples `[0,-1,1,-2,2]` en `tryRotate` (no es SRS).
- **Pausa/fin**: ambos usan `cancelAnimationFrame(animId)` y el mismo `#overlay`; reanudar reinicia `lastTime` para evitar un salto de `dt`.
- **Render**: `draw()` repinta todo cada frame (grid, tablero, ghost con alpha 0.2, pieza actual); `drawNext()` solo se llama desde `spawn()`.
- Si cambian `COLS`, `ROWS` o `BLOCK`, hay que actualizar también las dimensiones del canvas en `index.html`.
