# Análisis de Riesgos – Mejora ERP: Facturación por Lotes y Envío por WhatsApp

**Objetivo:**  
Identificar y evaluar posibles riesgos asociados a la implementación, y proponer medidas de mitigación.

---

## Matriz de Riesgos

| ID  | Riesgo                                                                  | Probabilidad | Impacto | Nivel  | Plan de Mitigación                                                                 |
|-----|-------------------------------------------------------------------------|--------------|---------|--------|-------------------------------------------------------------------------------------|
| R1  | Incompatibilidad con versiones antiguas del ERP                         | M            | A       | Alto   | Pruebas en ambiente de staging antes de producción                                  |
| R2  | Cambios en la API de WhatsApp Business                                  | M            | A       | Alto   | Contrato con proveedor oficial y revisión periódica de documentación                |
| R3  | Lentitud en facturación de lotes grandes                                | A            | M       | Alto   | Optimización de consultas y procesamiento en segundo plano                          |
| R4  | Clientes sin autorización para recibir por WhatsApp                     | M            | A       | Alto   | Validación obligatoria en ficha de cliente                                          |
| R5  | Número de WhatsApp inválido o inexistente                               | M            | M       | Medio  | Validación de formato antes del envío                                               |
| R6  | Error de envío por conexión inestable                                   | M            | M       | Medio  | Implementar reintentos automáticos y registro de fallos                             |
| R7  | Resistencia al cambio de usuarios internos                              | M            | M       | Medio  | Capacitación y manual de usuario                                                    |

---

**Conclusión:**  
Los principales riesgos están en la integración con WhatsApp y la validación de clientes autorizados. Se mitigarán con validaciones previas, pruebas exhaustivas y comunicación interna clara.
