# @coongro/vaccinations

**Add-on de Vacunas y Desparasitación para Coongro Kit Veterinaria**

> Plugin add-on que agrega tracking de vacunas, desparasitaciones, protocolos por especie y calendario preventivo. Se integra con el kit veterinario base y opcionalmente con el add-on de farmacia.

---

## Tabla de Contenidos

1. [Modelo de Negocio](#modelo-de-negocio)
2. [Dependencias](#dependencias)
3. [Schema de Base de Datos](#schema-de-base-de-datos)
4. [Vistas Propias](#vistas-propias)
5. [View Contributions](#view-contributions)
6. [Integración con Farmacia](#integración-con-farmacia)
7. [Menú](#menú)
8. [Repositorios y Actions](#repositorios-y-actions)
9. [Plan de Implementación](#plan-de-implementación)

---

## Modelo de Negocio

```
Kit Veterinaria (base — se compra primero)
├── @coongro/contacts
├── @coongro/patients
└── @coongro/consultations

Add-on Farmacia (opcional, independiente)
└── @coongro/vet-pharmacy
    └── depends: kit-veterinary

Add-on Vacunas (opcional, independiente)        ◄── ESTE REPO
└── @coongro/vaccinations
    └── depends: kit-veterinary

         Kit (no sabe del add-on)          Add-on (conoce al kit)
         ┌──────────────────────┐         ┌──────────────────────┐
         │  patients            │◄────────│  vaccinations        │
         │  consultations       │◄────────│                      │
         │  contacts            │         │  "inyecto secciones  │
         │                      │         │   en sus vistas"     │
         └──────────────────────┘         └──────────────────────┘
              no depende ──►                  ◄── depende
```

- El **kit no sabe** que el add-on existe.
- El **add-on depende** del kit (una sola dependencia, el resto llega transitivamente).
- Si `vet-pharmacy` está instalado, vaccinations lo detecta y enriquece la experiencia.

---

## Dependencias

```json
{
  "dependencies": {
    "@coongro/kit-veterinary": "*"
  }
}
```

`kit-veterinary` trae transitivamente: `contacts`, `patients`, `consultations`.

`vet-pharmacy` **NO** es dependencia — se detecta en runtime si está instalado.

---

## Schema de Base de Datos

### Tabla: `vaccination_records`

| Columna          | Tipo        | Descripción                          |
|------------------|-------------|--------------------------------------|
| `id`             | `uuid` PK   | ID único                            |
| `pet_id`         | `text`       | FK al paciente                      |
| `consultation_id`| `text` null  | FK a consulta (si se registró ahí)  |
| `vaccine_name`   | `text`       | Nombre de la vacuna                 |
| `date`           | `timestamp`  | Fecha de aplicación                 |
| `batch_number`   | `text` null  | Número de lote                      |
| `batch_expiry`   | `text` null  | Vencimiento del lote                |
| `vet_name`       | `text` null  | Veterinario que aplicó              |
| `next_due_date`  | `text` null  | Próxima dosis calculada             |
| `pharmacy_product_id` | `text` null | FK a producto de farmacia (si existe) |
| `notes`          | `text` null  | Notas adicionales                   |
| `created_at`     | `timestamp`  | Fecha de creación                   |
| `updated_at`     | `timestamp`  | Fecha de actualización              |
| `deleted_at`     | `timestamp` null | Soft delete                     |

### Tabla: `deworming_records`

| Columna          | Tipo        | Descripción                          |
|------------------|-------------|--------------------------------------|
| `id`             | `uuid` PK   | ID único                            |
| `pet_id`         | `text`       | FK al paciente                      |
| `consultation_id`| `text` null  | FK a consulta (si se registró ahí)  |
| `type`           | `text`       | `internal` \| `external`            |
| `product_name`   | `text`       | Nombre del producto                 |
| `date`           | `timestamp`  | Fecha de aplicación                 |
| `dosage`         | `text` null  | Dosis aplicada                      |
| `vet_name`       | `text` null  | Veterinario que aplicó              |
| `next_due_date`  | `text` null  | Próxima dosis calculada             |
| `pharmacy_product_id` | `text` null | FK a producto de farmacia (si existe) |
| `notes`          | `text` null  | Notas adicionales                   |
| `created_at`     | `timestamp`  | Fecha de creación                   |
| `updated_at`     | `timestamp`  | Fecha de actualización              |
| `deleted_at`     | `timestamp` null | Soft delete                     |

### Tabla: `vaccination_templates`

| Columna          | Tipo        | Descripción                          |
|------------------|-------------|--------------------------------------|
| `id`             | `uuid` PK   | ID único                            |
| `species`        | `text`       | `canine` \| `feline`                |
| `vaccine_name`   | `text`       | Nombre de la vacuna                 |
| `interval_months`| `integer`    | Frecuencia en meses                 |
| `min_age_days`   | `integer` null | Edad mínima de aplicación (días)  |
| `is_required`    | `boolean`    | Si es obligatoria por ley           |
| `order`          | `integer`    | Orden de visualización              |
| `created_at`     | `timestamp`  | Fecha de creación                   |
| `updated_at`     | `timestamp`  | Fecha de actualización              |

### Tabla: `deworming_templates`

| Columna          | Tipo        | Descripción                          |
|------------------|-------------|--------------------------------------|
| `id`             | `uuid` PK   | ID único                            |
| `species`        | `text`       | `canine` \| `feline`                |
| `type`           | `text`       | `internal` \| `external`            |
| `name`           | `text`       | Nombre descriptivo                  |
| `interval_months`| `integer`    | Frecuencia en meses                 |
| `order`          | `integer`    | Orden de visualización              |
| `created_at`     | `timestamp`  | Fecha de creación                   |
| `updated_at`     | `timestamp`  | Fecha de actualización              |

---

## Vistas Propias

### Carnet de vacunación (`vaccinations.card.open`)

Vista principal. Muestra el historial completo de vacunas y desparasitaciones de un paciente.

```
┌─────────────────────────────────────────────────────────────────────┐
│  Carnet de Vacunación                                               │
│  Buscar paciente: [Max_____________▼]                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  VACUNAS APLICADAS                                                  │
│  ┌──────────────┬──────────┬──────────┬───────────┬──────────────┐ │
│  │ Vacuna       │ Fecha    │ Lote     │ Veterinar.│ Próxima      │ │
│  ├──────────────┼──────────┼──────────┼───────────┼──────────────┤ │
│  │ Antirrábica  │ 02/02/26 │ R-445    │ García    │ 02/02/2027   │ │
│  │ Séxtuple V5  │ 15/11/25 │ S-221    │ López     │ 15/11/2026   │ │
│  │ Bordetella   │ 10/03/25 │ B-112    │ García    │ ⚠️ VENCIDA   │ │
│  └──────────────┴──────────┴──────────┴───────────┴──────────────┘ │
│                                                                     │
│  DESPARASITACIONES                                                  │
│  ┌──────────────┬──────────┬──────────┬───────────┬──────────────┐ │
│  │ Tipo/Product │ Fecha    │ Dosis    │ Veterinar.│ Próxima      │ │
│  ├──────────────┼──────────┼──────────┼───────────┼──────────────┤ │
│  │ Ext/Nexgard  │ 01/03/26 │ 1 comp   │ López     │ 01/06/2026   │ │
│  │ Int/Drontal  │ 15/01/26 │ 2 comp   │ López     │ 15/04/2026   │ │
│  └──────────────┴──────────┴──────────┴───────────┴──────────────┘ │
│                                                                     │
│                              [ + Registrar ]    [ 🖨 Imprimir ]    │
└─────────────────────────────────────────────────────────────────────┘
```

### Calendario preventivo (`vaccinations.calendar.open`)

Vista de calendario con todas las vacunas y desparasitaciones próximas/vencidas de la clínica.

```
┌─────────────────────────────────────────────────────────────────────┐
│  Calendario Preventivo  ·  Marzo 2026                               │
│                           [◄]  [Marzo 2026]  [►]                   │
├─────────────────────────────────────────────────────────────────────┤
│  Lu    Ma    Mi    Ju    Vi    Sa    Do                              │
│  23    24    25    26    27    28    29                               │
│        💉1                                                          │
│  30    31    01    02    03    04    05                               │
│              🔴2                                                    │
│                                                                     │
│  ─── Próximos 7 días ──────────────────────────────────────         │
│  24/03  💉 Bordetella → Max (Golden Retriever)                     │
│  26/03  Séxtuple → Coco (Caniche)                                   │
│  28/03  Desparas. externa → Luna (Siamés)                           │
│                                                                     │
│  ─── Vencidas ─────────────────────────────────────────────         │
│  01/04  🔴 Desparas. interna → Luna (Siamés)                       │
│  01/04  🔴 Desparas. interna → Rocky (Labrador)                    │
└─────────────────────────────────────────────────────────────────────┘
```

### Protocolos (`vaccinations.protocols.open`)

Configuración de protocolos de vacunación y desparasitación por especie.

```
┌─────────────────────────────────────────────────────────────────────┐
│  Protocolos de Vacunación                                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─ Caninos ──────────────────────────────────────────────────┐    │
│  │  Antirrábica ········· cada 12 meses (desde 3 meses)      │    │
│  │  Séxtuple ············ cada 12 meses (desde 45 días)      │    │
│  │  Bordetella ·········· cada 12 meses (desde 4 meses)      │    │
│  │  Desparas. interna ··· cada 3 meses                       │    │
│  │  Desparas. externa ··· cada 3 meses                       │    │
│  │                                              [ Editar ]    │    │
│  └────────────────────────────────────────────────────────────┘    │
│                                                                     │
│  ┌─ Felinos ──────────────────────────────────────────────────┐    │
│  │  Antirrábica ········· cada 12 meses (desde 3 meses)      │    │
│  │  Triple felina ······· cada 12 meses (desde 60 días)      │    │
│  │  Leucemia felina ····· cada 12 meses (desde 60 días)      │    │
│  │  Desparas. interna ··· cada 3 meses                       │    │
│  │  Desparas. externa ··· cada 1 mes                         │    │
│  │                                              [ Editar ]    │    │
│  └────────────────────────────────────────────────────────────┘    │
│                                                                     │
│                                        [ + Nuevo protocolo ]        │
└─────────────────────────────────────────────────────────────────────┘
```

---

## View Contributions

El add-on inyecta secciones en vistas existentes del kit, sin modificarlas.

### En `patients.detail.open` — Estado preventivo

Muestra resumen de vacunas y desparasitaciones en la ficha del paciente.

```
┌─── Estado preventivo ──────────────────────── VACCINATIONS ──────┐
│                                                                   │
│  VACUNAS                                                          │
│  ✅ Antirrábica ·········· 02/02/2026  próx: 02/02/2027         │
│  ✅ Séxtuple (V5) ········ 15/11/2025  próx: 15/11/2026         │
│  ⚠️  Bordetella ··········· 10/03/2025  VENCIDA                  │
│                                                                   │
│  DESPARASITACIONES                                                │
│  ✅ Interna ·············· 01/03/2026  próx: 01/06/2026         │
│  ✅ Externa ·············· 01/03/2026  próx: 01/06/2026         │
│                                                                   │
│                              Ver carnet completo →                │
└──────────────────────── view contribution by vaccinations ────────┘
```

### En `consultations.form.open` — Registrar vacuna/desparasitación

Se muestra cuando `reason_category = "vaccination"` o siempre como sección colapsable.

```
┌─── Registrar vacuna ──────────────────────── VACCINATIONS ───────┐
│                                                                   │
│  ⚠️ Pendientes para Max:                                          │
│     ☑ Bordetella (vencida hace 1 año)                             │
│                                                                   │
│  Vacuna:  [Bordetella ▼]                                          │
│  Lote:    [LOT-2026-A]   Venc. lote: [12/2027]                   │
│  Próxima dosis:  [24/03/2027]  (auto-calculada por protocolo)     │
└──────────────────────── view contribution by vaccinations ────────┘

┌─── Registrar desparasitación ─────────────── VACCINATIONS ───────┐
│                                                                   │
│  Tipo:     ○ Interna   ● Externa                                  │
│  Producto: [                          ]  ◄── texto libre          │
│  Dosis:    [1 comp]                                               │
│  Próxima:  [24/06/2026]                                           │
└──────────────────────── view contribution by vaccinations ────────┘
```

### En `consultations.detail.open` — Vacunas aplicadas (solo lectura)

```
┌─── Vacunas aplicadas ─────────────────────── VACCINATIONS ───────┐
│                                                                   │
│  💉 Bordetella  ·  Lote: LOT-2026-A  ·  Próxima: 24/03/2027    │
│                                                                   │
└──────────────────────── view contribution by vaccinations ────────┘
```

---

## Integración con Farmacia

Si `@coongro/vet-pharmacy` está instalado, vaccinations detecta su presencia en runtime y enriquece los formularios:

```
     SIN vet-pharmacy                  CON vet-pharmacy
┌──────────────────────┐         ┌──────────────────────────────┐
│  Producto:           │         │  Producto:                    │
│  [texto libre      ] │         │  [Nobivac KC            ▼]  │
│                      │         │  Stock: 12 u.  · $4.500      │
│                      │         │  ☑ Descontar del stock       │
└──────────────────────┘         └──────────────────────────────┘
```

### Detección en runtime

```typescript
// Pseudo-código de detección
const pharmacyAvailable = pluginRegistry.isInstalled('@coongro/vet-pharmacy');

if (pharmacyAvailable) {
  // Usar selector de productos del inventario
  // Mostrar stock y precio
  // Ofrecer descuento automático de stock
} else {
  // Input de texto libre para nombre del producto
}
```

---

## Menú

```json
{
  "menus": [
    {
      "path": "Vacunas",
      "icon": "syringe.svg",
      "color": "#10B981",
      "items": [
        { "path": "Vacunas/Carnet",     "order": 0, "viewId": "vaccinations.card.open" },
        { "path": "Vacunas/Calendario",  "order": 1, "viewId": "vaccinations.calendar.open" },
        { "path": "Vacunas/Protocolos",  "order": 2, "viewId": "vaccinations.protocols.open" }
      ]
    }
  ]
}
```

```
┌──────────────────────┐
│  SIDEBAR             │
│                      │
│  📊 Dashboard        │
│  👥 Contactos        │
│  🐾 Pacientes        │
│  🩺 Consultas        │
│  💉 Vacunas   ◄─NEW  │
│  ├─ Carnet           │
│  ├─ Calendario       │
│  └─ Protocolos       │
│  💊 Farmacia (*)     │  (*) solo si está instalado
└──────────────────────┘
```

---

## Repositorios y Actions

### Repositorios

| Prefijo | Operaciones | Descripción |
|---------|-------------|-------------|
| `vaccinations.records` | `list`, `create`, `update`, `delete` | Registros de vacunas |
| `vaccinations.dewormings` | `list`, `create`, `update`, `delete` | Registros de desparasitaciones |
| `vaccinations.templates` | `list`, `create`, `update`, `delete` | Protocolos de vacunación |
| `vaccinations.dewormingTemplates` | `list`, `create`, `update`, `delete` | Protocolos de desparasitación |

### Actions adicionales

| Action | Descripción |
|--------|-------------|
| `vaccinations.records.listByPet` | Vacunas de un paciente específico |
| `vaccinations.dewormings.listByPet` | Desparasitaciones de un paciente específico |
| `vaccinations.records.listOverdue` | Vacunas vencidas (toda la clínica) |
| `vaccinations.dewormings.listOverdue` | Desparasitaciones vencidas |
| `vaccinations.records.listUpcoming` | Próximas vacunas (rango de días) |
| `vaccinations.dewormings.listUpcoming` | Próximas desparasitaciones |
| `vaccinations.templates.getBySpecies` | Protocolo según especie |

---

## Plan de Implementación

### Fase 1 — Schema y repositorios

**Objetivo:** Base de datos y CRUD funcional.

- [ ] Crear tablas: `vaccination_records`, `deworming_records`, `vaccination_templates`, `deworming_templates`
- [ ] Implementar repositorios con operaciones estándar (`list`, `create`, `update`, `delete`)
- [ ] Implementar actions especializados (`listByPet`, `listOverdue`, `listUpcoming`, `getBySpecies`)
- [ ] Seed de protocolos por defecto (caninos y felinos argentinos)
- [ ] Migrations con Drizzle Kit

### Fase 2 — Vistas propias

**Objetivo:** Las 3 vistas del menú funcionando de forma independiente.

- [ ] Vista Carnet (`vaccinations.card.open`) — historial por paciente con tablas de vacunas y desparasitaciones
- [ ] Vista Calendario (`vaccinations.calendar.open`) — calendario mensual con próximas dosis y vencidas
- [ ] Vista Protocolos (`vaccinations.protocols.open`) — ABM de protocolos por especie
- [ ] Registrar menú con ícono y 3 entradas

### Fase 3 — View contributions

**Objetivo:** Integración con vistas del kit base.

- [ ] Contribution en `patients.detail.open` — sección "Estado preventivo" con resumen
- [ ] Contribution en `consultations.form.open` — formulario de registro rápido de vacuna/desparasitación
- [ ] Contribution en `consultations.detail.open` — visualización de vacunas aplicadas en consulta
- [ ] Auto-cálculo de próxima dosis basado en protocolos configurados

### Fase 4 — Integración con farmacia (opcional)

**Objetivo:** Si `vet-pharmacy` está instalado, conectar con inventario.

- [ ] Detección en runtime de `@coongro/vet-pharmacy`
- [ ] Reemplazar input texto libre por selector de productos del inventario
- [ ] Mostrar stock disponible y precio del producto
- [ ] Descuento automático de stock al registrar vacuna/desparasitación
- [ ] Fallback graceful si farmacia se desinstala

### Fase 5 — Polish

**Objetivo:** Experiencia completa y pulida.

- [ ] Impresión de carnet de vacunación (formato veterinario)
- [ ] Alertas visuales de vacunas vencidas (badges en sidebar, indicadores en ficha)
- [ ] Settings del plugin (días de anticipación para alertas, protocolos por defecto)
- [ ] Tests

---

## Flujo de Datos

```
  patients              consultations           vaccinations
  ┌────────┐           ┌──────────────┐        ┌──────────────────┐
  │  pets  │◄──────────│ consultation │        │ vaccination_     │
  │        │  pet_id   │   _records   │        │   records        │
  │        │◄──────────┤              │        │  (pet_id, date,  │
  │        │           │ reason_cat:  │        │   vaccine, lote, │
  │        │           │ "vaccination"│───────►│   next_due)      │
  │        │           └──────────────┘  link  │                  │
  │        │◄──────────────────────────────────│                  │
  │        │  pet_id                           ├──────────────────┤
  └────────┘                                   │ deworming_       │
                                               │   records        │
  vet-pharmacy (si existe)                     │  (pet_id, date,  │
  ┌──────────────┐                             │   product, dose, │
  │ medications  │ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─►│   next_due)      │
  │              │  producto (opcional)         ├──────────────────┤
  └──────────────┘                             │ vaccination_     │
                                               │   templates      │
                                               │ deworming_       │
                                               │   templates      │
                                               └──────────────────┘
```
