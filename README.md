# Club Tenis Morvedre · Reserva de pistas

Aplicación web para que los socios del Club Tenis Morvedre consulten la disponibilidad de las pistas y hagan sus reservas desde el móvil o el ordenador. El administrador del club puede, además, bloquear franjas horarias.

Es el **Proyecto Intermodular de 2º de DAW** (Desarrollo de Aplicaciones Web) del IES Camp de Morvedre, curso 2026-2027.

## Funcionalidades

### MVP

| Funcionalidad | Quién la usa | Tarea |
| --- | --- | --- |
| Inicio de sesión con roles y contraseñas cifradas | Socio y administrador | T09, T11 |
| Calendario de disponibilidad de pistas por día | Socio | T12, T13 |
| Reserva de una franja, con reglas y control de duplicados | Socio | T14, T15 |
| Consulta de mis reservas | Socio | T17 |
| Cancelación de una reserva dentro de plazo | Socio | T18 |
| Bloqueo de franjas | Administrador | T19 |

### Mejoras previstas (should-have)

- Límite de reservas activas por socio (T33).
- Vista de ocupación y anulación de reservas por el administrador (T34).
- Gestión de socios desde el panel (T35).
- Configuración de pistas y horario (T36).

## Tecnologías

| Capa | Tecnología |
| --- | --- |
| Diseño | Figma |
| Cliente | Angular, con diseño adaptable a móvil y escritorio |
| Servidor | Java con Spring Boot (API REST) |
| Base de datos | MySQL |
| Contenedores | Docker |
| Integración y despliegue continuos | GitHub Actions |
| Pruebas de la API | Postman y pruebas automáticas del servidor |

## Estado del proyecto

El trabajo se organiza en 6 hitos. Las tareas están en las [issues](https://github.com/antcalmol/club-tenis-morvedre/issues), agrupadas por [hito](https://github.com/antcalmol/club-tenis-morvedre/milestones).

| Hito | Objetivo | Fecha prevista |
| --- | --- | --- |
| H1 · Diseño cerrado | Prototipo, base de datos, contrato de la API y entorno Docker funcionando | 20/12/2026 |
| H2 · Inicio de sesión y disponibilidad | Inicio de sesión y calendario funcionando en cliente y servidor | 10/01/2027 |
| H3 · Primera funcionalidad completa | Reserva de extremo a extremo integrada, con CI en marcha | 24/01/2027 |
| H4 · MVP completo y probado | MVP funcional completo y probado | 07/02/2027 |
| H5 · Desplegado y validado | Aplicación desplegada con HTTPS y CD, y validada con usuarios | 21/02/2027 |
| H6 · Entrega final | Memoria y presentación | 26/02/2027 |

**Ahora mismo:** el prototipo en Figma está terminado (T03). En curso: estructura del repositorio, modelo de datos, contrato de la API y entorno con Spring Boot y MySQL en Docker (T01, T04, T06, T07 y T08).

## Documentación

| Documento | Contenido |
| --- | --- |
| [Diseño de la interfaz](docs/diseno/README.md) | Paleta, tipografía, accesibilidad (WCAG 2.2 AA), guía de estilos y las 17 pantallas del prototipo |
| [Prototipo en Figma](https://www.figma.com/design/yPwJe21eNKPLh6qQYyWFT5) | Wireframes, guía de estilos y pantallas de escritorio y móvil |

Más adelante se añadirán la documentación técnica (API, base de datos e instalación, T29) y el manual de usuario (T30).

## Instalación y puesta en marcha

Pendiente. Se documentará cuando el entorno con Docker esté listo (T07).

## Forma de trabajo

- Cada tarea es una issue con su requisito, estimación, dependencias e hito.
- Los cambios se integran en `main` mediante pull request.
- Una tarea se da por terminada cuando cumple la **definición de terminado**: integrada en `main`, criterios de aceptación cumplidos y pruebas en verde, funcionando en móvil y escritorio, sin incidencias críticas, documentación actualizada y horas reales anotadas en el tablero.

## Autor

**Antoni Josep Calatayud Moltó**, alumno de 2º de DAW en el IES Camp de Morvedre.

## Licencia

Este proyecto se distribuye bajo la licencia MIT. Consulta el archivo [LICENSE](LICENSE).
