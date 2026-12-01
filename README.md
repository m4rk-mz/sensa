# Sensa

Monitoreo de temperatura y humedad de los espacios de un negocio desde el
celular. Un nodo ESP32 con DHT11 envía lecturas al backend. Si la temperatura
supera el umbral del sensor, un LED avisa en el lugar, y un usuario del negocio
puede encenderlo, apagarlo o dejarlo en automático desde la app.

Proyecto del 3er parcial de Aplicaciones móviles.

## Equipo

| Integrante | Rol en el proyecto | Área |
|---|---|---|
| Marco Muñoz Pérez | Backend y coordinación técnica | `backend/` |
| Carlos Daniel Alonso Mendoza | Firmware del nodo ESP32 | `firmware/` |
| Jose Mateo Silva Morales | App móvil (usuario del negocio y administrador) | `frontend/` |

## Problema y solución

Los espacios donde se guardan productos sensibles al calor (cuartos de servidor,
almacenes de refrigeración, cocinas) necesitan saber cuándo se salen de rango.
Sensa mide la temperatura y la humedad con un sensor en el lugar, guarda el
historial y avisa con un LED cuando se supera el umbral. El administrador de la
plataforma y los usuarios de cada negocio consultan lo mismo desde la app.

## Funcionalidad integradora: IoT

- El ESP32 con DHT11 manda una lectura cada 30 segundos al backend.
- El backend decide si hay alerta comparando con el umbral del sensor y calcula
  qué debe hacer el LED.
- La app manda comandos (encender, apagar o automático) y el nodo confirma cuando
  los aplica. El estado del comando se muestra en la app.
- Un programador genera el reporte diario a las 00:10 (hora de Ciudad de México).

## Roles

| Rol | Qué puede hacer |
|---|---|
| Administrador de la plataforma | Ve el panel con estadísticas de todos los negocios, da de alta negocios y sensores, y promueve usuarios a administrador. |
| Usuario del negocio | Ve solo los sensores de su negocio, sus lecturas y su reporte del día. Puede encender o apagar el LED. |

El rol se determina en el backend a partir de la sesión y de la base de datos,
nunca desde el formulario. Un usuario no accede a datos de otro negocio aunque
cambie un identificador en la petición: la API responde 404.

## Arquitectura

| Componente | Tecnología | Arquitectura |
|---|---|---|
| Frontend | Flutter | MVVM: Modelo, Vista y VistaModelo |
| Backend | FastAPI (Python) | MC: Modelo y Controlador |
| Base de datos | PostgreSQL en Supabase (acceso por REST, sin ORM) | — |
| Nodo | ESP32 + DHT11 + LED | — |

Contraseñas con Argon2id. Sesión con JWT propio. El token del nodo se muestra
una sola vez, al registrar el sensor.

## Estructura del repositorio

| Carpeta | Contenido |
|---|---|
| `backend/` | API, modelos, controladores, SQL y pruebas. |
| `frontend/` | App Flutter con las carpetas `modelos`, `servicios`, `vistamodelos` y `vistas`. |
| `firmware/` | Código del ESP32 (Arduino IDE). |

## Cómo empezar

1. **Base de datos y API:** [`backend/README.md`](backend/README.md) explica el
   esquema SQL, las variables de entorno, el primer administrador y las pruebas.
2. **App:** [`frontend/README.md`](frontend/README.md) explica cómo correrla y
   cómo está organizada.
3. **Nodo:** [`firmware/README.md`](firmware/README.md) explica el cableado,
   el contrato con la API y la configuración.

El contrato de la API que usan la app y el firmware está en
[`backend/README.md`](backend/README.md), secciones 4 y 5.

## Pruebas de la demo

Estas son las pruebas que se hacen en la presentación. El detalle de cada una
está en [`backend/README.md`](backend/README.md), sección 7.

| # | Prueba | Dónde se cumple |
|---|---|---|
| 1 | Inicio de sesión con las dos cuentas y una contraseña incorrecta | `POST /auth/login` |
| 2 | Promover a administrador y que el cambio persista | `POST /admin/users/{id}/promover` |
| 3 | Dato inválido en el formulario | Validación en la app (VistaModelo) |
| 4 | Dato inválido enviado directo a la API | Modelos con rangos. Responde 422 y no guarda |
| 5 | Registro inválido insertado en la base | `backend/sql/02_pruebas.sql`. Se descarta al leer |
| 6 | Panel del administrador | `GET /admin/stats/negocios` |
| 7 | Flujo IoT completo | Lectura, alerta, comando, confirmación y estado en la app |
| 8 | Acceso a datos de otro negocio | Responde 404 |

## Requisitos de la materia

| Tema | Cómo se cumple |
|---|---|
| Tecnologías permitidas | FastAPI (backend), Flutter (frontend), Supabase (base de datos), IoT (funcionalidad integradora). |
| Arquitectura frontend | MVVM. El VistaModelo coordina la pantalla y valida las entradas. |
| Arquitectura backend | MC. Los modelos validan; los controladores aplican permisos. |
| Primer administrador | Script documentado en `backend/scripts/seed_admin.py`. |
| Contraseñas | Argon2id. Ninguna respuesta incluye contraseñas ni hashes. |
| Validación en frontend y backend | Campos obligatorios, formatos y rangos en ambos lados. |
| Datos leídos de la base | Se validan antes de devolverse. Los registros inválidos se excluyen de consultas, estadísticas y reportes. |
| Acceso por negocio | Cambiar un identificador en la URL responde 404. |

## Cuentas de prueba

El script de datos de prueba (`backend/scripts/seed_admin.py`, con la opción
`--demo`) crea una cuenta de administrador de plataforma y una cuenta de usuario
de un negocio. Las credenciales están documentadas en `backend/README.md`, sección 3.

## Tecnologías

- **Backend:** Python 3.11+, FastAPI, cliente de Supabase, Argon2id, JWT, APScheduler.
- **Base de datos:** PostgreSQL (Supabase).
- **App:** Flutter.
- **Hardware:** ESP32, DHT11, LED de alerta, zumbador activo.

## Secretos

Las llaves y contraseñas van en archivos `.env`, que git ignora. Cada carpeta
trae un `.env.example` con los nombres de las variables. La llave `service_role`
de Supabase solo vive en el servidor, nunca en la app ni en el repositorio.
