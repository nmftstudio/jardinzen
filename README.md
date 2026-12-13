# Dharma Noir · El Jardín del Dharma

Un jardín zen que muerde. Juego de exploración contemplativa en canvas, hecho en JavaScript puro, donde cada rincón del mapa guarda una enseñanza budista y Mara te caza con sus venenos mientras la descubrís.

**NMFT Studio** · [nmft.ar](https://nmft.ar) · Vanilla JS, sin build, un solo archivo.

---

## Qué es

Caminás por un jardín enorme dividido en zonas. En cada nodo leés una enseñanza, la completás con la palabra clave correcta y hacés florecer una flor en tu propio jardín. Pero el jardín no es tranquilo: la Ira te persigue, el Deseo te arrastra y la Duda te frena. La única defensa real es la quietud.

## Cómo se juega

**Controles**

| Acción | Teclado | Táctil / mouse |
|---|---|---|
| Moverse | Flechas o WASD | Tocar o clickear el suelo |
| Pulso de atención | Espacio | Botón ⚡ ATENCIÓN |
| Ayuda | Botón `?` | Botón `?` |

**Mecánicas**

- **Calma:** es tu vida. Baja si te alcanzan los venenos y sube si te quedás quieto. Si llega a 0, Mara te vence y volvés a tu jardín con 40 de calma.
- **Venenos de Mara:** 30 enemigos en el mapa.
  - **Ira** (estrella roja): te persigue.
  - **Deseo** (cubo magenta): te arrastra hacia él.
  - **Duda** (niebla): te frena si entrás en ella.
- **Quietud:** 1,5 segundos quieto y no te ven; 3 segundos y disolvés los venenos cercanos. Se reaparecen pasado un tiempo.
- **Pulso de atención:** cuesta 25 de calma y disuelve todo lo que esté a 260 px.
- **Enseñanzas:** al tocar un nodo se abre la carta. Contemplala, respondé y se abre una flor en tu jardín.
- **Prácticas especiales:**
  - *Estanque:* respiración guiada, 3 ciclos parejos (mantené el botón unos 4 s).
  - *Arena:* rastrillá más de la mitad del jardín caminando para revelar la enseñanza de la impermanencia.
- **Templo:** se abre con 30 enseñanzas.
- **Rangos:** Caminante, Semilla, Brote (10), Flor de loto (25), Bodhisattva (40).
- **Ciclo día/noche** con luciérnagas, y el progreso se guarda solo.

## El mapa

El mundo mide 3500 × 1300 px, con cámara que sigue al caminante.

| Zona | Contenido |
|---|---|
| Tu jardín (sur) | Acá florecen tus enseñanzas aprendidas |
| Estanque | Loto y práctica de respiración |
| Jardín de arena | Sutras del Diamante y del Corazón, rastrillado |
| Bosque de bambú | Lojong, cuento zen, Kalama Sutta |
| Colina del ganso | Jataka, Mettā, Cuatro Verdades |
| Claro de las parábolas | 8 parábolas tradicionales |
| El Sendero de Mara | 26 nodos, uno por capítulo del Dhammapada |
| Templo (norte) | Final del recorrido |

En total son **45 enseñanzas**: 19 en las zonas clásicas y 26 en el Sendero de Mara.

## Correrlo

No hay dependencias ni paso de build. Es un único HTML.

```bash
git clone https://github.com/nmftstudio/jardinzen.git
cd jardinzen
# abrí index.htm en el navegador, o servilo localmente:
python3 -m http.server 8000
```

Necesita conexión a internet solo para cargar las tipografías de Google Fonts (Press Start 2P y VT323); sin ellas usa una monoespaciada de respaldo.

**Publicar con GitHub Pages:** en el repo, Settings → Pages → rama `main`, carpeta raíz. El archivo principal tiene que llamarse `index.htm` o `index.html`.

## Estructura del código

Todo vive en `index.htm`, con tres bloques:

1. **CSS:** tokens de color en `:root`, estilo de tarjetas, HUD y scanlines CRT.
2. **HTML:** canvas, HUD, modal y toast.
3. **JavaScript:** contenido, estado, mundo, controles, modales, `update()` y `draw()`.

### Agregar una enseñanza a mano

En el arreglo `T`:

```js
{
  id: 'miEnsenanza',          // único
  x: 1000, y: 600,            // posición en el mapa
  i: '🪷',                     // ícono
  t: 'Título',
  tag: 'Zona · Fuente',
  tx: 'Texto de la enseñanza.',
  src: 'Fuente completa',
  rf: 'Pregunta de reflexión.',
  q: 'Pregunta del quiz',
  o: ['Opción A', 'Opción B', 'Opción C'],
  a: 1                        // índice de la respuesta correcta
}
```

Opcional: `k:'breath'` para convertirlo en práctica de respiración, o `k:'rake'` para el de la arena.

### Agregar un capítulo del Dhammapada

En el arreglo `D`, con la palabra clave entre `[[ ]]`. El quiz se arma solo con dos distractores tomados de los otros capítulos:

```js
['🔥', 'Título', 'Nombre del capítulo', 'Reflexión', 'Texto con [[palabra]] clave.']
```

### Parámetros para ajustar la dificultad

- `E` (cantidad y tipo de enemigos), velocidades dentro de `update()`.
- Costo del pulso: función `pulse()`.
- `NEED`: enseñanzas para abrir el templo.
- `P.sp`: velocidad del jugador.

## Persistencia

El progreso se guarda en `localStorage` bajo la clave `jdz2`:

```json
{ "learned": ["loto", "d0"], "calma": 60, "rake": false, "seen": true, "kills": 0 }
```

El botón «Empezar de nuevo» del templo lo borra.

## Bibliografía

Las enseñanzas están basadas en textos clásicos del budismo (Dhammapada, sutras del Diamante y del Corazón, Lojong, Kalama Sutta, Jatakas, Mettā, parábolas y cuentos zen) y en *El Dhammapada: el Sendero de la Realización Interior* (Editorial Hastinapura, versión de Claudio Dossetti) como guía de estructura por capítulos. Todos los textos del juego son **paráfrasis propias**, no copias de ninguna traducción.

## Pendientes e ideas

- Jefes por zona y un modo «Mara despierta» nocturno.
- Sonido ambiente y música chiptune.
- Estaciones del año que cambian el jardín.
- Diario con las reflexiones del jugador.
- Paleta exacta de nmft.ar.

## Licencia

A definir.
