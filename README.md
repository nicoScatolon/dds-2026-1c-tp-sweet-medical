# Sweet Medical — TP Desarrollo de Software (DDS 2026 - 1C)

Aplicación web full-stack de gestión de turnos médicos desarrollada para el Trabajo Práctico Integrador de **Desarrollo de Software (DDS)** de la carrera **Ingeniería en Sistemas de Información** de la **UTN FRBA**.

**Sweet Medical** permite a profesionales de la salud administrar disponibilidades horarias, sedes y servicios (especialidades y prácticas), y a los pacientes consultar la cartilla según su obra social y plan —calculando cobertura (`TOTAL`, `PARCIAL`, `NO_CUBIERTA`) y costo estimado—, reservar y gestionar turnos (cambios de fecha, cancelaciones, historial y realización) y recibir notificaciones ante eventos del ciclo de vida de un turno o recordatorios previos.

El repositorio está organizado como un **monorepo** con **`npm workspaces`** que integra un backend en **Node.js / Express / MongoDB (Mongoose)** y un frontend en **React**.

---

## 👥 Integrantes

* **Mateo Brancato** — [@MateooSB](https://github.com/MateooSB)
* **Lucía Cosenza** — [@luciacosenza](https://github.com/luciacosenza)
* **Franco Ibañez** — [@franmaxi](https://github.com/franmaxi)
* **Nicolás Lazzaro** — [@nicolaslazzaro](https://github.com/nicolaslazzaro)
* **Gonzalo Pinto Irigoyen** — [@GonzaloPintoIrigoyen](https://github.com/GonzaloPintoIrigoyen)
* **Nicolás Scatolon** — [@nicoScatolon](https://github.com/nicoScatolon)

---

## 📘 Links de Interés

[![PDF](https://img.shields.io/badge/Enunciado-PDF-red)](Enunciado.pdf)

[![PDF](https://img.shields.io/badge/Evaluación%20Final-PDF-blue)](Evaluación%20final.pdf)

---

## 🔍 Análisis Técnico (Backend y Frontend)

### Backend (`packages/backend`)

API REST construida con **Node.js**, **Express** y **MongoDB (Mongoose)**, organizada en capas y módulos:

* **Punto de entrada y configuración (`index.js`, `app.js`, `config/`):** Carga variables de entorno (`dotenv`), configura CORS (`cors`), inicializa la aplicación Express y gestiona la conexión a MongoDB (`mongoose`).
* **Ruteo y controladores (`routes/`, `controllers/`):** Exponen los endpoints REST (incluyendo el health check `/health`, gestión de turnos, disponibilidades, servicios, búsqueda de turnos y notificaciones) y manejan las peticiones y respuestas HTTP.
* **Dominio, servicios y repositorios (`domain/`, `services/`, `repositories/`):** Implementan el modelo de objetos (`Turno`, `Medico`, `Paciente`, `Usuario`, `Plan`, `ObraSocial`, `Sede`, `DisponibilidadHoraria`, `Especialidad`, `Practica`, `CoberturaEspecialidad`, `CoberturaPractica`, `CambioEstadoTurno`, `Notificacion`, `FactoryNotificacion`, `Agenda` y enums como `EstadoTurno`, `NivelCobertura` y `DiaSemana`), las reglas de negocio y la persistencia en MongoDB.
* **Validaciones y esquemas (`schemas/`, `validations/`):** Validan datos de entrada, parámetros y payloads antes de ejecutar la lógica de negocio.
* **Pruebas (`test/`, `test-query.js`, `test-query-types.js`):** Suite de pruebas unitarias (con **Jest** en servicios y dominio), pruebas de integración en controladores y scripts de verificación de consultas.

### Frontend (`packages/frontend`)

Aplicación web en **React** orientada a la experiencia de pacientes y profesionales de la salud:

* **Búsqueda y visualización de servicios / turnos:** Permite filtrar turnos disponibles por profesional, especialidad, práctica, sede y rango de fechas, ordenarlos por costo o fecha y paginar resultados, mostrando cobertura (`TOTAL`, `PARCIAL`, `NO_CUBIERTA`) y monto estimado según la obra social y plan del paciente.
* **Preselección de turnos (estado en frontend):** Módulo tipo carrito para preseleccionar uno o más turnos disponibles, revisar el resumen y quitar elementos sin persistencia en backend hasta confirmar la reserva.
* **Gestión de turnos y notificaciones:** Flujos de reserva, consulta de historial, reprogramación (solicitud/propuesta de cambio de fecha), cancelación con motivo y visualización/marcado de notificaciones leídas y no leídas.
* **Criterios de UI y calidad:** Diseño responsivo, navegación intuitiva, feedback visual/loaders, accesibilidad y pruebas E2E (`Cypress` u otra herramienta configurada).

---

## 🛠️ Utilidades y Módulos del Sistema

| Módulo / Utilidad | Ubicación | Descripción / Propósito |
| :--- | :--- | :--- |
| **Configuración y DB** | `packages/backend/config/` | Configuración del entorno, variables y conexión a MongoDB mediante Mongoose. |
| **Middlewares** | `packages/backend/middlewares/` | Interceptores HTTP para CORS, autenticación/JWT, validación, manejo de errores y control de acceso. |
| **Manejo de errores** | `packages/backend/errors/` | Clases y helpers de errores personalizados para estandarizar respuestas HTTP y errores de dominio. |
| **Internacionalización (`i18n`)** | `packages/backend/i18n/` | Centralización de mensajes y textos del backend. |
| **Tareas programadas (`crons`)** | `packages/backend/crons/` | Procesos periódicos en segundo plano, como la generación asincrónica/batch de turnos disponibles según disponibilidades horarias y recordatorios previos a turnos. |
| **Documentación API (`Swagger`)** | `packages/backend/swagger.js`, `packages/backend/swagger/` | Especificación y documentación interactiva de los endpoints REST del backend. |
| **Validaciones y esquemas** | `packages/backend/validations/`, `packages/backend/schemas/` | Reglas de validación de solicitudes y esquemas de datos. |
| **Scripts y tests de backend** | `packages/backend/test/`, `test-query.js`, `test-query-types.js` | Pruebas unitarias, de integración y scripts de consulta/tipado. |
| **Utilidades del Frontend** | `packages/frontend/` | Cliente HTTP (`Axios`), manejo de estado de preselección de turnos, formateo de fechas/montos y componentes de UI. |

---

## 📸 Capturas de Pantalla (Screenshots)

1. **Registro / creación de cuenta (`signup.png`)**
   > Formulario para crear cuenta seleccionando el tipo de usuario (**Soy paciente** o **Soy médico**), con campos como nombre completo, DNI, usuario, contraseña, obra social y plan, además del acceso para quienes ya tienen cuenta (*Ingresá*).

   ![Registro de cuenta para pacientes y médicos](img/signup.png)

2. **Pantalla principal (`index.jpg`)**
   > Landing page con acceso rápido a buscar turnos o ver turnos, métricas generales (especialidades, médicos disponibles, sedes), buscador/catálogo de especialidades y carrusel de médicos especialistas.

   ![Pantalla principal de Sweet Medical](img/index.png)

3. **Búsqueda de turnos (`search.png`)**
   > Vista para filtrar turnos disponibles por *Especialidad*, *Práctica*, *Médico*, *Sede*, rango de fechas (*Fecha desde* / *Fecha hasta*) y criterio de ordenamiento, con listado de slots disponibles, botón *Reservar* y paginación.

   ![Búsqueda de turnos disponibles](img/search.png)

4. **Panel médico — Mi agenda (`medical-panel.png`)**
   > Gestión de turnos del profesional con navegación a *Disponibilidades*, *Mis servicios* y *Mis sedes*, pestañas de estado (*Por confirmar*, *Próximos*, *Histórico*, *Todos*) y acciones directas como *Confirmar* o *Rechazar* turnos reservados.

   ![Panel médico y agenda de turnos](img/medical-panel.png)

5. **Centro de notificaciones (`notification.png`)**
   > Panel desplegable desde el ícono de campana con notificaciones de turnos confirmados, marcas de lectura (*Marcar leída* / *Marcar todas como leídas*) y acceso a *Ver notificaciones*.

   ![Centro de notificaciones](img/notification.png)

6. **Panel de administración (`admin-panel.png`)**
   > Panel administrativo con métricas rápidas (*Sedes*, *Prácticas genéricas*, *Especialidades genéricas*, *Obras sociales*, *Planes*) y tabla de gestión de *Prácticas genéricas* (nombre, código, emoji, botón *+ Nuevo* y *Editar*).

   ![Panel de administración de Sweet Medical](img/admin-panel.png)

---

## 🚀 Inicio Rápido

Seguí estos pasos para poner en marcha el proyecto en local:

### 1. Instalación de Dependencias

Desde la raíz del monorepo (o desde `packages/`), ejecutá:

```bash
npm install
```

Esto instalará las dependencias del workspace.

### 2. Configuración de Variables de Entorno

Las variables de entorno se configuran **por separado** para el backend y para el frontend. A continuación se muestra un **ejemplo** de cada archivo `.env` (podés basarte en los `.env.example` si están presentes en cada paquete):

#### Backend (`packages/backend/.env`)

```env
# Ejemplo de configuración
SERVER_PORT=8080
ALLOWED_ORIGINS=http://localhost:3000
MONGODB_URI=tu_uri_de_mongodb
MONGODB_NAME=sweet-medical
DIAS_ANTELACION_TURNO=28
HORAS_MINIMAS_CANCELAR=1
JWT_SECRET_KEY=tu_clave_secreta_jwt
TOKEN_HEADER_KEY=Authorization
JWT_EXPIRATION=10m
SALT_ROUNDS=10
```

* **`SERVER_PORT`**: Puerto en el que corre el servidor backend (ej. `8080`).
* **`ALLOWED_ORIGINS`**: Orígenes permitidos para CORS (ej. `http://localhost:3000` en desarrollo; agregar la URL del frontend en producción).
* **`MONGODB_URI` y `MONGODB_NAME`**: Cadena de conexión a tu instancia de MongoDB y nombre de la base de datos (ej. `sweet-medical`).
* **`DIAS_ANTELACION_TURNO` y `HORAS_MINIMAS_CANCELAR`**: Reglas de negocio configurables para anticipación de turnos y cancelaciones (ej. `28` días y `1` hora).
* **`JWT_SECRET_KEY`, `TOKEN_HEADER_KEY`, `JWT_EXPIRATION` y `SALT_ROUNDS`**: Configuración de autenticación con JWT y hashing de contraseñas.

#### Frontend (`packages/frontend/.env`)

```env
# Ejemplo de configuración
REACT_APP_API_URL=http://localhost:8080
```

* **`REACT_APP_API_URL`**: URL base del backend que consumirá la aplicación React (ej. `http://localhost:8080`).

### 3. Ejecución de la Aplicación

Entrá a la carpeta del paquete correspondiente y ejecutá `npm run start` o `npm run dev` según corresponda:

#### Backend

Entrá a `packages/backend`:

```bash
cd packages/backend
npm run start
```

Para desarrollo con reinicio automático:

```bash
npm run dev
```

#### Frontend

Entrá a `packages/frontend`:

```bash
cd packages/frontend
npm run start
```
