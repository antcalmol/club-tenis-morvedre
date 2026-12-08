# Diseño de la interfaz

Prototipo en Figma del sistema de reserva de pistas del Club Tenis Morvedre. Corresponde a la tarea **T03** (issue #3) y a la Entrega 1 del Reto DIW (RA1), con entrega el 23/12/2026.

**Archivo de Figma:** https://www.figma.com/design/yPwJe21eNKPLh6qQYyWFT5

## Estado

| Fase | Contenido | Estado |
| --- | --- | --- |
| 1. Planificación | Principios de comunicación visual, paleta y tipografía | Hecha (08/12/2026) |
| 2. Wireframes | Dos alternativas de la pantalla principal, escritorio y móvil | Pendiente (11-13/12) |
| 3. Guía de estilos | Estilos, espaciados y componentes con estados | Pendiente (14-16/12) |
| 4. Pantallas | 6 pantallas de escritorio y 6 de móvil, con mensajes | Pendiente (17-20/12) |
| 5. Prototipo | Navegación entre pantallas | Pendiente (21/12) |
| 6. Informe | PDF justificativo (máximo 2 páginas) | Pendiente (22/12) |

## Paleta de colores

Parte de los colores de la web del club (clubtenismorvedre.com), ajustados para cumplir WCAG 2.2 nivel AA: contraste de 4,5:1 en texto normal y de 3:1 en texto grande y componentes.

| Rol | Color | Uso | Contraste |
| --- | --- | --- | --- |
| Principal | `#49763A` | Cabecera y botón principal, con texto blanco | 5,34:1 |
| Acento | `#A6E35A` | Día seleccionado y detalles, siempre con texto oscuro | 11,04:1 con `#1D1D1D` |
| Fondo | `#F5F7F2` | Fondo de las pantallas; tarjetas en `#FFFFFF` | 15,63:1 con el texto |
| Texto | `#1D1D1D` | Texto principal | 16,86:1 sobre blanco |
| Texto secundario | `#595959` | Etiquetas y ayudas | 7,0:1 sobre blanco |

El verde `#62914C` de la cabecera de la web del club no se usa con texto blanco, porque solo alcanza 3,7:1.

### Estados de las franjas y mensajes

| Estado | Fondo | Texto o borde | Contraste |
| --- | --- | --- | --- |
| Libre | `#FFFFFF` | Borde de 2 px `#49763A` | 5,34:1 |
| Reservada | `#E4E7EB` | Texto `#4B5563` | 6,09:1 |
| Bloqueada | `#FCEFC7` | Texto `#6B4E00` e icono de candado | 6,74:1 |
| Error | `#FEF3F2` | Texto y borde `#B42318` e icono de aviso | 6,05:1 |
| Éxito | `#EAF5E1` | Texto `#2E5B22` e icono de confirmación | 7,07:1 |

Ningún estado depende solo del color: todos llevan texto y, cuando procede, un icono (WCAG 1.4.1).

## Tipografía

| Uso | Fuente | Pesos |
| --- | --- | --- |
| Principal: títulos, botones y cabecera | Montserrat (la de la web del club) | 600 y 700 |
| Secundaria: texto, horarios y formularios | Inter | 400 y 500 |

Escala de tamaños: títulos de 32, 24 y 20 px; texto de 16 px; texto secundario de 14 px. Las dos fuentes son gratuitas en Google Fonts.
