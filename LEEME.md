# Pivots · Archivo de Aprendizajes — guía de traspaso

Portafolio web del equipo Pivots para el examen final del Taller de Equipo y Proyecto
(Mención de Emprendimiento y Liderazgo en Equipos, FAE UDP). Presentación: viernes 4 de diciembre de 2026.

## Qué hay en esta carpeta

```
index.html            ← todo el sitio: estilos, estructura, contenido y código
assets/
  fonts/Andreas.ttf   ← tipografía de la marca
  logo-pivots.webp    ← logo lima con fondo transparente
  equipo.jpg          ← foto grupal
  equipo-recorte.webp ← la misma foto sin fondo (portada y caras de cada integrante)
  identidad-visual.jpg← lámina de identidad (evidencia del PechaKucha)
  ev/                 ← imágenes de evidencia de las fichas (América Solidaria y FRESCA)
LEEME.md              ← esta guía
```

`index.html` necesita la carpeta `assets/` al lado para verse bien. Muevan siempre la carpeta completa.

## Cómo verlo

Abran `index.html` en el navegador (doble clic). Si alguna imagen no carga, sirvan la carpeta con un
servidor local, por ejemplo `npx serve .`, y abran la dirección que indique.

## Cómo está armado

- Página única con dos vistas: el inicio y la ficha de cada proyecto (`#proyecto-01` … `#proyecto-09`).
- **Todo el texto está en el bloque `<script>`, en constantes de JavaScript.** Para cambiar contenido no
  hace falta tocar el HTML:

| Constante | Qué contiene |
|---|---|
| `EQUIPO` | Los 6 integrantes: letra, nombre, cara en la foto, habilidad, fortalezas, aporte, rol y aprendizaje individual |
| `PROYECTOS` | Las 9 fichas: contexto, desafío, investigación, decisiones, resultados, competencias, aprendizajes y evidencias |
| `PORTADAS` | La portada de cada proyecto en la galería (imagen o cifra clave) |
| `COMPETENCIAS` | Las 6 competencias del perfil de egreso de la mención (C1 a C6) |
| `TRAYECTORIA`, `EXPERIENCIAS`, `CAMBIOS` | Sección Trayectoria |
| `APRENDIZAJES` | Aprendizajes colectivos |
| `GANTT`, `ROLES`, `AJUSTES` | Carta Gantt real del 22/11, roles y bitácora de ajustes |
| `H` | Textos de ayuda que aparecen en los campos vacíos |

- Un campo con valor `null` aparece en el sitio como **"Por completar"** con la indicación de qué escribir.
  Dentro de un texto se puede marcar algo pendiente con `PEND("…")`.
- El botón de abajo a la derecha cuenta los campos pendientes de la vista y muestra la "versión limpia".
  **Antes de entregar, no debería quedar ninguno.**

## Lo que falta para terminar

1. **Aprendizaje individual** de cada integrante (`EQUIPO[].aprendizaje`). Lo pide la rúbrica (criterios 04 y 05).
2. **Cognito (ficha 09):** está vacía. No se encontraron archivos del proyecto. Completarla o quitarla de `PROYECTOS` y de `PORTADAS`.
3. **Resultados pendientes:** resultado del Desafío Futuro Copec, de JUMP Chile, cuántas empresas y socios logró Salimos a Recreo, feedback del PechaKucha y de FRESCA.
4. **Equipo de Money Maker (ficha 01):** quiénes participaron.
5. **Evidencias sin imagen:** capturas del prototipo de UniVuelta, de AuraRed / Brújula Azul, del brochure de Salimos a Recreo y de la presentación del PechaKucha. Guardarlas en `assets/ev/` y poner la ruta en `img` (agregar `fit: "contain"` si es un diagrama).
6. **Trayectoria:** "Cómo cambió nuestra forma de trabajar" (`CAMBIOS`) y lo que hacemos distinto en los aprendizajes 05 y 06.
7. **Bitácora de ajustes** (`AJUSTES`): lo que cambió de la Carta Gantt y por qué. La rúbrica lo premia (criterio 07, nivel Destacado).
8. **Confirmar fechas:** Copec y UniVuelta están ubicados en el primer semestre por la carpeta donde estaban.
9. `HOY` está fijo en `[11, 27]`: actualizarlo (o calcularlo con la fecha actual) para que la franja amarilla de la Gantt marque el día correcto.
10. **Publicarlo online** con un enlace accesible para entregarlo en Canvas (ver abajo).

## Publicación

El brief pide Readymag, Framer, Wix "u otra plataforma equivalente", publicado online con enlace accesible.
Opciones con este archivo:
- **Hosting estático gratuito** (Netlify Drop, GitHub Pages, Vercel): subir la carpeta completa tal cual.
- **Readymag / Framer / Wix:** usar este sitio como guía de estructura, contenido y diseño, y montarlo allá.

## Sistema visual

- Colores de marca: morado `#550ABA` y lima `#E4FF00`. Fondo casi negro `#0E0619` y papel `#F4F1FA`.
- Tipografías: Andreas (títulos), Instrument Sans (texto), IBM Plex Mono (etiquetas).
- Referencias de diseño: studioacker.com, willvint.com y ateliercestparla.com.
- La S invertida del logo se usa como motivo (clase `s-giro`).

## Cuidados

- **Privacidad:** se dejaron fuera fotos de clientes de Money Maker, una boleta con RUT, capturas de transferencias y los RUT y teléfonos de los formularios de Copec. No los agreguen sin permiso.
- **Tipografía:** la licencia de Andreas dice "Free for Personal Use" (Rometheme). Para un trabajo académico debería servir; confírmenlo si el sitio queda público.
- **Fuentes del contenido:** Documento Maestro de Pivots, informes, bitácoras, formularios y presentaciones de cada proyecto, la Carta Gantt del portafolio y la malla de la mención (perfil de egreso, Charla Menciones ICO UDP 22/11/2025).

## Para pedirle a Claude que siga

> Este es el portafolio web de mi equipo Pivots. Lee `LEEME.md` y después `index.html`. Todo el contenido
> está en las constantes del bloque `<script>`. Ayúdame a completar los campos pendientes de la lista
> "Lo que falta para terminar", sin cambiar el diseño, y revisa el resultado en el navegador.
