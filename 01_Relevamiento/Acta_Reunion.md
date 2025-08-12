# Acta de Reunión – Mejora ERP: Facturación por Lotes y Envío por WhatsApp con Autorización

**Fecha:** 11/08/2025  
**Lugar:** Videollamada – Plataforma Zoom  
**Participantes:**
- Juan Pérez – Gerente Comercial
- María López – Responsable de Facturación
- Carlos Fernández – Desarrollador Líder
- Marcos Soraire – Analista Funcional

## Objetivo de la reunión
Relevar requerimientos para implementar:
1. Facturación por lotes en el ERP.
2. Envío automático de facturas por WhatsApp **únicamente a clientes que lo hayan autorizado previamente**.

## Situación actual
El proceso de facturación es manual, factura por factura, lo que genera demoras y riesgo de errores.  
El envío de facturas se realiza por email, pero una parte de los clientes prefiere recibirlas por WhatsApp.

## Acuerdos
- La facturación por lotes permitirá seleccionar múltiples pedidos para emitir facturas en un solo proceso.
- El envío por WhatsApp se realizará **solo a clientes que hayan autorizado este canal** y tengan número válido registrado.
- El mensaje a enviar será editable antes de confirmarlo.
- El sistema registrará toda la actividad (envíos y errores) en un log.
- Se usará la API oficial de WhatsApp Business.

## Próximos pasos
1. Documentar historias de usuario.
2. Elaborar requisitos funcionales y no funcionales.
3. Diseñar casos de uso y diagramas de flujo.
