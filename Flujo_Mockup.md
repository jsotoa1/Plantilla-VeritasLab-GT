# Flujo del Mockup — VeritasLab GT

> Documento que explica **qué se consideró** y **cómo funciona** el mockup `mockup.html`, para que cualquier persona del equipo (técnico, calidad, gerencia, desarrollador) entienda la lógica detrás del prototipo.

---

## 1. Visión general

El mockup es una **simulación funcional al 100% en el navegador**. No requiere servidor. Todo lo que hace el prototipo es lo que hará la versión final en producción — solo cambia el lugar donde guarda los datos:

| Capa | En el mockup | En producción |
|---|---|---|
| Datos | `localStorage` del navegador | Base de datos MySQL / PostgreSQL |
| Subida de archivos | Solo registra nombre y tamaño | Sube archivo real al servidor / S3 |
| Correo | Vista previa visual | Envío real con Mailgun / SendGrid |
| Cron de avisos | No corre | Cron diario en el servidor |
| Auth | No hay login (usuario fijo) | Login con roles y sesión |

---

## 2. Arquitectura del mockup

```
┌────────────────────────────────────────────────────────┐
│                     navegador (HTML)                   │
│                                                        │
│  ┌──────────┐   ┌──────────────────┐   ┌───────────┐   │
│  │ Sidebar  │   │  Sección activa  │   │  Toast /  │   │
│  │ (nav)    │──>│  (11 secciones)  │   │  modales  │   │
│  └──────────┘   └──────────────────┘   └───────────┘   │
│        │                │                              │
│        └────────┬───────┘                              │
│                 ▼                                      │
│         ┌─────────────────┐                            │
│         │   Estado: DB    │  ◄──── leer / escribir     │
│         │   (objeto JS)   │                            │
│         └────────┬────────┘                            │
│                  ▼                                     │
│         ┌─────────────────┐                            │
│         │  localStorage   │  (persistencia)            │
│         └─────────────────┘                            │
└────────────────────────────────────────────────────────┘
```

**Funciones clave del estado:**

- `load()` — al abrir la página, lee de `localStorage`. Si no hay nada, usa los datos demo.
- `save()` — guarda el estado completo después de cada cambio.
- `renderAll()` — vuelve a pintar todas las secciones visibles cuando los datos cambian.
- `resetData()` — restaura los datos demo (botón 🔄 en Equipos).

---

## 3. Modelo de datos

El estado se mantiene en un único objeto `DB` con 6 colecciones:

```js
DB = {
  equipos:        [ {id, cat, name, loc, mfr, sn, freq, last, a2la, proc, obs}, ... ],
  calibraciones:  [ {eqId, fecha, tipo, prov, cert, result, obs, by, ts}, ...   ],
  documentos:     [ {name, size, by, date, eqId, type}, ...                     ],
  notifs:         [ {tipo, ico, titulo, texto, when, read, eqId}, ...           ],
  minutas:        [ {fecha, asunto, coord, asistentes, acuerdos}, ...           ],
  activity:       [ {when, what, who}, ...                                      ],
}
```

### Campos del equipo (mapeo desde el Excel original)

| Campo en el código | Significado | Origen en el Excel |
|---|---|---|
| `id` | ID interno único (AN-01, CR-014, etc.) | Columna `ID #` |
| `cat` | Categoría (5 tipos) | Hoja en la que estaba |
| `name` | Nombre del equipo | `EQUIPMENT` / `REFERENCE STANDARD NAME` |
| `loc` | Ubicación / área | `LOCATION` / `LUGAR` |
| `mfr` | Fabricante | `MANUFACTURER` |
| `sn` | Serial / nº | `ID / SERIAL No.` |
| `freq` | Frecuencia en meses (1, 3, 6, 12) | `VERIFICATION` / `CALIBRATION REPLACEMENT` |
| `last` | Última fecha de calibración (ISO) | `LAST` / `CALIBRATION DATE` |
| `a2la` | Acreditación A2LA (`Y` / `''`) | `A2LA` |
| `proc` | Procedimiento de verificación | `VERIFICATION PROCEDURE TO FOLLOW` |
| `obs` | Comentarios internos | `INTERNAL CHECK / COMMENTS` |

> **Nota:** la fecha `next` (próxima calibración) **NO se guarda**, se calcula siempre con `nextDate(last, freq)`. Esto evita inconsistencias.

---

## 4. Lógica de estado de un equipo

Función central: `statusOf(eq)` — determina el color y la urgencia de un equipo.

```
nextDate(last, freq) = last + freq meses
días = nextDate − HOY

  días < 0    →  🔴 Vencido       (b-danger)
  días ≤ 30   →  🟡 N días        (b-warn)
  días > 30   →  🟢 Al día        (b-ok)
  estado=baja →  ⚪ Baja          (b-muted)
```

Esta lógica se aplica en:

- KPIs del Dashboard
- Tabla de equipos
- Tabla de próximos en Dashboard
- Eventos del Calendario (color)
- Plantilla de correo (filtra warn + danger)
- Reporte de vencidos / próximos

> Cambiar la fórmula en `statusOf()` actualiza **todo el sistema** — un solo punto de verdad.

---

## 5. Flujo del usuario (journey principal)

### 5.1. Flujo: "Tengo que registrar una calibración"

```
Usuario entra al sistema
        │
        ▼
   Dashboard ──┐
        │      │ Ve "AN-01 vence en 3 días" (KPI rojo + tabla)
        │      ▼
        │   Click en fila AN-01
        │      │
        ▼      ▼
   Detalle del equipo
        │
        │ Click "＋ Registrar calibración"
        ▼
   Formulario con AN-01 preseleccionado
        │
        │ Llena fecha (la próxima se calcula automática)
        │ Adjunta certificado.pdf
        │ Click "💾 Guardar calibración"
        ▼
   Sistema actualiza:
   ✓ eq.last = nueva fecha
   ✓ Crea registro en calibraciones[]
   ✓ Crea documento si subió PDF
   ✓ Crea notificación "Calibración registrada"
   ✓ Crea entrada en activity[]
        │
        ▼
   Toast verde "Calibración guardada · próxima: 2027-04-28"
        │
        ▼
   Dashboard refresca: AN-01 ya está en verde,
   el contador "Vencidos/Próximos" baja en 1.
```

### 5.2. Flujo: "Necesito reporte para auditoría A2LA"

```
Usuario va a "Reportes"
        │
        ▼
   Selecciona "Inventario completo (formato A2LA)"
   Selecciona formato "PDF (vista impresión)"
        │
        ▼
   Click "📊 Generar y descargar"
        │
        ▼
   Se abre nueva ventana con:
   ✓ Membrete Bureau Veritas Guatemala
   ✓ Tabla con todos los equipos
   ✓ Fecha y hora de generación
   ✓ Cabecera roja BV + filas zebra
        │
        ▼
   El navegador abre diálogo de impresión → guardar como PDF
```

### 5.3. Flujo: "Quiero agregar un equipo nuevo"

```
Equipos ──> Click "＋ Nuevo equipo"
                │
                ▼
        Modal con formulario
                │
        Llena: ID, nombre, categoría, ubicación,
        fabricante, serial, frecuencia, última fecha,
        A2LA, procedimiento, comentarios
                │
        Click "💾 Guardar equipo"
                │
                ▼
        Validación: ID único
                │
                ▼
        DB.equipos.unshift(eq)  ── se agrega arriba
        DB.activity.unshift(...)
        save() → localStorage
                │
                ▼
        Modal se cierra · Toast verde
        Tabla se actualiza · KPIs recalculan
```

### 5.4. Flujo: "Quiero ver qué viene este mes"

```
Calendario ──> Mes actual (Mayo 2026)
        │
        │ Cada equipo cuya nextDate cae en
        │ este mes aparece como cuadrito coloreado
        │ en el día correspondiente
        │
        ▼
   Click en evento "AN-01 ANEMOMETER"
        │
        ▼
   Abre Detalle del equipo AN-01
```

---

## 6. Lo que se consideró por módulo

### 6.1. Sidebar y navegación
- 3 grupos lógicos (Principal, Operación, Administración).
- Indicador rojo del módulo activo.
- Logo BV + nombre del sistema en la cabecera.
- Footer con versión.

### 6.2. Topbar
- Breadcrumb (ruta actual).
- Búsqueda global: si escribes ≥2 caracteres, salta a Equipos y filtra.
- Campana 🔔 con contador real de no leídas → click va a Notificaciones.
- Avatar de usuario con nombre + rol.

### 6.3. Dashboard
- 4 KPIs calculados al vuelo: total, al día, próximos 30d, vencidos.
- Tabla "Próximas calibraciones": top 6 ordenados por urgencia.
- Bitácora "Actividad reciente": últimas 5 acciones.
- Barras de progreso por categoría (% al día / total).
- Resumen: A2LA, calibraciones, documentos, no leídas, distribución por ubicación.

### 6.4. Equipos
- Filtros combinables: categoría + ubicación + estado + texto.
- Búsqueda en ID, nombre, serial, fabricante.
- Botón ＋ Nuevo equipo (modal).
- Botón Exportar CSV (todo el inventario).
- Botón 🔄 Restaurar datos demo.
- Click en fila → abre detalle.
- Contador inferior con resultados.

### 6.5. Detalle de equipo
- Cabecera con ID, nombre, badges (estado, A2LA).
- Botones: Editar, Registrar calibración (preseleccionado).
- Cuadrícula de campos: 12 datos del equipo.
- Timeline de historial de calibraciones.
- Lista de documentos con descarga simulada.
- Subida directa de documentos asociados al equipo.

### 6.6. Calendario
- Navegable mes a mes (botones ‹ y ›).
- Día actual destacado con círculo rojo.
- Eventos coloreados según estado real.
- Máximo 3 eventos visibles + contador "+N" si hay más.
- Click en evento → abre detalle del equipo.

### 6.7. Registrar calibración
- Selector con todos los equipos.
- Cálculo automático de "próxima fecha" basado en la frecuencia del equipo.
- 3 tipos de operación: programada, verificación interna, mantenimiento correctivo.
- 3 resultados: conforme, conforme con observaciones, no conforme.
- Subida del certificado en la misma operación.
- Al guardar: actualiza equipo + crea registro + sube doc + notifica + bitácora.

### 6.8. Documentos
- Drag & drop o selección múltiple.
- Cada archivo registra: nombre, tamaño, autor, fecha, equipo asociado, tipo.
- Eliminar archivo individual con confirmación.
- Contador total.

### 6.9. Notificaciones
- 4 tipos de gravedad (danger, warn, ok, info) con ícono y color propio.
- Acciones por notificación: Ver equipo, Marcar leído, Eliminar.
- Botón "Marcar todo como leído".
- Tabla informativa con las 5 reglas de envío automático configuradas.
- Estado leído/no leído cambia el contador del campanón.

### 6.10. Plantilla de correo
- Vista previa del correo HTML real que se enviará.
- Cabecera con membrete Bureau Veritas Guatemala (rojo).
- Tabla generada dinámicamente con los equipos warn + danger reales.
- Botón "Enviar prueba" (toast simulando envío).

### 6.11. Minutas
- Tabla con todas las reuniones registradas.
- Búsqueda por asunto o coordinador.
- Modal "+ Nueva minuta": fecha, coordinador, asunto, asistentes, acuerdos.
- Botón "👁 Ver" muestra el contenido completo.

### 6.12. Usuarios
- Tabla de usuarios con avatar coloreado.
- Roles representados con píldoras rojas (Coordinador, Técnico, Admin, Lectura).
- Estado activo/inactivo.

### 6.13. Reportes
- 4 KPIs anuales (calibraciones, conformidad, costo, no conformidades).
- 5 tipos de reporte: inventario A2LA, vencidos, próximos, por categoría, por ubicación.
- 3 formatos: CSV, JSON, PDF (vista impresión con membrete BV).
- Filtro de rango de fechas.
- Descarga inmediata.

---

## 7. Reglas de notificación automática

| Disparador | A quién | Canal | Cuándo |
|---|---|---|---|
| Faltan **60 días** | Responsable de área | Correo + In-app | Una vez |
| Faltan **30 días** | Coordinador de calidad | Correo + In-app | Una vez |
| Faltan **7 días** | Coordinador + Responsable | Correo + In-app | Diario |
| **Vencido** | Coordinador + Gerencia | Correo urgente | Diario hasta resolver |
| **Resumen semanal** | Coordinador | Correo | Lunes 08:00 |

> En producción, un cron del servidor evalúa diariamente cada equipo contra estas reglas y emite los correos correspondientes.

---

## 8. Lo que es funcional vs. simulado

### ✅ Funciona de verdad en el mockup
- Persistencia de datos (localStorage)
- Crear, listar, filtrar, buscar equipos
- Registrar calibraciones (actualiza fechas reales)
- Subir documentos (registra metadatos)
- Eliminar / marcar leídas notificaciones
- Crear minutas
- Generar reportes (descarga CSV/JSON real, abre vista PDF)
- Exportar inventario CSV
- Calendario con eventos calculados
- Búsqueda global
- Toast feedback
- Modal de formularios
- Restaurar datos demo

### 🟡 Simulado (visual, lo hará el backend en producción)
- Login y sesión de usuario
- Roles y permisos
- Envío real de correos
- Almacenamiento de archivos en servidor
- Cron diario de notificaciones automáticas
- Edición de equipos (botón existe, formulario pendiente)
- Bitácora de auditoría completa
- Importación masiva desde Excel

---

## 9. Cómo "probar" el mockup en una demo

Recomendación de orden para una demo de 5 minutos:

1. **Abrir el Dashboard** → mostrar KPIs y próximas calibraciones.
2. **Click en un equipo amarillo** → mostrar detalle e historial.
3. **Click en "Registrar calibración"** → llenar fecha, adjuntar PDF de prueba, guardar.
4. **Volver al Dashboard** → señalar que el KPI bajó y el equipo ahora está en verde.
5. **Ir a Calendario** → mostrar la planificación visual.
6. **Ir a Notificaciones** → mostrar la nueva notificación generada.
7. **Ir a Reportes** → generar "Inventario A2LA" en PDF y descargar.
8. **Ir a Plantilla correo** → mostrar cómo se ven los avisos automáticos con membrete BV.
9. **Equipos → ＋ Nuevo equipo** → demostrar alta rápida de un equipo.
10. **Click en 🔄** → restaurar datos para próxima demo.

---

## 10. De mockup a producción — checklist

Para llevar este mockup a una aplicación real (Laravel + MySQL recomendado en la propuesta):

- [ ] Convertir el objeto `DB` en tablas relacionales (equipos, calibraciones, documentos, notificaciones, minutas, usuarios, activity_log).
- [ ] Reemplazar `localStorage.save()` por llamadas API REST.
- [ ] Implementar login con roles (Spatie Permission).
- [ ] Mover la subida de archivos a `Storage::put()` (S3 o disco local).
- [ ] Crear job/cron diario que ejecute las 5 reglas de notificación.
- [ ] Migrar el HTML/CSS a vistas Blade o componentes Vue/React.
- [ ] Agregar bitácora de auditoría (paquete `spatie/laravel-activitylog`).
- [ ] Importador del Excel original (`maatwebsite/excel`).
- [ ] Generación real de PDF con membrete (`barryvdh/laravel-dompdf`).
- [ ] Pruebas, despliegue y capacitación.

---

**Documento técnico — VeritasLab GT Mockup**
_Bureau Veritas Guatemala · Abril 2026_
