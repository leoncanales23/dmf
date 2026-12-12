# Klap Checkout Flex para DMF Academy

Worker independiente del de Mercado Pago (`workers/dmf-payments`), que no se modifica.
Arquitectura completa y plan de sandbox: [`docs/IMMERSIVE_COMMERCE.md`](../../docs/IMMERSIVE_COMMERCE.md).

| Entorno | Worker | Secret de Klap |
|---|---|---|
| Producción | `dmf-klap-payments` | `KLAP_API_KEY_PRODUCTION` |
| Sandbox | `dmf-klap-payments-sandbox` | `KLAP_API_KEY_SANDBOX` |

Si un Worker ve la clave del otro entorno, responde `503 klap-not-configured` y no llama a Klap.

## Datos oficiales (Manual de Integración Klap Checkout FLEX v1.4, 05/09/2025)

| | Sandbox | Producción |
|---|---|---|
| API de órdenes (POST, header `Apikey`) | `https://api-pasarela-sandbox.mcdesaqa.cl/payment-gateway/v1/orders` | `https://api.pasarela.multicaja.cl/payment-gateway/v1/orders` |
| `KLAP_API_BASE` | `https://api-pasarela-sandbox.mcdesaqa.cl/payment-gateway/v1` | `https://api.pasarela.multicaja.cl/payment-gateway/v1` |
| Script Checkout Flex (`DMF_KLAP_FLEX_SDK_URL`) | `https://sandbox.mcdesaqa.cl/pagos/checkout-flex/v1/main.min.js` | `https://klap.cl/pagos/checkout-flex/v1/main.min.js` |

La respuesta de creación trae `order_id`; el navegador abre el pago con `KLAP_FLEX.init({ orderId })`.
La clave de producción la entrega Klap después de enviar a integracionweb@klap.cl la evidencia de una orden
pagada en sandbox por cada medio de pago y de la notificación exitosa al webhook (header `Apikey` verificado).

## Rutas

| Método | Ruta | Uso |
|---|---|---|
| POST | `/create-order` | ID token Firebase + `{ productId }` → orden en Klap → `{ provider, purchaseId, checkoutUrl, checkoutConfig }` |
| POST | `/webhook/klap/confirm` | notificación de pago confirmado |
| POST | `/webhook/klap/reject` | notificación de pago rechazado |
| GET | `/check-status?purchaseId=` | estado universal + `enrolled`, reconcilia contra Klap si hace falta |
| GET | `/health` | `configured: true/false`, sin secretos |

## Antes del primer despliegue sandbox

1. Confirmar en developers.klap.cl la URL base, el esquema de creación de orden
   (`buildOrderRequest` en `src/klap.js`), la ruta de consulta y los nombres de estado.
2. ~~Definir los montos CLP en `src/catalog.js`~~ → hecho: USD × 1.000 − 10 (Starter $99.990 de lanzamiento,
   Pro $496.990, Elite $996.990, Labels $79.990). Ver `docs/IMMERSIVE_COMMERCE.md` §5.1.
3. Configurar:

```bash
cd workers/dmf-klap-payments
npx wrangler secret put KLAP_API_KEY_SANDBOX --env sandbox
npx wrangler secret put DMF_FIREBASE_PRIVATE_KEY --env sandbox
npx wrangler secret put DMF_FIREBASE_WEB_API_KEY --env sandbox
# KLAP_API_BASE (y KLAP_ORDER_PATH si no es /orders) como vars del env sandbox
npx wrangler deploy --env sandbox
```

Nunca cargues `KLAP_API_KEY_PRODUCTION` en el env sandbox ni al revés.

## Tests

```bash
node workers/dmf-klap-payments/test/klap.test.mjs
node workers/dmf-klap-payments/test/worker.test.mjs
```

Los tests ejercitan el Worker real (`route`) contra un Firestore, Firebase Auth y Klap simulados a nivel HTTP:
creación de orden, producto inválido, manipulación de precio, entornos cruzados, autenticación de webhook,
monto/referencia alterados, webhooks duplicados y concurrentes, rechazo, reembolso y reconciliación.
