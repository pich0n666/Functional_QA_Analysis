# Requisitos Funcionales y No Funcionales

## Requisitos Funcionales
1. El sistema debe permitir seleccionar múltiples pedidos para facturar en lote.
2. Debe existir filtro por rango de fechas, cliente y estado del pedido.
3. Mostrar un resumen previo antes de confirmar la facturación.
4. Integrarse con la API oficial de WhatsApp Business.
5. Solo enviar facturas a clientes que:
   - Hayan autorizado el envío por WhatsApp.
   - Tengan número válido registrado.
6. Registrar en log:
   - Fecha y hora de emisión.
   - Usuario que ejecutó la acción.
   - Estado del envío (éxito o error).

## Requisitos No Funcionales
1. Tiempo de respuesta: máximo 5 segundos por factura.
2. Seguridad: cifrado HTTPS en todas las comunicaciones con la API de WhatsApp.
3. Usabilidad: interfaz coherente con diseño actual del ERP.
4. Disponibilidad: funcionalidad disponible en horario laboral.
5. Escalabilidad: permitir aumento de volumen de pedidos sin degradar el rendimiento.
