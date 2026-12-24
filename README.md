# 🎱 Bingo clásico

![Licencia: MIT](https://img.shields.io/badge/licencia-MIT-green.svg)

Bingo de 90 bolas que funciona íntegramente en el navegador, en un único archivo `index.html` (HTML + CSS + JavaScript, sin dependencias). Incluye un **bombo con voz** que canta las bolas en español y un **cartón** de bingo español para jugar en pantalla.

## Características

### 🎱 Modo BINGO (bombo)
- Bolas del 1 al 90, sin repetir, sacadas al azar con `crypto.getRandomValues`.
- Animación de la bola y color distinto para cada decena.
- **Canta cada bola en voz alta** (`speechSynthesis`, `es-ES`): primero el número completo y después cada dígito.
  - 54 → "cincuenta y cuatro, cinco, cuatro"
  - 7 → "siete"
  - 90 → "noventa, nueve, cero"
  - 21 → "veintiuno, dos, uno"
- Modo **Automático**: saca una bola cada 5 segundos y espera a que termine la voz antes de sacar la siguiente.
- Tablero con los 90 números, historial de las últimas bolas, contador "Bolas: X / 90" y barra de progreso.
- Velocidad de voz (normal o lenta) e interruptor para silenciar.
- Botón "Reiniciar partida" con confirmación.
- Al salir las 90 bolas se detiene el modo automático y se muestra un aviso.

### 🎟️ Modo CARTÓN
- Cartón aleatorio de bingo español: 3 filas × 9 columnas, 15 números y 5 por fila.
- Columna 1 de 1–9, columna 2 de 10–19, … y columna 9 de 80–90. Cada columna tiene de 1 a 3 números, ordenados y sin repetir.
- Pulsa una casilla para poner una ficha y púlsala de nuevo para quitarla.
- Detecta y avisa de **¡LÍNEA!** y **¡BINGO!**.
- Botones "Nuevo cartón" y "Quitar fichas".
- Puedes jugar con **1 a 6 cartones a la vez**. Al añadir más se conservan los que ya tienes, y "Nuevos cartones" y "Quitar fichas" actúan sobre todos.
- **Modo apaisado:** al girar el móvil de lado se muestra un cartón a tamaño grande, con selector para cambiar entre cartones. En vertical se muestran todos en una sola columna.
- Los avisos de línea y bingo indican a qué cartón pertenecen.

### 📱 Pantalla
- **Mantener pantalla encendida:** al abrir BINGO o CARTÓN se evita que el móvil se bloquee solo. Está activado por defecto, se puede desactivar con el interruptor y se libera al volver al inicio.
- **Pantalla completa:** se activa al abrir un modo (constante `FULLSCREEN`) y se puede entrar o salir en cualquier momento con el botón, con Esc o con el gesto del sistema.

### Diseño
- Estilo arcade de videojuego, con prioridad al móvil.
- Adaptado a distintos tamaños de pantalla, incluidos móviles pequeños (≈320 px), móviles apaisados y tablets. Respeta las zonas seguras (muescas y barras de gestos).
- Botones táctiles de al menos 52 px y foco visible para uso con teclado.
- Respeta la preferencia del sistema de reducir animaciones.

## Privacidad

- Todo se ejecuta en tu navegador.
- No hay backend, base de datos, analítica ni cookies.
- No se usa `localStorage` ni se guarda o envía ningún dato.
- No contiene claves ni secretos.

## Estructura

```
.
├── index.html   # toda la aplicación
├── README.md
└── LICENSE      # licencia MIT
```

## Configuración

Al inicio del bloque `<script>` de `index.html` está el objeto `CONFIG`:

| Constante | Valor por defecto | Descripción |
|---|---|---|
| `AUTO_MS` | `5000` | Tiempo entre bolas en modo automático (ms) |
| `VOICE_RATE` | `0.85` | Velocidad de la voz en "Normal" |
| `SLOW_RATE` | `0.7` | Velocidad de la voz en "Lenta" |
| `VOICE_VOLUME` | `1` | Volumen de la voz |
| `LANG` | `"es-ES"` | Idioma de la voz |
| `ANIM_LOCK_MS` | `700` | Bloqueo anti-pulsaciones repetidas durante la animación (ms) |
| `HISTORY` | `10` | Número de bolas mostradas en el historial |
| `FULLSCREEN` | `true` | Pasa a pantalla completa al abrir BINGO o CARTÓN |
| `SPEECH_TIMEOUT_MS` | `15000` | Tiempo máximo de espera por si el navegador no avisa del fin de la voz |

## Compatibilidad y notas

- Funciona en navegadores modernos (Chrome, Edge, Safari y Firefox).
- La voz depende del navegador y del sistema operativo. Se busca una voz `es-ES` y, si no la hay, cualquier voz `es-*`. Si no hay ninguna, se usa la voz por defecto del sistema.
- Si el navegador no admite `speechSynthesis`, aparece un aviso y la aplicación sigue funcionando sin voz.
- En iOS y algunos Android la voz solo se activa tras un toque del usuario, por eso la primera bola debe sacarse con el botón "Sacar bola".
- **Mantener pantalla encendida** usa la Screen Wake Lock API: Chrome y Edge 84+, Safari 16.4+ y Firefox 126+, siempre con HTTPS (GitHub Pages lo cumple) o en `localhost`. El sistema puede denegarla o retirarla, por ejemplo con ahorro de batería; en ese caso se muestra un aviso. Se suspende al cambiar de pestaña y se recupera al volver. No impide el bloqueo manual con el botón de encendido.
- **Pantalla completa** usa la Fullscreen API, con prefijo `webkit` para Safari antiguo. En iPhone no está disponible para páginas web y el botón se oculta; en iPad sí funciona.
- La vibración al sacar bola y al cantar línea o bingo solo funciona en los dispositivos que la admiten.

## Uso responsable

Esta herramienta está pensada como apoyo para partidas de bingo entre familia y amigos. Si vas a organizar partidas con dinero real de por medio, o abiertas al público, infórmate antes de la normativa de juego que te aplique.

## Apoya el proyecto

Si te ha sido útil, puedes [invitarme a un café](https://TU_ENLACE_DE_DONACION).

## Licencia

Distribuido bajo la licencia [MIT](LICENSE). Puedes usar, copiar, modificar y distribuir este proyecto, incluso con fines comerciales, siempre que conserves el aviso de copyright y el texto de la licencia.

© 2026 Joserra Sánchez
