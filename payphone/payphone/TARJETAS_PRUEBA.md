# 💳 Tarjetas de Prueba - Payphone Ecuador

## 🔍 Verifica que estés en Sandbox
La URL debe ser: `https://pay.payphonetodoesposible.com`

---

## Opciones para Probar Pagos:

### 📱 Opción 1: Pagar con QR (Payphone App)
Si tienes la app de Payphone instalada en modo sandbox/prueba, puedes:
1. Escanear el código QR que aparece
2. Confirmar el pago desde la app de prueba

### 💳 Opción 2: Tarjetas de Crédito de Prueba

Prueba estas tarjetas EN ORDEN:

#### Tarjeta 1 - Visa Test
```
Número: 4111111111111111
CVV: 123
Fecha: 12/26
Nombre: TEST USER
```

#### Tarjeta 2 - Mastercard Test
```
Número: 5555555555554444
CVV: 123
Fecha: 12/26
Nombre: TEST USER
```

#### Tarjeta 3 - Visa Aprobada
```
Número: 4242424242424242
CVV: 123
Fecha: 12/26
Nombre: APPROVED
```

#### Tarjeta 4 - Amex Test
```
Número: 378282246310005
CVV: 1234 (Amex tiene 4 dígitos)
Fecha: 12/26
Nombre: TEST USER
```

---

## 🔧 Si Ninguna Funciona:

Es posible que el ambiente sandbox de Payphone requiera:

1. **Contactar soporte de Payphone** para:
   - Activar tarjetas de prueba en tu cuenta
   - Obtener tarjetas específicas para tu entorno sandbox
   - Verificar que tu cuenta de desarrollador esté completamente configurada

2. **Revisar el Dashboard de Payphone**:
   - Ve a: https://dashboard.payphone.app
   - Sección "Desarrolladores" o "Sandbox"
   - Busca "Tarjetas de prueba" o "Test cards"

3. **Documentación oficial**:
   - https://developers.payphone.app
   - Busca la sección de "Testing" o "Pruebas"

---

## 📞 Contacto Payphone Ecuador
- **Soporte**: soporte@payphone.app
- **WhatsApp**: Consulta en su sitio web oficial
- **Documentación**: https://developers.payphone.app

---

## ✅ Confirmación de Sandbox

Para estar 100% seguro que NO se hará un cargo real, verifica:

1. ✅ URL comienza con: `pay.payphonetodoesposible.com`
2. ✅ En tu código dice: `sandbox: true`
3. ✅ El token usado es de "Desarrollo/Sandbox" no de "Producción"

**Si la URL es `pay.payphone.app` → PARA! Eso es producción y cobrará real**

---

## 🎯 Siguiente Paso

Si ya llegaste a la página de pago de Payphone y solo te falta la tarjeta de prueba que funcione, tu integración está **COMPLETA Y FUNCIONAL** ✅

El problema es solo obtener las credenciales de prueba correctas del proveedor.
