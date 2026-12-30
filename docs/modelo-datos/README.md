# CLUB DE TENIS

## Fases del backend

1.  Modelo de datos
2.  Entidades y script de datos iniciales
3.  Login y roles
4.  Disponibilidad
5.  Reservar y cancelar
6.  Bloqueos
7.  Pruebas en Postman, memoria y vídeo

## Modelo de datos

### Entidades

| Entidad | Qué representa | Datos |
| --- | --- | --- |
| Usuario | Persona con cuenta en la aplicación | nombre, apellidos, correo, contraseña (cifrada con hash), número de socio, rol |
| Pista | Pista del club | por definir |
| Reserva | Un usuario ocupa una pista en una fecha y hora | usuario, pista, fecha, hora |

### Relaciones

```
Usuario  1 --- N  Reserva  N --- 1  Pista
```

- Un usuario puede tener muchas reservas; cada reserva es de un solo usuario.
- Una pista puede tener muchas reservas; cada reserva es de una sola pista.
- La reserva no copia los datos del usuario ni de la pista: apunta a ellos con claves foráneas.

### Roles

| | Socio | Admin |
| --- | --- | --- |
| Nombre y apellidos | ✅ | ✅ |
| Correo y contraseña | ✅ | ✅ |
| Número de socio | ✅ | ❌ |
| Qué puede hacer | Reservar | Bloquear |

## Decisiones y justificación

### 1. Una sola entidad Usuario con rol

- **Decisión:** una entidad `Usuario` con un atributo `rol` (`SOCIO` o `ADMIN`).
- **Alternativas descartadas:** dos entidades separadas (cliente y admin) y herencia (Persona, Socio y Admin).
- **Motivo:** los dos tienen casi los mismos datos y solo cambian los permisos. Con herencia, Admin quedaría vacío; con dos tablas, el login tendría que buscar el correo en ambas.

### 2. Evitar la doble reserva en la base de datos

- **Decisión:** restricción única sobre `(pista, fecha, hora)` en Reserva.
- **Motivo:** si solo se comprobara en Java, dos peticiones simultáneas podrían ver la franja libre a la vez. La base de datos tiene la última palabra.
- **El usuario no entra en la restricción:** si entrara, dos socios distintos podrían reservar la misma pista y franja.
- **Respuesta de la API:** «Esta franja ya no está disponible».
- **Requisitos:** RF04, RNF07, CA06 y CA07.

## Pendiente de decidir

- [ ] Atributos de Pista (RF11 habla de desactivar pistas, no de borrarlas).
- [ ] Cancelar una reserva: borrar la fila o marcarla como cancelada.
- [ ] Impedir que un socio reserve dos pistas a la misma hora: restricción única sobre `(usuario, fecha, hora)`. No está en el análisis; validar con el club.
- [ ] Cómo guardar los bloqueos para que nadie reserve una franja bloqueada.
- [ ] Qué dato se podrá actualizar: el reto (RA6 f) pide actualizar y eliminar, y el MVP no modifica nada.
