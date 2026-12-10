# Matriz de Casos de Uso y Pruebas — MontuLens

Checklist de verificación funcional y E2E para cada vista, botón, rol y regla de negocio antes de salir a producción.

## 0. Estado de verificación (cierre del MVP 1.0)

- **Automático:** `pytest tests` del backend pasa (51 pruebas, incluidas las del estudio de cámaras en
  `tests/test_camera.py` y `tests/test_camera_studio_sessions.py`). `ng build` del frontend compila.
- **Manual en producción:** los casos marcados abajo **no están confirmados** hasta que se prueben en
  producción. Se marcan `[x]` solo cuando se verifican.
- **Pendiente de prueba real con celulares:** pantalla encendida durante 10 minutos en espera, y
  desvincular (código nuevo, celulares viejos bloqueados).

---

## 1. Marketplace Público (`/`)
- [ ] **Carga inicial:** Muestra Hero Banner (10 últimas referencias activas con stock y foto), franja de beneficios y grid paginado.
- [ ] **Ocultamiento `stock = 0`:** Variantes con `stock === 0` no aparecen; si todas las variantes de una referencia tienen `stock === 0`, la referencia no aparece en `/`.
- [ ] **Título de producto:** Muestra `Ref. [referencia]` (o `[Marca] · [referencia]` si tiene marca).
- [ ] **Filtros combinables:** Seleccionar `Material` + `Edad` + `Género` filtra correctamente; el `<select>` del header y el sidebar se mantienen sincronizados.
- [ ] **Visibilidad Hero / Beneficios:** Desaparecen al buscar, filtrar o ir a página 2+; reaparecen al volver a *"Todas las categorías"* en página 1 sin búsqueda.
- [ ] **Modal de detalle:** Al cambiar de color actualiza las fotos y el stock disponible; el botón `+` no permite superar `variant.stock`.

## 2. Carrito y Cotización (`/cotizar`)
- [ ] **Sin mínimo:** Permite cotizar desde **1 unidad**.
- [ ] **Validación de stock:** `POST /api/products/check-stock` valida disponibilidad real antes de enviar.
- [ ] **Formulario cliente:** Exige `Óptica/Negocio`, `Departamento`, `Ciudad` y `Teléfono` (sin `wa.me`).
- [ ] **Creación sin sesión:** Entra en `pendiente`, descuenta stock, `expiresAt = null`, sin WhatsApp.
- [ ] **Creación con sesión (`seller`/`admin`):** Entra directo en `en_proceso`, asignada a ese usuario, inicia `expiresAt` (+24h) y envía WhatsApp + PDF vía Evolution API.

## 3. Login y Roles (`/login`, `/panel/...`)
- [ ] **Cookies `HttpOnly`:** `POST /api/auth/login` emite cookies; `GET /api/auth/me` restaura sesión.
- [ ] **Guards por rol:**
  - `stocktaker` accede a `/panel/inventario` y `/camara/:sessionId` (bloqueado en `/panel/cotizaciones`).
  - `seller` accede a `/panel/cotizaciones` (bloqueado en `/panel/inventario`).
  - `admin` accede a todo.

## 4. Inventario (`/panel/inventario`) y Cámara (`/camara/:sessionId`)
- [ ] **Crear referencia:** Exige `referencia` única, `medidas`, `precioCop`, 3 categorías y al menos 1 variante de color.
- [ ] **Permisos `stocktaker` vs `admin`:** `stocktaker` no puede cambiar `precioCop` ni eliminar referencias; `admin` sí (bloqueado `409` si está en cotización activa).
- [ ] **Estudio QR:** `POST /api/camera/sessions` genera QR; hasta **3 celulares** se conectan a `/ws/{session_id}` recibiendo ángulos `1. detalle → 2. frontal → 3. lateral`.
- [x] **Automático - una sesión por usuario:** pedir `POST /api/camera/sessions` dos veces devuelve el mismo `sessionId`; otro usuario recibe uno distinto. (`test_recharging_reuses_the_same_studio_session`)
- [x] **Automático - ángulo por celular:** dos celulares distintos reciben ángulos distintos; un celular que se reconecta conserva su ángulo. (`test_each_phone_gets_its_own_angle_and_keeps_it_on_reconnect`)
- [x] **Automático - desvincular cambia el código:** el panel recibe `session_rotated` con un `sessionId` nuevo; los celulares viejos reciben `session_ended` y no pueden volver a entrar. (`test_disconnecting_rotates_the_code_and_old_phones_cannot_come_back`)
- [x] **Automático - cierre de sesión:** `POST /api/auth/logout` termina el estudio y los celulares reciben `session_ended`. (`test_logout_ends_the_studio_and_disconnects_phones`)
- [x] **Manual - pantalla encendida (Android):** un celular vinculado en espera con bloqueo de pantalla a 15 segundos no se apaga, ni en modo cámara ni en espera.
- [ ] **Manual - pantalla encendida (iPhone):** pendiente de prueba con el ajuste de 15 segundos.
- [x] **Manual - recarga del inventario:** recargar la página mantiene el QR y los celulares conectados (`0/3` → `2/3` sin escanear otra vez).
- [x] **Manual - desvincular en celular real (Android):** el botón **Desvincular cámaras** genera un QR nuevo, el celular viejo queda bloqueado y el QR nuevo entra.
- [x] **Manual - cerrar sesión (Android):** al cerrar sesión en el panel, el celular muestra "Sesión cerrada" y no se reconecta solo.
- [x] **Manual - reemplazo de fotos sin recargar (Android):** al eliminar fotos y capturar nuevas, el panel y "ver fotos" muestran la foto nueva sin recargar.
- [ ] **Manual - desvincular y cerrar sesión (iPhone):** pendiente de prueba.
- [ ] **Captura y edición de fotos:** Botón *"Capturar fotos"* dispara los celulares; en edición solo permite **eliminar** fotos o **capturar** nuevas.

## 5. Bandeja de Cotizaciones (`/panel/cotizaciones`, `/panel/cotizaciones/:id`)
- [ ] **KPIs y filtros:** Muestra `Pendientes`, `En proceso (24h)`, `Confirmadas` y píldoras de los 5 estados + búsqueda + ubicación.
- [ ] **Paso a `en_proceso`:** Amarra `assignedSellerId`, inicia 24h y envía WhatsApp + PDF automáticamente (solo en `pendiente → en_proceso`).
- [ ] **Reenviar por WhatsApp:** Botón explícito en `en_proceso` reenvía el PDF actualizado sin duplicar envíos al guardar.
- [ ] **Confirmar compra:** Exige `addressedTo` + `shippingAddress`, pasa a `confirmada` (solo lectura), mantiene vigencia 24h y envía WhatsApp + PDF.
- [ ] **Marcar `vendida`:** Solo desde `confirmada`; detiene vigencia.
- [ ] **Cancelar (`cancelada`):** Manual antes de `confirmada` o automática por `pg_cron` al vencer 24h (actualiza bandeja vía `/ws/quotes` y libera stock).
