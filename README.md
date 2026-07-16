# NovaTMS — Frontend

Frontend del TMS (Transportation Management System) **NovaTMS**: SPA que gestiona
el ciclo logístico completo — cotización, órdenes, planificación, licitación a
transportistas, ejecución y tracking de viajes, prueba de entrega, liquidación de
costos y facturación.

React 19 + Vite + Tailwind v4 + shadcn/ui. Habla con la [API real](https://github.com/matias-bello-rodriguez/novatms-api)
vía TanStack Query; algunas features aún leen datos mock (ver *Arquitectura de datos*).

## Ejecutar

```bash
npm install
npm run dev      # http://localhost:5173
```

Apunta al backend con `VITE_API_URL` (default `http://localhost:3001`):

```bash
VITE_API_URL=https://novatms-api.onrender.com npm run dev
```

## Login

Usuarios demo del backend (password `NovaTMS2026!`):

| Email                      | Rol           |
|----------------------------|---------------|
| admin@novatms.cl           | Admin         |
| operador@novatms.cl        | Operador      |
| planificador@novatms.cl    | Planificador  |
| finanzas@novatms.cl        | Finanzas      |

Los conductores usan la app móvil con **RUT + PIN** (`POST /auth/driver-login`).
El token se guarda en `localStorage` (`novatms_token`) y viaja como `Bearer` en
cada request (`src/lib/api/http.ts`). El rol condiciona el menú y las acciones
disponibles (`src/lib/auth/access.ts`).

## Procesos de negocio (módulos)

**Comercial**
- **Órdenes** — alta con **cotización en vivo** (`/orders/quote`: tarifa vigente,
  tramos por distancia, recargos de peaje/combustible). Detalle con timeline,
  paradas, carga, documentos y costos.
- **Tarifas** y **Contratos** — tarifario por ruta/vehículo y acuerdos con
  cliente/transportista (con SLA OTIF y penalizaciones).

**Planificación**
- **Planificación** — convierte órdenes planificables en viajes, con
  **consolidación** multi-parada validando la capacidad del vehículo.
- **Licitación (Tendering)** — subcontrata viajes a carriers: invitar, recibir
  ofertas, comparar y **adjudicar** al ganador.
- **Optimización** — sugerencias de asignación/ruteo.

**Operaciones**
- **Dashboard ejecutivo** — KPIs (OTIF, fill rate, coste/km…), gráficos y alertas.
- **Viajes** — lista con progreso y ETA; detalle con paradas, eventos y mapa.
- **Tracking GPS** y **Torre de Control** — mapa Leaflet en vivo e incidencias activas.
- **Incidencias** — por severidad/estado, enlazadas al viaje.

**Finanzas**
- **Liquidaciones** — cierre de costos reales del viaje (varianza vs. plan, margen)
  con flujo de aprobación; al aprobar, el backend genera la factura borrador.
- **Facturación** — ciclo `borrador → emitida → enviada → pagada` (neto + IVA).

**Flota**
- **Mantenimiento**, **Combustible**, **Neumáticos**, **Peajes** — registros con
  KPIs, ligados al vehículo. Maestros: **Vehículos**, **Conductores**,
  **Clientes**, **Transportistas**.

**Sistema**
- **Reportería / BI**, **Configuración**, **Seguridad** (usuarios + matriz de
  permisos), **Auditoría**.

Tema claro/oscuro persistente, sidebar colapsable con grupos y breadcrumbs.

## Arquitectura de datos

- Toda pantalla lee datos a través de `src/lib/api` vía TanStack Query.
  `src/lib/api/http.ts` es el cliente HTTP (base `VITE_API_URL`, token Bearer);
  `src/lib/api/client.ts` mapea las respuestas del backend a los tipos del front.
- Features autocontenidas en `src/features/`. UI compartida en `src/components/`.
- Las features aún no cubiertas por la API real leen semillas de `src/mocks/`
  (marcadas en `client.ts`). Migrar cada una solo requiere cambiar esa capa.

## Tests

```bash
npm test     # Vitest: cliente api, auth, theme, métricas de negocio, rutas
```

## Stack

React 19 · TypeScript · Vite · Tailwind CSS v4 · shadcn/ui (Radix) · React Router ·
TanStack Query · React Hook Form · Zod · Leaflet/react-leaflet · Recharts · jsPDF.

## Deploy

`render.yaml`: sitio estático en Render (`npm run build` → `dist/`), con fallback
SPA (todas las rutas sirven `index.html`) y `VITE_API_URL` apuntando a la API.
