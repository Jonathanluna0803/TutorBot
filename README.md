# TutorBot - Sistema de Asesorías Académicas Automatizado con n8n

## Integrantes

- Pedro Díaz
- Jonathan Rueda

---

## Tabla de Contenidos

1. [Descripción del Proyecto](#descripción-del-proyecto)
2. [Objetivos](#objetivos)
3. [Arquitectura del Proyecto](#arquitectura-del-proyecto)
4. [Arquitectura del Sistema](#arquitectura-del-sistema)
5. [Requisitos Previos](#requisitos-previos)
6. [Instalación y Configuración](#instalación-y-configuración)
7. [Tecnologías Utilizadas](#tecnologías-utilizadas)
8. [Base de Datos](#base-de-datos)
9. [Estructura de los Workflows](#estructura-de-los-workflows)
10. [Flujo Principal (WF01)](#flujo-principal-wf01)
11. [Workflow WF02 - Solicitar Tutoría](#workflow-wf02---solicitar-tutoría)
12. [Workflow WF03 - Consultar Tutorías](#workflow-wf03---consultar-tutorías)
13. [Workflow WF04 - Cancelar Tutoría](#workflow-wf04---cancelar-tutoría)
14. [Funcionamiento General](#funcionamiento-general)
15. [Flujo Conversacional](#flujo-conversacional)
16. [Decisiones de Diseño](#decisiones-de-diseño)
17. [Funcionalidades Implementadas](#funcionalidades-implementadas)
18. [Evidencias de Funcionamiento](#evidencias-de-funcionamiento)
19. [Resolución de Problemas (Troubleshooting)](#resolución-de-problemas-troubleshooting)
20. [Conclusiones](#conclusiones)
21. [Posibles Mejoras](#posibles-mejoras)
22. [Referencias y Recursos](#referencias-y-recursos)

---

# Descripción del Proyecto

TutorBot es un sistema automatizado desarrollado con **n8n** cuyo objetivo es facilitar la gestión de asesorías académicas mediante un chatbot de Telegram.

El sistema permite que los estudiantes puedan solicitar, consultar y cancelar tutorías de forma automática, mientras administra la información mediante Google Sheets y organiza el flujo de conversación utilizando múltiples workflows especializados.

A diferencia de un proceso manual basado en mensajes de texto sueltos o coordinación por correo, TutorBot mantiene una **máquina de estados por usuario** (almacenada en la hoja `SESSIONS`), lo que le permite guiar al estudiante paso a paso a través de un flujo conversacional de varios turnos (wizard), validar disponibilidad de tutores en tiempo real y evitar cruces de horario.

---

# Objetivos

## Objetivo General

Desarrollar un chatbot inteligente que automatice el proceso de gestión de asesorías académicas mediante Telegram y n8n.

## Objetivos Específicos

- Automatizar la solicitud de tutorías.
- Consultar tutorías registradas.
- Permitir la cancelación de tutorías.
- Gestionar el estado de cada conversación (sesiones por usuario).
- Integrar Telegram con Google Sheets como base de datos.
- Implementar múltiples workflows independientes y modulares.
- Validar disponibilidad de tutores en tiempo real para evitar dobles reservas.
- Ofrecer una interfaz conversacional guiada, minimizando errores de digitación del usuario mediante botones interactivos.

---

# Arquitectura del Proyecto

El proyecto está dividido en cuatro workflows principales, cada uno con una responsabilidad única y bien delimitada:

| Workflow | Función |
|----------|----------|
| TutorBot-01 (WF01) | Workflow principal encargado de recibir todos los mensajes desde Telegram, gestionar la sesión del usuario y enrutar hacia el sub-workflow correspondiente |
| WF02 | Solicitud de tutorías (selección de materia, fecha, motor de asignación de tutor y confirmación) |
| WF03 | Consulta de tutorías registradas por el estudiante |
| WF04 | Cancelación de tutorías, liberación de horario y actualización de estado |

Esta separación en workflows independientes sigue un principio de **responsabilidad única**: cada sub-workflow puede probarse, depurarse y modificarse sin afectar la lógica de los demás, y se comunican entre sí mediante el nodo nativo de n8n `Execute Workflow`.

---

# Arquitectura del Sistema

El sistema sigue una arquitectura orientada a eventos, donde cada mensaje entrante de Telegram dispara una ejecución independiente del workflow principal. El estado de la conversación no vive en memoria del proceso, sino que se persiste en Google Sheets (`SESSIONS`), lo que permite que el bot recuerde en qué paso del flujo se encuentra cada usuario incluso entre mensajes separados por minutos u horas.

```mermaid
graph TD
    U[Usuario en Telegram] -->|mensaje / botón| TG[Telegram Bot API]
    TG -->|webhook| N8N[n8n - Motor de Automatización]
    N8N --> WF01[TutorBot-01: Router Principal]
    WF01 -->|pantalla_actual = solicitar| WF02[WF02: Solicitar Tutoría]
    WF01 -->|pantalla_actual = consultar| WF03[WF03: Consultar Tutorías]
    WF01 -->|pantalla_actual = cancelar| WF04[WF04: Cancelar Tutoría]
    WF02 --> GS[(Google Sheets\nTutorBot_DB)]
    WF03 --> GS
    WF04 --> GS
    WF01 --> GS
    GS -->|respuesta| N8N
    N8N -->|mensaje de respuesta| TG
    TG --> U
```

### Componentes principales

- **Telegram Bot API**: punto de entrada y salida de toda la interacción con el usuario (mensajes de texto y botones en línea / *inline keyboards*).
- **n8n**: motor de orquestación que ejecuta la lógica de negocio mediante workflows visuales compuestos por nodos.
- **Google Sheets (`TutorBot_DB`)**: actúa como base de datos relacional simplificada, con una hoja por entidad (sesiones, tutores, disponibilidad, tutorías).
- **Ngrok**: expone el webhook local de n8n a una URL pública HTTPS, requisito de Telegram para poder entregar actualizaciones del bot durante el desarrollo.

### Patrón de máquina de estados

Cada usuario tiene una fila en la hoja `SESSIONS` con dos campos clave:

- `pantalla_actual`: en qué flujo se encuentra (`menu`, `solicitar`, `consultar`, `cancelar`).
- `paso_actual`: en qué paso específico dentro de ese flujo se encuentra (0, 1, 2, 3...).

Cada sub-workflow lee estos campos al iniciar su ejecución y usa un nodo `Switch` para decidir qué rama de la conversación ejecutar, permitiendo que un wizard de varios pasos (por ejemplo, Solicitar Tutoría: materia → fecha → confirmación) se reconstruya correctamente en cada nueva ejecución, ya que cada mensaje de Telegram dispara una ejecución de workflow completamente nueva e independiente.

---

# Requisitos Previos

Antes de desplegar este proyecto se necesita:

- **Cuenta de n8n** (self-hosted o cloud) — este proyecto fue desarrollado y probado sobre n8n `2.27.5` self-hosted en Windows.
- **Node.js** (v18 o superior) si se instala n8n vía `npm install -g n8n`.
- **Bot de Telegram** creado a través de [@BotFather](https://t.me/BotFather), con su token de acceso.
- **Cuenta de Google** con una hoja de cálculo de Google Sheets propia, y credenciales de **Service Account** (o OAuth2) con permisos de edición sobre dicha hoja.
- **Ngrok** (o una alternativa de túnel HTTPS como Cloudflare Tunnel) para exponer el webhook de Telegram durante desarrollo local. En producción, se recomienda un dominio propio con HTTPS válido.
- Conocimientos básicos de JavaScript (los nodos `Code` del proyecto usan JS estándar de Node.js).

---

# Instalación y Configuración

### 1. Clonar el repositorio

```bash
git clone https://github.com/<usuario>/Proyecto_TutorBot_ApellidoNombre.git
cd Proyecto_TutorBot_ApellidoNombre
```

### 2. Instalar y levantar n8n

```bash
npm install -g n8n
n8n start
```

Por defecto, n8n queda disponible en `http://localhost:5678`.

### 3. Exponer el webhook públicamente (Telegram lo exige)

```bash
ngrok http 5678
```

Copia la URL pública HTTPS generada (por ejemplo `https://xxxx.ngrok-free.dev`) y vuelve a iniciar n8n con esa URL configurada como variable de entorno, para que registre correctamente el webhook de Telegram:

```bash
set WEBHOOK_URL=https://xxxx.ngrok-free.dev/
n8n start
```

> Nota: los túneles gratuitos de ngrok generan una URL distinta cada vez que se reinician. Si reinicias ngrok o n8n, deberás repetir este paso y reactivar el workflow principal para que Telegram registre la nueva URL.

### 4. Configurar credenciales en n8n

Desde la interfaz de n8n (`Settings → Credentials`), crea:

- **Telegram API**: pega el token del bot obtenido con BotFather.
- **Google Sheets (Service Account)**: sube el archivo JSON de la cuenta de servicio de Google Cloud, y comparte tu Google Sheet con el correo de esa cuenta de servicio (o configúrala como "Cualquier persona con el enlace - Editor" si usas una API key).

### 5. Preparar la base de datos (Google Sheets)

Crea una hoja de cálculo llamada `TutorBot_DB` con las siguientes pestañas y encabezados (ver detalle completo en la sección [Base de Datos](#base-de-datos)):

- `SESSIONS`
- `TUTORES`
- `DISPONIBILIDAD`
- `TUTORIAS`

Agrega al menos un tutor activo en `TUTORES` y algunos horarios `Libre` en `DISPONIBILIDAD` para poder probar el flujo de asignación.

### 6. Importar los workflows

En n8n, ve a `Workflows → Import from File` e importa, en este orden:

1. `TutorBot - Consultar (WF03).json`
2. `TutorBot - Solicitar Tutoría (WF02).json`
3. `TutorBot - Cancelar Tutoría (WF04).json`
4. `TutorBot-01.json`

En cada workflow, reasigna las credenciales de Google Sheets y Telegram que creaste en el paso 4 (n8n no importa las credenciales por seguridad, solo la referencia).

### 7. Activar los workflows

Activa primero **WF02, WF03 y WF04** (n8n exige que los sub-workflows referenciados estén publicados antes de permitir activar el workflow principal), y por último activa **TutorBot-01**.

### 8. Probar

Abre una conversación con tu bot en Telegram y envía `/start`.

---

# Tecnologías Utilizadas

- **n8n** `2.27.5` — motor de automatización de flujos de trabajo (low-code).
- **Telegram Bot API** — interfaz conversacional con el usuario final.
- **Google Sheets API** — persistencia de datos (sesiones, tutores, disponibilidad, tutorías).
- **JavaScript (Node.js runtime de n8n)** — lógica de negocio dentro de los nodos `Code` (motor de asignación de tutores, parsing de callbacks, formateo de mensajes).
- **Google OAuth2 / Service Account** — autenticación contra la API de Google Sheets.
- **Ngrok** — túnel HTTPS para exponer el entorno de desarrollo local a los servidores de Telegram.

---

# Base de Datos

El sistema utiliza Google Sheets como base de datos, dentro de un único archivo llamado `TutorBot_DB`. Cada pestaña actúa como una tabla.

Las hojas implementadas son:

- `SESSIONS`
- `TUTORES`
- `DISPONIBILIDAD`
- `TUTORIAS`

```mermaid
erDiagram
    SESSIONS {
        string telegram_user PK
        string pantalla_actual
        string paso_actual
        string datos_parciales
    }
    TUTORES {
        string id_tutor PK
        string nombre
        string especialidad_materias
        string estado
    }
    DISPONIBILIDAD {
        string id_dispo PK
        string id_tutor FK
        string dia_semana
        string hora_inicio
        string hora_fin
        string estado
        string fecha
    }
    TUTORIAS {
        string id_tutoria PK
        string id_estudiante
        string id_tutor FK
        string materia
        string fecha
        string hora
        string estado
    }
    TUTORES ||--o{ DISPONIBILIDAD : "tiene horarios"
    TUTORES ||--o{ TUTORIAS : "dicta"
```

---

## Hoja SESSIONS

Esta hoja almacena el estado actual de la conversación de cada usuario. Es el corazón de la máquina de estados del bot: sin ella, el sistema no podría recordar en qué paso de un flujo (por ejemplo, "esperando la fecha de la tutoría") se encuentra un estudiante entre un mensaje y el siguiente.

| Campo | Descripción |
|--------|-------------|
| `telegram_user` | ID numérico único del chat de Telegram del usuario. Actúa como llave primaria. |
| `pantalla_actual` | Flujo activo del usuario: `menu`, `solicitar`, `consultar` o `cancelar`. |
| `paso_actual` | Paso numérico dentro del flujo activo (ej. `0` = inicio, `1` = esperando materia, `2` = esperando fecha, `3` = esperando confirmación). |
| `datos_parciales` | Cadena JSON con los datos capturados hasta el momento en el flujo actual (materia seleccionada, tutor propuesto, lista de tutorías cancelables, etc.). |

Agregar captura.

![Sessions](ASSETS/IMG/image2.png)

---

## Hoja TUTORES

Contiene la información de los tutores registrados en el sistema.

| Campo | Descripción |
|--------|-------------|
| `id_tutor` | Identificador único del tutor (ej. `T001`). |
| `nombre` | Nombre completo del tutor. |
| `especialidad_materias` | Materia(s) que el tutor puede impartir. |
| `estado` | `Activo` o `Inactivo`. Solo los tutores `Activo` son considerados por el motor de asignación. |

Agregar captura.

![Tutores](ASSETS/IMG/image3.png)

---

## Hoja DISPONIBILIDAD

Almacena la disponibilidad horaria de cada tutor.

| Campo | Descripción |
|--------|-------------|
| `id_dispo` | Identificador único del bloque de disponibilidad (ej. `D001`). |
| `id_tutor` | Tutor al que pertenece este horario (referencia a `TUTORES.id_tutor`). |
| `dia_semana` | Día de la semana del bloque (`Lunes`, `Martes`, `Miercoles`, `Jueves`, `Viernes`, `Sabado`, `Domingo`, sin tilde). |
| `hora_inicio` / `hora_fin` | Rango horario del bloque, en formato `HH:MM`. |
| `estado` | `Libre` u `Ocupado`. Se actualiza automáticamente al confirmar o cancelar una tutoría. |
| `fecha` | Próxima fecha calendario (`AAAA-MM-DD`) en la que cae ese bloque recurrente. |

Agregar captura.

![Disponibilidad](ASSETS/IMG/image4.png)

---

## Hoja TUTORIAS

Registra todas las tutorías creadas por el sistema.

| Campo | Descripción |
|--------|-------------|
| `id_tutoria` | Identificador único de la tutoría reservada. |
| `id_estudiante` | ID de Telegram del estudiante que la solicitó. |
| `id_tutor` | Tutor asignado. |
| `materia` | Materia de la asesoría. |
| `fecha` / `hora` | Fecha y hora acordadas. |
| `estado` | `RESERVADA` o `CANCELADA`. |

Agregar captura.

![Tutorias](ASSETS/IMG/image5.png)

---

# Estructura de los Workflows

Cada workflow sigue un patrón consistente: **Trigger → Obtener contexto (sesión) → Enrutar según el paso → Ejecutar lógica de negocio → Persistir cambios → Responder al usuario**.

| Workflow | Nodo disparador | Nodos clave | Nodos de salida |
|----------|-------------------|--------------|--------------------|
| TutorBot-01 | `Telegram Trigger` | `Extract Info`, `Get Session`, `Switch Pantalla Activa`, `Menu Choices` | `Send Welcome & Menu`, `Call WF02/WF03/WF04` |
| WF02 | `Execute Workflow Trigger` | `Switch Paso Actual`, `Find Available Tutor` (motor de asignación), `Switch Conf` | `Send Msg Materia/Fecha/Propuesta`, `Send Success Msg` |
| WF03 | `Execute Workflow Trigger` | `Obtener Reservas`, `Tiene Reservas?`, `Formatear Lista` | `Enviar Telegram` |
| WF04 | `Execute Workflow Trigger` | `Switch Paso Actual`, `Preparar Teclado` (lista numerada), `Buscar Slot Tutor` | `Confirmar Cancelacion` |

### Convenciones de diseño utilizadas en los nodos `Code`

- Las comparaciones de estado usan siempre el mismo *casing*: `Activo` / `Inactivo` (tutores) y `Libre` / `Ocupado` (disponibilidad), coincidiendo con los valores literales almacenados en Google Sheets.
- Los días de la semana se representan sin tildes (`Miercoles`, `Sabado`) para evitar errores de comparación por codificación de caracteres.
- Cuando un nodo de Google Sheets se ejecuta entre el disparador y un nodo que necesita datos del mensaje original (como el texto escrito por el usuario), ese dato se re-referencia explícitamente con `$('NombreDelNodo').item.json.campo` en lugar de `$json.campo`, ya que cada nodo de Google Sheets reemplaza el `$json` del ítem con los datos de la fila leída o actualizada.

---

# Flujo Principal (WF01)

El workflow principal (`TutorBot-01`) es el encargado de controlar toda la conversación entrante.

Responsabilidades:

- Recibir mensajes y pulsaciones de botones desde Telegram (`Telegram Trigger`, con soporte para `message` y `callback_query`).
- Normalizar la entrada del usuario en un formato común (`Extract Info`), sin importar si proviene de texto libre o de un botón en línea.
- Obtener la sesión del usuario (`Get Session`) y crear una sesión nueva si es la primera interacción (`Create Session`).
- Enrutar directamente hacia el sub-workflow correspondiente cuando el usuario ya se encuentra a mitad de un flujo (`Switch Pantalla Activa`), evitando reiniciar el wizard con cada mensaje.
- Mostrar el menú principal y validar la opción numérica seleccionada (`Menu Choices`) cuando el usuario está en el menú.
- Ejecutar el sub-workflow correspondiente (`Execute Workflow`: WF02, WF03 o WF04).

Agregar captura.

![WF01](ASSETS/IMG/image6.png)

---

# Workflow WF02 - Solicitar Tutoría

Este workflow administra todo el proceso de creación de una tutoría, mediante un wizard de tres pasos.

Funciones principales:

- Solicitar la materia (mediante botones con las materias disponibles, para evitar errores de tildes o de digitación).
- Solicitar la fecha deseada (formato `AAAA-MM-DD`).
- Ejecutar el **motor de asignación**: buscar, entre los tutores activos de esa materia, uno con disponibilidad libre ese día de la semana y sin conflicto de horario ya reservado.
- Si no hay match, informar dinámicamente al usuario qué otras fechas sí tienen cupo para esa materia.
- Confirmar la propuesta de tutoría con el estudiante (botones "Confirmar" / "Cancelar").
- Registrar la tutoría en `TUTORIAS` y actualizar `DISPONIBILIDAD` a `Ocupado`.

Agregar captura.

![WF02](ASSETS/IMG/image7.png)

---

# Workflow WF03 - Consultar Tutorías

Permite consultar todas las tutorías activas registradas para un estudiante.

Proceso:

- Obtener la sesión del usuario.
- Buscar en `TUTORIAS` las reservas asociadas a su `telegram_user`.
- Formatear la información en un mensaje legible.
- Enviar el resultado mediante Telegram (con botón de regreso al menú).
- Reiniciar la sesión del usuario a `menu`.

Agregar captura.

![WF03](ASSETS/IMG/image8.png)

---

# Workflow WF04 - Cancelar Tutoría

Permite cancelar tutorías previamente registradas.

Proceso:

- Obtener las tutorías `RESERVADA` del estudiante y presentarlas como una lista numerada por texto (el usuario responde con el número correspondiente).
- Resolver la selección del usuario contra los datos de la reserva, guardados en `datos_parciales` de la sesión al momento de construir la lista (evitando una nueva consulta a Sheets en este paso).
- Buscar el bloque de disponibilidad correspondiente a esa tutoría (`Buscar Slot Tutor`).
- Actualizar el estado de la tutoría a `CANCELADA` en `TUTORIAS`.
- Liberar el horario correspondiente en `DISPONIBILIDAD` (`estado = Libre`).
- Confirmar la cancelación al usuario y reiniciar la sesión.

Agregar captura.

![WF04](ASSETS/IMG/image9.png)

---

# Funcionamiento General

```text
Usuario
      │
      ▼
Telegram Bot
      │
      ▼
WF01
      │
      ├────────► WF02
      │
      ├────────► WF03
      │
      └────────► WF04
      │
      ▼
Google Sheets
```

Diagrama equivalente en Mermaid:

```mermaid
flowchart LR
    A[Usuario] --> B[Telegram Bot]
    B --> C[WF01 - Router]
    C --> D[WF02 - Solicitar]
    C --> E[WF03 - Consultar]
    C --> F[WF04 - Cancelar]
    D --> G[(Google Sheets)]
    E --> G
    F --> G
    G --> C
```

---

# Flujo Conversacional

Diagrama de secuencia del caso de uso "Solicitar Tutoría":

```mermaid
sequenceDiagram
    participant U as Usuario
    participant W1 as WF01
    participant W2 as WF02
    participant GS as Google Sheets

    U->>W1: /start
    W1->>GS: Get/Create Session
    W1-->>U: Menú principal
    U->>W1: "Solicitar Tutoría"
    W1->>GS: Set pantalla_actual = solicitar
    W1->>W2: Execute Workflow
    W2-->>U: "¿Qué materia necesitas?"
    U->>W2: Selecciona materia (botón)
    W2-->>U: "¿Qué fecha deseas?"
    U->>W2: "2026-07-16"
    W2->>GS: Leer TUTORES, DISPONIBILIDAD, TUTORIAS
    W2-->>U: Propuesta de tutor y horario
    U->>W2: "Confirmar Reserva"
    W2->>GS: Registrar TUTORIA + actualizar DISPONIBILIDAD
    W2-->>U: "¡Tutoría reservada con éxito!"
```

---

# Decisiones de Diseño

- **Google Sheets como base de datos**: se eligió por su simplicidad de configuración, su interfaz visual (útil para depuración manual durante el desarrollo) y por no requerir infraestructura adicional de servidor de base de datos, a costa de un menor rendimiento y de límites de cuota de la API de Google frente a una base de datos relacional dedicada.
- **Sesión persistida en lugar de estado en memoria**: dado que cada mensaje de Telegram dispara una ejecución de workflow completamente nueva e independiente en n8n, el estado de la conversación **no puede** vivir en variables de un solo workflow — debe persistirse externamente (en `SESSIONS`) y releerse en cada ejecución.
- **Enrutamiento directo por `pantalla_actual`**: en lugar de forzar a que todo mensaje pase primero por el menú principal, WF01 detecta si el usuario ya está a mitad de un wizard y lo enruta directamente al sub-workflow correspondiente, preservando el paso donde se quedó.
- **Selección por botones en vez de texto libre**: para minimizar errores de usuario (tildes, mayúsculas, sinónimos), los pasos con un conjunto cerrado de opciones (materia, confirmación, menú) usan *inline keyboards* de Telegram, que devuelven un `callback_data` exacto y predecible.
- **Lista de cancelación por texto numerado, no por botones dinámicos**: dado que la cantidad de tutorías cancelables por usuario es variable, se optó por generar una lista de texto numerada en tiempo de ejecución en lugar de construir un teclado dinámico, evitando así incompatibilidades detectadas entre expresiones dinámicas y el campo de teclado en línea de la versión de n8n utilizada.
- **Referencias explícitas a nodos (`$('NodoX').item.json`) en lugar de `$json`**: siempre que un nodo de Google Sheets se ejecuta entre el disparador del sub-workflow y un nodo que necesita el texto original del usuario, ese dato se referencia explícitamente por nombre de nodo, ya que el nodo de Google Sheets sobrescribe `$json` con los datos de la fila leída o escrita.

---

# Funcionalidades Implementadas

- Gestión de sesiones por usuario, con persistencia entre mensajes.
- Solicitud de tutorías guiada paso a paso (wizard de materia → fecha → confirmación).
- Motor de asignación automática de tutor según materia, día de la semana y disponibilidad libre.
- Sugerencia dinámica de fechas alternativas cuando no hay match para la fecha solicitada.
- Consulta de tutorías registradas por el estudiante.
- Cancelación de tutorías, con liberación automática del horario correspondiente.
- Comunicación bidireccional mediante Telegram, con botones interactivos.
- Persistencia de datos en Google Sheets.
- Automatización completa mediante n8n, sin intervención manual.

---

# Evidencias de Funcionamiento

Agregar capturas.

## Inicio del bot

![Inicio](ASSETS/IMG/image11.png)

---

## Menú principal

![Menu](ASSETS/IMG/image12.png)

---

## Solicitud de tutoría

![Solicitar](ASSETS/IMG/image13.png)

---

## Consulta de tutorías

![Consultar](ASSETS/IMG/image14.png)

---

## Cancelación de tutorías

![Cancelar](ASSETS/IMG/image15.png)

---

# Resolución de Problemas (Troubleshooting)

| Problema | Causa probable | Solución |
|----------|------------------|----------|
| El bot no responde a ningún mensaje | El workflow principal no está activo, o el `WEBHOOK_URL` de n8n no apunta a la URL pública vigente de ngrok | Verifica que TutorBot-01 esté activo; si reiniciaste ngrok, la URL cambió — reinicia n8n con la nueva `WEBHOOK_URL` y reactiva el workflow |
| Al activar TutorBot-01 aparece "Cannot publish workflow... not published" | n8n exige que los sub-workflows referenciados por `Execute Workflow` estén activos antes que el workflow que los llama | Activa primero WF02, WF03 y WF04, y luego TutorBot-01 |
| El bot responde con el menú aunque el usuario esté a mitad de un flujo | El campo `text` del mensaje se perdió entre el disparador y el nodo que lo necesita, por pasar a través de un nodo de Google Sheets que sobrescribió `$json` | Reintroducir el dato con un nodo `Code` justo después del nodo de Google Sheets, combinando la fila de sesión con el `text` original del disparador |
| Un `Switch` nunca enruta al camino esperado | Alguna regla del `Switch` quedó sin `value2` definido (comparación contra un valor vacío) | Revisar que cada regla tenga explícito el valor exacto contra el que debe comparar (ej. `"1"`, `"confirmar_reserva"`) |
| Un mensaje de Telegram falla con `can't parse entities` | El campo de texto tiene un `parse_mode` (Markdown/HTML) activo y contiene caracteres especiales sin escapar | Construir el texto final dentro de un nodo `Code` (texto plano) y solo referenciarlo en el nodo de Telegram, o escapar los caracteres especiales del modo de parseo elegido |
| Un mensaje de Telegram llega con las llaves `{{ }}` literales sin evaluar | Al campo de texto del nodo le falta el prefijo `=` que indica a n8n que debe evaluarlo como expresión | Anteponer `=` al valor del campo, por ejemplo `={{ $json.campo }}` |
| Un nodo de Google Sheets falla con `Could not get parameter "sheetName"` | Configuración incompleta del selector de hoja (falta `cachedResultUrl`), uso de una operación no soportada (ej. `getAll` en vez de `lookup`), o inestabilidad puntual del proceso de n8n bajo pruebas intensivas | Verificar que el nodo use `operation: lookup` con al menos un filtro, o que se omita `operation` para lectura completa; si persiste sin causa aparente, reiniciar el proceso de n8n |
| El motor de asignación nunca encuentra tutor disponible | No hay filas en `DISPONIBILIDAD` con `estado = Libre` para ese `dia_semana`, o no hay tutores `Activo` para esa materia | Verificar los datos de `TUTORES` y `DISPONIBILIDAD`; recordar que la comparación de estado es sensible a mayúsculas (`Activo`, `Libre`) |
| Los botones de un mensaje no aparecen en Telegram | El campo `inlineKeyboard` del nodo de Telegram quedó sin conectar a los datos generados por el nodo `Code` que construye el teclado | Referenciar explícitamente el nodo generador, ej. `={{ $('Preparar Teclado').item.json.keyboard.rows }}` en el subcampo `rows` |

---

# Conclusiones

- Se logró automatizar el proceso de asesorías académicas de principio a fin, desde la solicitud hasta la cancelación, sin intervención manual.
- Se implementó una arquitectura modular mediante múltiples workflows independientes, cada uno con una responsabilidad única.
- La integración entre Telegram, Google Sheets y n8n permitió construir un sistema completamente funcional sin necesidad de infraestructura de backend tradicional.
- El uso de una máquina de estados persistida en Google Sheets resultó clave para sostener conversaciones de varios turnos a pesar de que cada mensaje dispara una ejecución de workflow independiente.
- El proyecto facilita la gestión de tutorías y mejora la experiencia del usuario final frente a la coordinación manual tradicional.

---

# Posibles Mejoras

- Migrar la persistencia de datos de Google Sheets a una base de datos SQL (PostgreSQL / MySQL) para mayor rendimiento, integridad referencial y concurrencia.
- Construir un panel administrativo web para que la coordinación académica gestione tutores, horarios y reportes sin editar directamente el spreadsheet.
- Enviar notificaciones automáticas y recordatorios de la tutoría próxima mediante Telegram (workflow programado con `Schedule Trigger`).
- Integrar con Google Calendar para reflejar automáticamente las tutorías confirmadas en el calendario del tutor y del estudiante.
- Implementar autenticación/registro de estudiantes (vincular su `telegram_user` con un correo institucional).
- Agregar reportes automáticos de actividad para la coordinación académica (tutorías por materia, tasa de cancelación, tutores más solicitados).
- Sustituir el túnel de ngrok por un dominio propio con HTTPS para un despliegue de producción estable.
- Añadir pruebas automatizadas (unitarias sobre los nodos `Code`, y de extremo a extremo sobre los workflows) para prevenir regresiones al modificar la lógica.

---

# Referencias y Recursos

- [Documentación oficial de n8n](https://docs.n8n.io/)
- [Telegram Bot API](https://core.telegram.org/bots/api)
- [Google Sheets API](https://developers.google.com/sheets/api)
- [Ngrok Documentation](https://ngrok.com/docs)
- [BotFather - Creación de bots de Telegram](https://t.me/BotFather)
