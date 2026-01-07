# 💳 Integración Payphone - Pasarela de Pago

Aplicación web simple para integrar pagos con Payphone en modo prueba (sandbox).

## 📋 Contenido

- `index.html` - Página principal con botón de pago
- `response.html` - Página de confirmación y respuesta del pago
- `README.md` - Este archivo de documentación

## 🚀 Guía de Uso

### 1. Configurar las Credenciales

Abre el archivo `index.html` y actualiza la sección de configuración con tus datos de Payphone:

```javascript
const CONFIG = {
    // Token de tu cuenta de desarrollador Payphone
    token: 'TU_TOKEN_AQUI',  // ⬅️ Coloca tu token aquí
    
    // Información del comercio
    storeId: 'TU_STORE_ID_AQUI',  // ⬅️ Coloca tu Store ID aquí
    
    // URLs de respuesta
    responseUrl: window.location.origin + '/response.html',
    cancellationUrl: window.location.origin + '/index.html',
    
    // Modo de prueba
    sandbox: true  // true = modo prueba, false = producción
};
```

**Importante:** También actualiza el `token` en `response.html` con el mismo valor.

### 2. Ejecutar la Aplicación

Tienes varias opciones:

#### Opción A: Servidor Python (Recomendado)
```bash
# Python 3
python -m http.server 8000

# Abre en el navegador
http://localhost:8000
```

#### Opción B: Live Server en VS Code
1. Instala la extensión "Live Server"
2. Click derecho en `index.html` → "Open with Live Server"

#### Opción C: Abrir directamente
Simplemente abre `index.html` en tu navegador (puede tener limitaciones con CORS)

### 3. Probar el Pago

1. Abre la aplicación en tu navegador
2. Verifica que muestre el producto de prueba ($10.00)
3. Click en "💳 Pagar con Payphone"
4. Serás redirigido a la página de pago de Payphone
5. Completa el pago con datos de prueba
6. Regresarás a `response.html` con la confirmación

## 🧪 Datos de Prueba Payphone

Para el modo sandbox, usa estos datos de prueba:

### Tarjetas de Prueba
```
Tarjeta de Crédito Exitosa:
- Número: 4111111111111111
- CVV: 123
- Fecha: Cualquier fecha futura

Tarjeta Declinada:
- Número: 4000000000000002
- CVV: 123
- Fecha: Cualquier fecha futura
```

### Códigos de Estado
- `3` - Pago exitoso ✅
- `2` - Pago pendiente ⏳
- `9` - Pago cancelado ❌
- Otros - Pago rechazado ❌

## 📊 Verificar las Respuestas

### Consola del Navegador
Abre las Herramientas de Desarrollo (F12) y ve a la pestaña "Console" para ver:

- 🚀 Inicio del proceso de pago
- 📦 Datos enviados a Payphone
- 📥 Respuesta del API
- ✅ Link de pago generado
- 🔍 Verificación de estado

### Página de Respuesta
Después del pago, `response.html` mostrará:

- Estado del pago (exitoso, pendiente, cancelado)
- Detalles de la transacción
- IDs de referencia
- Respuesta completa en formato JSON

## 🔧 Personalización

### Cambiar el Monto
En `index.html`, modifica:

```javascript
const pagoInfo = {
    amount: 10.00,           // ⬅️ Monto total
    amountWithoutTax: 8.93,  // ⬅️ Monto sin impuestos
    tax: 1.07,               // ⬅️ Impuestos
    // ... otros campos
};
```

### Cambiar el Producto
Edita el HTML en `index.html`:

```html
<div class="producto">
    <div class="producto-nombre">Tu Producto</div>
    <div class="producto-descripcion">Tu descripción</div>
    <div class="producto-precio">$XX.XX</div>
</div>
```

## 📝 Estructura de la Solicitud

La aplicación envía estos datos a Payphone:

```json
{
  "amount": 10.00,
  "amountWithoutTax": 8.93,
  "amountWithTax": 0,
  "currency": "USD",
  "clientTransactionId": "TRX-1234567890",
  "responseUrl": "http://localhost:8000/response.html",
  "cancellationUrl": "http://localhost:8000/index.html",
  "storeId": "TU_STORE_ID",
  "tax": 1.07,
  "service": 0,
  "tip": 0,
  "reference": "REF-1234567890"
}
```

## 📥 Estructura de la Respuesta

Payphone devuelve:

```json
{
  "transactionId": "123abc",
  "payWithCard": "https://pay.payphone.../checkout/...",
  "statusCode": 3,
  "amount": 10.00,
  "phoneNumber": "0999999999"
}
```

## 🔍 Debugging

Si algo no funciona:

1. **Verifica la Consola:** Abre F12 → Console para ver errores
2. **Revisa las Credenciales:** Asegúrate de que `token` y `storeId` sean correctos
3. **Modo Sandbox:** Confirma que `sandbox: true` esté activo
4. **CORS:** Si hay errores CORS, usa un servidor local (Python, Live Server)
5. **URLs:** Asegúrate de que `responseUrl` y `cancellationUrl` sean accesibles

## 📚 Endpoints de Payphone

### Modo Sandbox (Pruebas)
- Prepare: `https://pay.payphonetodoesposible.com/api/button/Prepare`
- Confirm: `https://pay.payphonetodoesposible.com/api/button/V2/Confirm`

### Modo Producción
- Prepare: `https://pay.payphone.app/api/button/Prepare`
- Confirm: `https://pay.payphone.app/api/button/V2/Confirm`

## 🔐 Información Requerida de tu Cuenta Payphone

Para completar la configuración necesitas:

1. **Token de Autenticación** - Tu API token de desarrollador
2. **Store ID** - ID de tu tienda/comercio
3. **Modo Sandbox** - Habilitado en tu cuenta de desarrollador

## ⚠️ Consideraciones Importantes

- 🔒 **Seguridad:** En producción, maneja el token en el backend, no en el frontend
- 💰 **Montos:** Deben coincidir: `amount = amountWithoutTax + tax + service + tip`
- 🌐 **URLs:** Deben ser públicas y accesibles para las redirecciones
- 📱 **Responsive:** La aplicación está optimizada para móviles y escritorio

## 🎯 Flujo Completo del Pago

```
1. Usuario click en "Pagar con Payphone"
   ↓
2. App llama a Payphone API /Prepare
   ↓
3. Payphone responde con link de pago
   ↓
4. Usuario es redirigido al checkout de Payphone
   ↓
5. Usuario completa el pago
   ↓
6. Payphone redirige a response.html con parámetros
   ↓
7. App llama a Payphone API /Confirm para verificar
   ↓
8. Se muestra el resultado al usuario
```

## 🆘 Soporte

- Documentación Payphone: https://developers.payphone.app
- Portal de Desarrollador: https://dashboard.payphone.app

## 📄 Licencia

Este es un proyecto de ejemplo para fines educativos.

---

**¡Listo para procesar pagos con Payphone! 🚀**

Si tienes preguntas, revisa la consola del navegador (F12) donde se registran todos los pasos del proceso.
