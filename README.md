# MontuLens — Testing y Casos de Uso

Repositorio centralizado para documentar todos los **casos de uso**, **matriz de pruebas** (funcionales, unitarias, integración y E2E) y **checklist de verificación** de cada botón, flujo y rol del sistema antes de pasar a producción.

## Cobertura Planeada
- **Marketplace Público (`/`):** Buscador, filtros combinables (`Material`, `Edad`, `Género`), paginación, ocultamiento de `stock = 0`, Hero Banner y detalle por color.
- **Carrito y Cotización (`/cotizar`):** Validación de stock, sin pedido mínimo, formulario de cliente y creación en `pendiente` (o directo en `en_proceso` si hay sesión `seller`/`admin`).
- **Login y Roles (`/login`, `/panel/...`):** Cookies `HttpOnly`, `AuthGuard` por rol (`admin`, `seller`, `stocktaker`).
- **Inventario (`/panel/inventario`) y Cámara (`/camara/:sessionId`):** CRUD, `stockDelta` para `stocktaker`, QR hasta 3 celulares (`detalle → frontal → lateral`), captura y borrado de fotos.
- **Cotizaciones (`/panel/cotizaciones`, `/panel/cotizaciones/:id`):** Ciclo de 5 estados, vigencia 24h (`en_proceso` → `vendida`), Evolution API + PDF, botón `Reenviar por WhatsApp`, confirmación y cancelación.

## Flujo de Ramas
- `main`: Matriz de pruebas aprobada.
- `dev`: Casos de uso y pruebas en curso.
