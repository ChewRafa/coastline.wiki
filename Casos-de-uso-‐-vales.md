# Casos de Uso — Vales de Gasolina

Documento de referencia de los casos de uso soportados por el proyecto por rol de usuario. Cubre el flujo completo: solicitudes (peticiones), vehículos, cargas de gasolina, programaciones de carga, presupuestos/financiamientos, dashboard, reportes y notificaciones.

> Fuente del análisis: backend `apps/vales_gasolina_almacen` (`api/views/`, `policies/`, `use_cases/`), `apps/notificaciones`, `apps/accounts` y frontend `frontend/src` (`router/`, `views/`, `services/`).

---

## 1. Actores

El sistema define 4 roles (grupos de Django `auth.Group`). La autenticación es OAuth2 contra un IdP externo (token Bearer, introspección en `core/middleware/oauth.py`).

| Actor | Grupo | Alcance |
|---|---|---|
| **Administrativo** | `Administrativo` | Control total: catálogos, peticiones, autorización, cargas, programaciones, presupuestos, reportes y dashboard. |
| **Operador** | `Operador` | Operación diaria de su unidad administrativa: solicitudes, cargas y programaciones de carga. |
| **Solicitante** | `Solicitante` | Crea y gestiona únicamente sus propias solicitudes. |
| **Validador** | `Validador` | Revisa y valida/rechaza las solicitudes en etapa de revisión. |

```mermaid
flowchart LR
    subgraph Roles
        A[Administrativo]
        O[Operador]
        S[Solicitante]
        V[Validador]
    end

    subgraph Domain
        PET[Solicitudes / Peticiones]
        VEH[Vehículos]
        CARG[Cargas de gasolina]
        PROG[Programaciones de carga]
        PRES[Presupuestos / Financiamientos]
        REP[Reportes Ramo28 · 5ALMILLAR]
        DASH[Dashboard]
        NOTIF[Notificaciones]
    end

    A --> VEH
    A --> PET
    A --> CARG
    A --> PROG
    A --> PRES
    A --> REP
    A --> DASH
    O --> PET
    O --> CARG
    O --> PROG
    O --> DASH
    O --> NOTIF
    S --> PET
    V --> PET
    PET -.notifica.-> NOTIF
```

---

## 2. Casos de uso transversales

Aplican a todos los roles autenticados.

### 2.1 Autenticación OAuth2
- **Actor:** Todos.
- **Flujo:** El frontend redirige al IdP externo (flujo `code`), recibe el token en `/auth/callback` y lo guarda en el store Pinia (`stores/auth.js`). Cada llamada API viaja con `Authorization: Bearer <token>`; `services/api.js` refresca automáticamente en `401`.
- **Resultado:** Sesión iniciada; el guard del router (`router/index.js`) redirige según rol y permisos (`meta.permisos` / `meta.tipoUsuario`).

### 2.2 Notificaciones
- **Backend:** `apps/notificaciones` — modelo `Notificacion`, websocket `ws/notificaciones/` (token vía `?token=`, cookie `access_token` o Bearer) y endpoint `PUT /notificaciones/{uuid}/` para marcar como leída.
- **Eventos generados:** petición creada, petición actualizada (administración), cargas agendadas, carga actualizada.
- **Frontend:** `views/operador/NotificacionesView.vue` y `services/websocketService.js` (recepción en tiempo real).

```mermaid
sequenceDiagram
    participant Backend
    participant Redis
    participant WS as WebSocket (frontend)
    Backend->>Redis: Publica evento (petición creada / carga agendada / etc.)
    WS->>Redis: Suscripción al canal del usuario
    Redis-->>WS: Evento
    WS-->>Usuario: Muestra notificación en tiempo real
    Usuario->>Backend: PUT /notificaciones/{uuid}/ (marcar leída)
```

### 2.3 Dashboard
Endpoints `GET /almacen/dashboard/` (vista `operador/DashboardView.vue`):

| Caso de uso | Endpoint | Descripción |
|---|---|---|
| Consumo mensual | `consumo-mensual/` | Monto gastado por cargas a lo largo del tiempo. |
| Comparación de gastos | `comparacion-gastos/` | Monto gastado por cada unidad administrativa en el año. |
| Consumo por vale | `consumo-por-vale/` | Monto gastado por tipo de vale / financiamiento. |

- **Actor:** Administrativo y Operador (policy `can_consultar_consumo_mensual`).
- **Policía:** `policies/dashboard.py`; lógica en `selectors.py` (`get_consumo_mensual`, `get_consumo_anual_por_unidad`, `get_porcentaje_financiamiento`).

### 2.4 Autocompletados
`GET /almacen/autocompletar/` — usados por los formularios (composable `useAutocompletar`):

- `vehiculos/` — búsqueda de vehículos.
- `tipo-financiamiento/` — tipos de financiamiento.
- `unidad-administrativa/` — unidades administrativas.
- `usuarios/` — usuarios.

### 2.5 Generación de reportes (administrativo y operador)
`GET /almacen/administracion/reportes/` (`ReportGenerationView`) — vista `operador/ReportesView.vue`.

| Reporte | Formatos | Fuente |
|---|---|---|
| **Ramo 28** | Excel (.xlsx) y PDF | `get_ramo28_report_data` |
| **5 al millar** | Excel (.xlsx) y PDF | `get_5almillar_report_data` |

Parámetros: rango de fechas, unidad administrativa y vehículo. Generadores en `report_generators.py`.

---

## 3. Rol: Administrativo

### 3.1 Gestión de vehículos
- **Endpoint:** `GET|POST /almacen/administracion/vehiculos/`, `GET|PUT /almacen/administracion/vehiculos/{uuid}/` (`VehiculoListaView` / `VehiculoDetalleView`).
- **Vista:** `admin/VehiculosView.vue` · **Servicio:** `vehicleService.js`.
- **Policía:** `policies/vehiculo.py`.
- **Casos de uso:**
  - **Registrar vehículo** — alta con placa (única), marca, modelo, número de serie (único), responsable, unidad administrativa, tipo de financiamiento, tipo de gasolina, kilometraje, rendimiento, tipo de vehículo y capacidad de tanque.
  - **Consultar lista y detalle de vehículos** — listado paginado y detalle por UUID.
  - **Actualizar vehículo** — edición de datos; solo vehículos activos (`estado = ACTIVO`).

### 3.2 Solicitudes / Peticiones
- **Endpoints:** `GET|POST /almacen/administracion/peticiones/`, `GET|PUT|DELETE /almacen/administracion/peticiones/{uuid}/` y `POST /almacen/administracion/peticiones/{uuid}/autorizar/` (`PeticionAdminListaView`, `PeticionAdminDetalleView`, `PeticionAdminAutorizarView`).
- **Vistas:** `admin/SolicitudesAdminView.vue`, `admin/SolicitudDetalleAdminView.vue` · **Servicio:** `solicitudService.js`.
- **Use cases backend:** `crear_peticion.py`, `actualizar_peticion.py`, `eliminar_peticion.py`, `autorizar_peticion.py`, `guardar_splits_peticion.py`.
- **Policía:** `policies/peticion.py` (`..._like_admin`).

#### Casos de uso

| Caso de uso | Descripción |
|---|---|
| **Crear solicitud** | Registra petición (motivo, tipo `PROGRAMADA`/`EXT`, modalidad `LITROS`/`MONTO`, memorandum, archivo y vehículos con valor y fuente de recurso). Genera folio `{unidad}-PROG/EXT-{año}-{n}`. Emite notificación. |
| **Consultar solicitudes** | Lista paginada con filtros (estado, rango de fechas, unidad, etc.) y detalle por UUID. |
| **Actualizar solicitud** | Edita datos y vehículos de una petición activa. Si pasa a `APROBADA`, descuenta presupuesto (`aprobar_peticion_con_presupuesto`). |
| **Eliminar solicitud** | Baja lógica (`is_active=False`); solo peticiones activas. Vista: solo desde estado `GUARDADA` (`canDelete()`). |
| **Autorizar solicitud con splits** | Distribuye el monto de cada vehículo entre una o varias fuentes de recurso y aprueba la petición (`autorizar_peticion_con_splits`). Descuenta cada split de su presupuesto y registra `PresupuestoMovimiento`. |

#### Flujo de autorización con splits

```mermaid
sequenceDiagram
    actor Admin as Administrativo
    participant UI as SolicitudDetalleAdminView
    participant SVC as autorizar_peticion_con_splits
    participant SPLIT as guardar_splits_peticion
    participant BUD as aprobar_peticion_con_presupuesto

    Admin->>UI: Asigna montos por vehículo × fuente (splits)
    Admin->>UI: Clic "Autorizar solicitud"
    UI->>SVC: POST /peticiones/{uuid}/autorizar/ (vehículos + financiamientos)
    SVC->>SPLIT: Persiste FinanciamientoAsignacionVehiculo por split
    SVC->>BUD: Simula disponibilidad por bucket de presupuesto
    BUD-->>SVC: ¿ok? (faltante si excede saldos)
    alt Saldo suficiente
        SVC->>SVC: Estado → APROBADA (descuenta saldos + movimientos)
        SVC-->>UI: 200 OK
        UI-->>Admin: Diálogo "Solicitud autorizada" + rango de vales
    else Saldo insuficiente
        SVC-->>UI: 400 (faltante)
        UI-->>Admin: Mensaje de error
    end
```

Reglas de la simulación (`services/presupuesto.py`):
- Cada asignación activa es un *bucket* independiente de capacidad.
- Los vehículos con splits se descuentan de su bucket exacto.
- Los vehículos sin split usan su fuente individualizada o se distribuyen por prioridad sobre el pool.
- Si el faltante es `> 0`, no se autoriza.

#### Transiciones de estado desde el detalle (vista compartida)

La vista `admin/SolicitudDetalleAdminView.vue` es **compartida** por Administrativo, Operador y Validador (ruta `solicitudes-admin/:uuid`, permisos `ADMIN + VALIDADOR + OPERADOR`). El botón principal cambia según el rol:

| Rol | Botón | Acción | Estado resultante |
|---|---|---|---|
| Administrativo | Autorizar solicitud | `POST .../autorizar/` (splits) | `APROBADA` |
| Operador | Enviar a validar | `PUT .../operador/peticiones/{uuid}/` con `estado: EN REVISION` | `EN REVISION` |
| Validador | Enviar a validación | `PUT .../validador/peticiones/{uuid}/` con `estado: VALIDADA` | `VALIDADA` |

**Rechazar solicitud** también está disponible para los 3 roles, siempre requiriendo motivo (`razon_rechazo` vía `RechazoModal`), y con distintos estados permitidos:

```mermaid
flowchart TD
    R[Vista compartida: SolicitudDetalleAdminView<br/>Boton rechazar] --> Q{¿Rol?}
    Q -->|Administrativo| A1[Estados: ENVIADA · PENDIENTE · EN REVISION · VALIDADA]
    Q -->|Operador| O1[Estados: ENVIADA · GUARDADA]
    Q -->|Validador| V1[Estados: ENVIADA · PENDIENTE · EN REVISION]
    A1 --> A2["PUT /administracion/peticiones/{uuid}/<br/>estado = RECHAZADA + razon_rechazo"]
    O1 --> O2["PUT /operador/peticiones/{uuid}/<br/>estado = RECHAZADA + razon_rechazo"]
    V1 --> V2["PUT /validador/peticiones/{uuid}/<br/>estado = RECHAZADA + razon_rechazo"]
    A2 --> FIN[Petición en RECHAZADA · notificación de administración]
    O2 --> FIN
    V2 --> FIN
```

> Nota: el botón de rechazo se oculta cuando la solicitud ya está en `RECHAZADA` o `APROBADA` (`v-if` en línea 494 del componente).

### 3.3 Cargas de gasolina
- **Endpoints:** `GET|POST /almacen/administracion/cargas/`, `GET|PUT /almacen/administracion/cargas/{uuid}/` (`CargaAdminListaView` / `CargaAdminDetalleView`).
- **Vista:** `admin/ValesView.vue` · **Servicio:** `cargasService.js`.
- **Use cases backend:** `crear_carga.py`, `actualizar_carga.py`.
- **Policía:** `policies/carga.py`.

**Casos de uso:**
- **Registrar carga** — para cada vehículo de una petición crea una `CargaGasolina` (fecha, litros, precio/litro, monto, kilometraje, folios inicial/final, número de vales y foto de ticket); la petición pasa a `PROGRAMADA`.
- **Consultar cargas** — lista paginada y detalle.
- **Actualizar carga** — edición de la carga (incluye subir/actualizar la foto del ticket).
- **Estados de carga:** `PENDIENTE` → `REALIZADA` / `CANCELADA`.

### 3.4 Programaciones de carga
- **Endpoints:** `GET|POST /almacen/administracion/programaciones-carga/`, `GET|PUT|DELETE /almacen/administracion/programaciones-carga/{uuid}/` (`ProgramacionCargaAdminListaView` / `ProgramacionCargaAdminDetalleView`).
- **Vista:** `operador/ProgramacionView.vue` · **Servicio:** `programacionService.js`.
- **Use cases backend:** `crear_programacion_carga.py`, `actualizar_programacion_carga.py`, `eliminar_programacion_carga.py`.
- **Policía:** `policies/programacion_carga.py`.

**Casos de uso:**
- **Crear programación** — genera folio `CP-{unidad}-...`, registra fecha/hora de carga, gasolinera, observaciones, totales y **vincula peticiones aprobadas** (`vincular_peticiones`).
- **Consultar** — lista y detalle.
- **Actualizar** — edita datos y re-vincula peticiones (valida que no pertenezcan a otra programación en estado distinto de `GUARDADA`).
- **Eliminar** — baja lógica.
- **Estados:** `GUARDADA` → `PROGRAMADA` / `RECHAZADA`.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> GUARDADA
    GUARDADA --> PROGRAMADA
    GUARDADA --> RECHAZADA
    PROGRAMADA --> [*]
    RECHAZADA --> [*]
```

### 3.5 Presupuestos y financiamiento
- **Endpoints:** bajo `/almacen/administracion/`:
  - `presupuestos/` — `GET|POST` (lista) y `GET|PUT` (detalle).
  - `asignaciones-presupuesto/` — `GET` (lista) y `GET` (detalle).
  - `grupos-unidad/` — `GET` (lista) y `GET` (detalle).
  - `simular-disponibilidad/` — `POST`.
- **Vista:** `admin/PresupuestosView.vue` · **Servicio:** `solicitudService.js` / `dashboardService.js`.
- **Policía:** `policies/presupuesto.py`.
- **Modelos:** `Presupuesto`, `PresupuestoAsignacion`, `GrupoUnidadAdministrativa`, `PresupuestoMovimiento`.

**Casos de uso:**

| Caso de uso | Descripción |
|---|---|
| **Gestionar presupuestos** | CRUD de presupuestos (nombre, clave única, tipo `GLOBAL`/`GRUPO`/`UNIDAD`, fuente `SEMADES`/`5_AL_MILLAR`/`ESTATAL`/`FEDERAL`/`RAMO_28`/`OTRO`, año, montos y precio por litro). |
| **Gestionar asignaciones** | Consultar asignaciones de presupuesto por unidad y grupo (montos asignado/consumido/disponible y prioridad). |
| **Gestionar grupos de unidades** | Consultar grupos de unidades administrativas. |
| **Simular disponibilidad** | `simular_disponibilidad_peticion` — proyecta si los presupuestos cubren una solicitud; detalle de uso por presupuesto y faltante. |

**Fuentes de recurso soportadas (financiamientos múltiples):** un mismo folio de solicitud puede combinar varias fuentes (p. ej. SEMADES global + 5 al millar + RAMO 28). La lista de financiamientos aplicables a una unidad consolida asignaciones directas, vía grupo y globales.

### 3.6 Dashboard
Consulta los 3 indicadores de la sección 2.3, con filtros por año y unidad administrativa.

### 3.7 Reportes administrativos (Django admin)
`core/urls.py` inyecta vistas personalizadas (Ramo28 y 5ALMILLAR) en el admin de Django (hook de `admin.site.get_urls`), para generar los mismos reportes desde el panel de administración.

---

## 4. Rol: Operador

### 4.1 Solicitudes de su unidad administrativa
- **Endpoints:** `GET|POST /almacen/operador/peticiones/`, `GET|PUT|DELETE /almacen/operador/peticiones/{uuid}/` (`PeticionOperadorListaView` / `PeticionOperadorDetalleView`).
- **Use cases backend:** `crear_peticion.py`, `actualizar_peticion.py`, `eliminar_peticion.py`.
- **Policía:** `policies/peticion.py` (`..._like_operador`).

**Casos de uso:**

| Caso de uso | Descripción |
|---|---|
| **Crear solicitud** | Permiso `agregar_peticion_operador`; crea petición para su unidad. Emite notificación. |
| **Consultar solicitudes** | Lista y detalle. El operador ve todas las peticiones de su unidad administrativa; si no es del grupo Operador (p. ej. Solicitante), solo las propias (`can_consultar_peticion_like_operador`). |
| **Actualizar solicitud** | Solo peticiones de su unidad y en estado editable (no `EN REVISION`, `APROBADA`, `PROGRAMADA`, `POR COMPROBAR`, `REGULARIZADA`, `RECHAZADA`). |
| **Eliminar solicitud** | Solo peticiones propias (`creador_peticion == usuario`). |
| **Enviar a validación** | Botón principal en la vista compartida: `PUT` con `estado: EN REVISION` (desde `ENVIADA`/`GUARDADA`). |
| **Rechazar solicitud** | Vista compartida: `PUT` con `estado: RECHAZADA` + motivo, desde `ENVIADA`/`GUARDADA`. |

### 4.2 Cargas de gasolina
- **Endpoints:** `GET|POST /almacen/operador/cargas/`, `GET|PUT /almacen/operador/cargas/{uuid}/` (`CargaOperadorListaView` / `CargaOperadorDetalleView`).
- **Servicio:** `cargasService.js`.
- **Policía:** `policies/carga.py`.

**Casos de uso:**
- **Registrar carga** — igual que administrativo, para la petición seleccionada; petición → `PROGRAMADA`.
- **Consultar cargas** — lista y detalle de su unidad.
- **Actualizar carga** — edición + carga de la **foto del ticket** (multipart en `services/cargasService.js`).

### 4.3 Programaciones de carga
- **Endpoints:** `GET|POST /almacen/operador/programaciones-carga/`, `GET|PUT|DELETE /almacen/operador/programaciones-carga/{uuid}/`.
- **Vista:** `operador/ProgramacionView.vue`.
- **Casos de uso:** crear, consultar, actualizar y eliminar programaciones de su unidad, con vinculación de peticiones aprobadas.

### 4.4 Dashboard, reportes y notificaciones
- Dashboard (2.3), Reportes Ramo28 / 5 al millar (2.5) y Notificaciones (2.2). Vistas `operador/DashboardView.vue`, `ReportesView.vue`, `NotificacionesView.vue`.

---

## 5. Rol: Solicitante

### 5.1 Solicitudes propias
- **Endpoints:** usa los mismos endpoints del operador (`/almacen/operador/peticiones/`) — los permisos `..._solicitante` (`agregar_peticion_solicitante`, `actualizar_peticion_solicitante`, `consultar_peticion_solicitante`, `consultar_lista_peticion_solicitante`, `eliminar_peticion_solicitante`) otorgan acceso.
- **Vistas:** `solicitante/SolicitudesSolicitanteView.vue`, `solicitante/SolicitudSolicitanteDetalleView.vue`, `solicitante/SolicitudSolicitanteFormView.vue`; dispatcher `SolicitudesDispatcher.vue`.
- **Policía:** `policies/peticion.py` (`can_*_like_operador` valida `creador_peticion == usuario` para no-operadores).

**Casos de uso:**

| Caso de uso | Descripción |
|---|---|
| **Crear solicitud** | Formulario de nueva solicitud (ruta `solicitudes/nueva`): motivo, tipo, modalidad, memorandum, archivo y vehículos con sus montos. |
| **Consultar solicitudes** | Lista de sus propias solicitudes y detalle por UUID. |
| **Actualizar solicitud** | Editar su solicitud (ruta `solicitudes/:uuid/editar`), solo mientras esté en estado editable. |
| **Eliminar solicitud** | Baja lógica de su propia solicitud (solo si es el creador). |

> El Solicitante **no** puede autorizar, validar ni rechazar solicitudes; esas acciones son exclusivas de Administrativo, Operador y Validador (sección 3.2).

---

## 6. Rol: Validador

### 6.1 Revisión de solicitudes
- **Endpoints:** `GET /almacen/validador/peticiones/`, `GET|PUT /almacen/validador/peticiones/{uuid}/` (`PeticionValidadorListaView` / `PeticionValidadorDetalleView`).
- **Use case backend:** `actualizar_peticion.py`.
- **Policía:** `policies/peticion.py` (`..._like_validador`).

**Casos de uso:**

| Caso de uso | Descripción |
|---|---|
| **Consultar solicitudes a validar** | Lista paginada de peticiones (`consultar_lista_peticion_validador`) y detalle. |
| **Validar solicitud** | `PUT` con `estado: VALIDADA`; solo desde `ENVIADA` o `EN REVISION` (`ESTADOS_AUTORIZABLES_VALIDADOR`). |
| **Rechazar solicitud** | `PUT` con `estado: RECHAZADA` + `razon_rechazo`, desde `ENVIADA`/`EN REVISION`. |

```mermaid
sequenceDiagram
    actor Val as Validador
    participant UI as SolicitudDetalleAdminView
    participant API as PeticionValidadorDetalleView
    participant UC as actualizar_peticion

    Val->>UI: Abre solicitud en EN REVISION
    alt Validar
        Val->>UI: Clic "Enviar a validación"
        UI->>API: PUT /validador/peticiones/{uuid}/ (estado=VALIDADA)
        API->>UC: Cambia estado
        UC-->>API: 200 OK
        API-->>UI: Notificación de administración
        UI-->>Val: Estado → VALIDADA
    else Rechazar
        Val->>UI: Clic "Rechazar solicitud" + motivo
        UI->>API: PUT /validador/peticiones/{uuid}/ (estado=RECHAZADA, razon_rechazo)
        API->>UC: Cambia estado
        UC-->>API: 200 OK
        UI-->>Val: Estado → RECHAZADA
    end
```

---

## 7. Ciclos de vida

### 7.1 Solicitud (Petición)

```mermaid
stateDiagram-v2
    direction LR
    [*] --> GUARDADA: Operador/Solicitante crea y guarda
    GUARDADA --> ENVIADA: Se envía la solicitud
    ENVIADA --> EN_REVISION: Operador "Enviar a validar"
    EN_REVISION --> VALIDADA: Validador valida
    VALIDADA --> APROBADA: Administrativo autoriza (splits)
    ENVIADA --> APROBADA: Administrativo autoriza
    EN_REVISION --> RECHAZADA: Validador/Admin rechaza
    ENVIADA --> RECHAZADA: Cualquier rol (según vista compartida)
    GUARDADA --> RECHAZADA: Operador/Admin rechaza
    VALIDADA --> RECHAZADA: Administrativo rechaza
    APROBADA --> PROGRAMADA: Carga creada / programación vinculada
    PROGRAMADA --> POR_COMPROBAR: Carga registrada (por comprobar)
    POR_COMPROBAR --> REGULARIZADA: Comprobante regularizado
    APROBADA --> VENCIDA: Expira sin programar
    RECHAZADA --> [*]
    REGULARIZADA --> [*]
```

| Estado | Descripción | Transición hacia |
|---|---|---|
| `GUARDADA` | Borrador creado por Operador/Solicitante | `ENVIADA`, `RECHAZADA` |
| `ENVIADA` | Enviada para revisión | `EN REVISION`, `APROBADA`, `RECHAZADA` |
| `EN REVISION` | En validación (Validador) | `VALIDADA`, `RECHAZADA` |
| `VALIDADA` | Validada por el Validador | `APROBADA`, `RECHAZADA` |
| `APROBADA` | Autorizada (presupuesto descontado) | `PROGRAMADA`, `VENCIDA` |
| `PROGRAMADA` | Vinculada a programación/carga | `POR COMPROBAR` |
| `POR COMPROBAR` | Carga registrada pendiente de comprobante | `REGULARIZADA` |
| `REGULARIZADA` | Comprobante regularizado | — |
| `RECHAZADA` | Rechazada (con motivo) | — |
| `VENCIDA` | Expiró sin programar | — |

### 7.2 Carga de gasolina

```mermaid
stateDiagram-v2
    direction LR
    [*] --> PENDIENTE: Carga registrada
    PENDIENTE --> REALIZADA: Combustible suministrado
    PENDIENTE --> CANCELADA: Carga cancelada
    REALIZADA --> [*]
    CANCELADA --> [*]
```

---

## 8. Resumen de permisos por rol

Los permisos de Django se declaran en `models/peticion.py` (Meta.permissions) y se verifican en `policies/`. Vista resumida de las acciones por módulo:

| Módulo | Administrativo | Operador | Solicitante | Validador |
|---|---|---|---|---|
| Vehículos | CRUD | — | — | — |
| Peticiones | Crear, consultar, actualizar, eliminar, **autorizar** | Crear, consultar, actualizar, eliminar (su unidad), enviar a revisión, rechazar | Crear, consultar, actualizar, eliminar (propias) | Consultar, **validar**, **rechazar** |
| Cargas | CRUD | CRUD (su unidad) | — | — |
| Programaciones | CRUD | CRUD (su unidad) | — | — |
| Presupuestos | CRUD + simulación | — | — | — |
| Reportes | Ramo28 + 5ALMILLAR | Ramo28 + 5ALMILLAR | — | — |
| Dashboard | Sí | Sí | — | — |
| Notificaciones | Recibe | Recibe | Recibe | Recibe |