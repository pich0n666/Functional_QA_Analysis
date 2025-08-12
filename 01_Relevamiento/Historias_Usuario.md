# Historias de Usuario

**HU-001 – Facturación por Lotes**
Como *usuario del área de facturación*, quiero *seleccionar múltiples pedidos y generar sus facturas en un solo proceso* para *reducir el tiempo y el esfuerzo en la emisión*.

**Criterios de Aceptación:**
- Seleccionar pedidos por rango de fechas, cliente o estado.
- Generar facturas separadas por cliente o agrupadas según configuración.
- Mostrar un resumen antes de confirmar.
- Registrar en el log del sistema la operación.

---

**HU-002 – Envío Automático de Facturas por WhatsApp**
Como *usuario del área de facturación*, quiero *enviar automáticamente las facturas generadas al WhatsApp de los clientes que hayan autorizado este canal*, para *agilizar la entrega del comprobante y mejorar la experiencia del cliente*.

**Criterios de Aceptación:**
- Integración con API oficial de WhatsApp Business.
- Enviar archivo PDF y mensaje editable.
- Validar que el cliente tenga marcado el campo “Autorización envío por WhatsApp”.
- Validar que el número tenga formato correcto.
- Registrar confirmación de envío y errores.
