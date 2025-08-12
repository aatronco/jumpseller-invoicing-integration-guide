# jumpseller-invoicing-integration-guide
This is just a guide to integrate an invoicing system to Jumpseller

# Integración de Facturación con Jumpseller

Guía práctica, **estilo README de GitHub**, para integrar cualquier sistema de facturación externo con Jumpseller — desde el flujo **mínimo viable** con webhooks hasta una **App completa con OAuth** lista para la galería de aplicaciones.

> Esta guía complementa la documentación oficial:
> - [Crear una App en Jumpseller](https://jumpseller.com/support/apps/)
> - [Integración de sistemas de facturación](https://jumpseller.com/support/fulfillment-integration/)
> - [Documentación de API](https://jumpseller.com/support/api/)
> - [Documentación de Webhooks](https://jumpseller.com/support/webhooks/)

---

## Tabla de Contenidos
1. [Descripción general](#descripción-general)
2. [Rutas de implementación](#rutas-de-implementación)
3. [Requisitos previos](#requisitos-previos)
4. [Nivel 0 — Solo Webhooks (MVP)](#nivel-0--solo-webhooks-mvp)
5. [Nivel 1 — Webhooks + API para órdenes pendientes](#nivel-1--webhooks--api-para-órdenes-pendientes)
6. [Nivel 2 — App completa (OAuth2 + UI embebida)](#nivel-2--app-completa-oauth2--ui-embebida)
7. [Publicar documentos en Jumpseller](#publicar-documentos-en-jumpseller)
8. [Checklist de pruebas](#checklist-de-pruebas)
9. [Buenas prácticas operativas](#buenas-prácticas-operativas)
10. [Gift Cards y casos especiales](#gift-cards-y-casos-especiales)
11. [FAQ](#faq)
12. [Apéndice — Ejemplos y fragmentos de código](#apéndice--ejemplos-y-fragmentos-de-código)

---

## Descripción general

Tu integración de facturación tiene **un objetivo**: cuando se cree o actualice una orden en Jumpseller, **emitir una factura en tu sistema** y **registrar el documento resultante** en la orden dentro de Jumpseller. Una vez que el documento aparece en la orden (vía API), Jumpseller **envía un correo al cliente** y muestra la factura en la línea de tiempo.

Flujo mínimo:
- Recibir datos de la orden (vía [Webhooks](https://jumpseller.com/support/webhooks/))
- Crear factura en el sistema externo
- **POST** de los metadatos del documento a [`/orders/{id}/documents.json`](https://jumpseller.com/support/api/#tag/Documents)

Luego puedes evolucionar a polling/backfill y una App pública con OAuth.

---

## Rutas de implementación

- **Nivel 0 — Solo Webhooks (MVP):**
  - Disparar en **Order Paid** o en **Order Shipped** dependiendo del requierimiento del merchant.
  - Emitir factura de inmediato.
  - Postear factura a `/orders/{id}/documents.json`.
  - Ideal para una sola tienda.

- **Nivel 1 — Webhooks + API para backfill:**
  - Todo lo de Nivel 0, más un **job** programado que consulte [`GET /orders.json`](https://jumpseller.com/support/api/#tag/Orders) para encontrar órdenes sin factura y procesarlas.
  - Ideal para entornos productivos con resiliencia.

- **Nivel 2 — App completa (OAuth2 + UI embebida):**
  - Todo lo de Nivel 1, más autenticación [OAuth2](https://jumpseller.com/support/oauth-2/) y **UI embebida** dentro del Admin.
  - Requisito para publicar en la [galería de Apps](https://jumpseller.com/support/apps/).

---

## Requisitos previos

- Tienda Jumpseller con acceso Admin.
- Sistema de facturación externo con API y credenciales.
- Endpoint HTTPS público para webhooks (usa **ngrok** o similar para desarrollo).
- Lenguaje a elección (Node, Python, Ruby, etc.).
- Para Nivel 2: manejo del flujo **OAuth2 Authorization Code**.

---

## Nivel 0 — Solo Webhooks (MVP)

**Objetivo:** cuando Jumpseller actualiza una orden, emitir la factura y registrar el documento.

### 0.1 Configurar el Webhook
Crear webhook de **Order Paid** u **Order Shipped** apuntando a tu integración:
- Tema: `order/Paid`
- URL: `https://tu-dominio.com/webhooks/orders`
- Método: `POST`

En desarrollo:
```bash
ngrok http 3000
```
Usa la URL pública de ngrok para el webhook.

### 0.2 Procesar el Webhook
1. Parsear el JSON recibido.
2. Validar autenticidad (token compartido).
3. Evitar duplicados con `order.id`.
4. Emitir factura en tu ERP.
5. Postear documento a Jumpseller (ver sección de publicación).

---

## Nivel 1 — Webhooks + API para órdenes pendientes

**Objetivo:** resiliencia ante fallos o pérdida de webhooks.

### 1.1 Job programado
Ejecutar periódicamente (cada hora/día):
1. Llamar a [`GET /orders.json`](https://jumpseller.com/support/api/#tag/Orders) filtrando por fecha o estado reciente.
2. Detectar órdenes sin documento en tu ERP o en Jumpseller.
3. Emitir factura y postearla.

---

## Nivel 2 — App completa (OAuth2 + UI embebida)

**Objetivo:** que cualquier comerciante pueda instalarla y publicarla en la galería.

### 2.1 Registrar la App
En **Admin → Apps**, registrar tu aplicación ([guía aquí](https://jumpseller.com/support/apps/)). Guarda el **APP ID** y **APP SECRET**.

### 2.2 Flujo OAuth2
- Solicitar autorización con scopes mínimos: `read_orders`, `write_orders`.
- Intercambiar `code` por `access_token` y guardarlo por tienda.

### 2.3 UI embebida
Mostrar dentro del Admin:
- Estado de conexión con el ERP.
- Configuración de auto-facturación y backfill.
- Acciones manuales de emisión.

### 2.4 Publicación
Enviar a [marketing@jumpseller.com](mailto:marketing@jumpseller.com) con los assets y requisitos de la [guía de publicación](https://jumpseller.com/support/apps/).

---

## Publicar documentos en Jumpseller

**Endpoint:**
[`POST /orders/{id}/documents.json`](https://jumpseller.com/support/api/#tag/Documents)

Ejemplo:
```bash
curl -X POST \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "document": {
      "type": "invoice",
      "external_id": "INV-2025-000123",
      "url": "https://erp.example.com/invoices/INV-2025-000123.pdf",
      "notes": "Auto emitida al marcar como pagada"
    }
  }' \
  "https://api.jumpseller.com/v1/orders/123456789/documents.json"
```

Efecto: el cliente recibe un email con la factura adjunta/enlace.

---

## Checklist de pruebas

- Webhook recibe datos reales.
- No hay facturas duplicadas por misma orden.
- Documento aparece en la orden.
- Cliente recibe email con enlace.
- Manejo de cancelaciones → nota de crédito.
- Gift Cards con IVA 0.

---

## Buenas prácticas operativas

- Idempotencia por `order.id` + `document.type`.
- Retries con backoff.
- HTTPS obligatorio.
- Validar origen del webhook.
- Logs correlacionados por `order.id`.

---

## Gift Cards y casos especiales

- `type = 'gift_card'` → IVA 0.
- Si `order.gift_cards_amount > 0` agregar nota en factura.

---

## FAQ

**¿Necesito OAuth para integración privada?** No, basta token de tienda. Para publicar, sí es obligatorio.

**¿Quién envía el email al cliente?** Jumpseller, tras registrar el documento vía API.

---

## Apéndice — Ejemplos y fragmentos de código

Ver documentación de [API](https://jumpseller.com/support/api/), [Webhooks](https://jumpseller.com/support/webhooks/) y [Apps](https://jumpseller.com/support/apps/) para detalles completos.

