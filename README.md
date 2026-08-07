# Buenas Burgas Web

Sistema web de pedidos para hamburgueseria con:
- Catalogo de hamburguesas.
- Personalizacion por item: sumar o restar carnes, sin sal, salsas y notas.
- Combo por item: agrega papas + bebida.
- Filtros de menu por texto, categoria y precio.
- Selector de entrega: envio o retiro en local.
- Checkout con dos flujos:
  - Mercado Pago: el pedido entra a cocina cuando se aprueba el pago.
  - Efectivo: el pedido entra directo como pendiente de cobro.
- Panel de cocina para gestionar estados.

## 1. Instalacion

```bash
npm install
```

## 2. Configuracion

1. Copia `.env.example` a `.env`.
2. Completa al menos:
- `ADMIN_TOKEN`
- `MP_ACCESS_TOKEN` (si usas Mercado Pago)

Si usas webhook de Mercado Pago en local, `BASE_URL` debe ser publica (por ejemplo con ngrok o cloudflared).

## 3. Ejecutar

```bash
npm run start
```

App cliente: `http://localhost:3000/`
Panel cocina: `http://localhost:3000/cocina`

## 4. Flujo de pedidos

1. Cliente arma pedido desde web.
2. Cliente puede elegir envio o retiro.
3. Cliente puede elegir combo por hamburguesa.
4. Si elige `Efectivo`, el pedido queda `pending_cash` y aparece en cocina.
5. Si elige `Mercado Pago`, se genera un checkout:
- El pedido queda `awaiting_payment`.
- Al webhook recibir pago `approved`, el pedido pasa a `paid` y aparece en cocina.

## 5. API principal

- `GET /api/menu`
- `POST /api/orders`
- `POST /api/payments/webhook`
- `GET /api/kitchen/orders?token=...`
- `PATCH /api/kitchen/orders/:id/status`

## 6. Notas de produccion

- Agregar autenticacion real para panel cocina.
- Verificar firma del webhook de Mercado Pago.
- Mover imagenes a CDN propio o assets locales.
- Implementar tests de integracion.
