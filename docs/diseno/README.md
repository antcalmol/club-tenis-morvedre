# Diseño de la interfaz

Prototipo en Figma del sistema de reserva de pistas del Club Tenis Morvedre. Corresponde a la tarea **T03** (issue #3) y a la Entrega 1 del Reto DIW (RA1), con entrega el 23/12/2026.

**Archivo de Figma:** https://www.figma.com/design/yPwJe21eNKPLh6qQYyWFT5

## Estado

| Fase | Contenido | Estado |
| --- | --- | --- |
| 1. Planificación | Principios de comunicación visual, paleta y tipografía | Hecha (08/12/2026) |
| 2. Wireframes | Alternativas de la pantalla de calendario | Hecha |
| 3. Guía de estilos | Estilos, iconos y componentes con estados | Hecha |
| 4. Pantallas | 9 pantallas de escritorio y 8 de móvil, con mensajes | Hecha |
| 5. Prototipo | Navegación entre pantallas | Hecha |
| 6. Informe | PDF justificativo (máximo 2 páginas) | Hecha (entregado) |

## Estructura del archivo de Figma

| Página | Contenido |
| --- | --- |
| [1 · Planificación y wireframes](https://www.figma.com/design/yPwJe21eNKPLh6qQYyWFT5?node-id=0-1) | Paleta, tipografía, principios y wireframes del calendario |
| [2 · Guía de estilos](https://www.figma.com/design/yPwJe21eNKPLh6qQYyWFT5?node-id=4-2) | Iconos, botón, franja, día, campo, aviso, cabeceras, navegación inferior, ventana emergente y tarjeta de reserva |
| [3 · Pantallas](https://www.figma.com/design/yPwJe21eNKPLh6qQYyWFT5?node-id=4-3) | Pantallas de escritorio (1440 × 1024) y móvil (390 × 844) |

## Pantallas

| Nº | Pantalla | Escritorio | Móvil |
| --- | --- | --- | --- |
| 01 | Inicio de sesión | [Ver](https://www.figma.com/design/yPwJe21eNKPLh6qQYyWFT5?node-id=52-81) | [Ver](https://www.figma.com/design/yPwJe21eNKPLh6qQYyWFT5?node-id=65-100) |
| 01b | Inicio de sesión con error | [Ver](https://www.figma.com/design/yPwJe21eNKPLh6qQYyWFT5?node-id=56-119) | [Ver](https://www.figma.com/design/yPwJe21eNKPLh6qQYyWFT5?node-id=65-118) |
| 02 | Calendario de disponibilidad | [Ver](https://www.figma.com/design/yPwJe21eNKPLh6qQYyWFT5?node-id=69-150) | [Ver](https://www.figma.com/design/yPwJe21eNKPLh6qQYyWFT5?node-id=86-227) |
| 03 | Confirmar reserva | [Ver](https://www.figma.com/design/yPwJe21eNKPLh6qQYyWFT5?node-id=95-246) | [Ver](https://www.figma.com/design/yPwJe21eNKPLh6qQYyWFT5?node-id=99-480) |
| 04 | Reserva confirmada | [Ver](https://www.figma.com/design/yPwJe21eNKPLh6qQYyWFT5?node-id=104-436) | [Ver](https://www.figma.com/design/yPwJe21eNKPLh6qQYyWFT5?node-id=104-661) |
| 05 | Franja no disponible | [Ver](https://www.figma.com/design/yPwJe21eNKPLh6qQYyWFT5?node-id=106-638) | [Ver](https://www.figma.com/design/yPwJe21eNKPLh6qQYyWFT5?node-id=106-858) |
| 06 | Mis reservas | [Ver](https://www.figma.com/design/yPwJe21eNKPLh6qQYyWFT5?node-id=110-827) | [Ver](https://www.figma.com/design/yPwJe21eNKPLh6qQYyWFT5?node-id=111-1017) |
| 06b | Cancelar reserva | [Ver](https://www.figma.com/design/yPwJe21eNKPLh6qQYyWFT5?node-id=115-1013) | [Ver](https://www.figma.com/design/yPwJe21eNKPLh6qQYyWFT5?node-id=115-1109) |
| 07 | Bloquear franjas (administrador) | [Ver](https://www.figma.com/design/yPwJe21eNKPLh6qQYyWFT5?node-id=118-1092) | — |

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
