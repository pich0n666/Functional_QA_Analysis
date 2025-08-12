# Casos de Uso – Mejora ERP: Facturación por Lotes y Envío por WhatsApp

## UC-001: Facturar pedidos en lote

**Actor Principal:** Usuario de Facturación  
**Descripción:** Permite seleccionar múltiples pedidos para facturar en un solo proceso.  
**Precondición:** El usuario debe estar autenticado y con permisos para facturar.  

**Flujo Principal:**  
1. El usuario accede a la pantalla de facturación por lotes.  
2. Aplica filtros para buscar pedidos (fecha, cliente, estado).  
3. Selecciona uno o más pedidos.  
4. El sistema muestra un resumen de facturas a generar.  
5. El usuario confirma la facturación.  
6. El sistema genera las facturas y actualiza el estado de los pedidos.  
7. El sistema registra la operación en el log.  

**Flujos Alternativos:**  
- 3a. Si no hay pedidos seleccionados, el sistema muestra mensaje de alerta.  
- 6a. Si ocurre un error al generar alguna factura, el sistema informa y permite reintentar o cancelar.  

**Flujos de Excepción:**  
- 2a. Si la búsqueda no devuelve resultados, mostrar mensaje “No se encontraron pedidos”.  
- 6b. Si falla la conexión con la base de datos durante la facturación, cancelar operación y mostrar error.  

**Postcondiciones:**  
- Se generan las facturas correspondientes a los pedidos seleccionados.  
- El estado de los pedidos se actualiza a “Facturado”.  
- Se registra en el log la operación con detalles (usuario, fecha, cantidad facturas).  

---

## UC-002: Enviar factura por WhatsApp (solo clientes autorizados)

**Actor Principal:** Sistema (proceso automático tras facturación)  
**Descripción:** Envía automáticamente la factura por WhatsApp a clientes autorizados.  
**Precondición:** La factura debe estar generada y el cliente debe tener autorización y número válido.  

**Flujo Principal:**  
1. Tras generar la factura, el sistema verifica si el cliente tiene autorización para envío por WhatsApp.  
2. Si está autorizado, el sistema genera el mensaje con el PDF adjunto.  
3. El usuario puede editar el mensaje antes del envío.  
4. El sistema envía el mensaje vía API WhatsApp Business.  
5. El sistema registra el resultado del envío (éxito o error).  

**Flujos Alternativos:**  
- 1a. Si el cliente no está autorizado, el sistema no envía el mensaje y registra esta condición.  
- 4a. Si falla el envío, el sistema realiza reintentos automáticos y alerta al usuario si persiste el error.  

**Flujos de Excepción:**  
- 4b. Si la conexión con la API de WhatsApp se pierde durante el envío, el sistema intenta reconectar y reintentar el envío.  
- 5a. Si el número de WhatsApp es inválido, el sistema registra el error y notifica al usuario.  

**Postcondiciones:**  
- El mensaje con la factura es enviado solo a clientes autorizados.  
- El sistema actualiza el log con el estado del envío.  
- En caso de error, el sistema notifica y guarda el detalle para seguimiento.  

