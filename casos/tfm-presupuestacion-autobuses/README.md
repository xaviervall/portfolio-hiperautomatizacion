# Trabajo final de máster · Automatización de la presupuestación en una empresa de autobuses

> Trabajo final del Máster en Agentes de IA e Hiperautomatización de Procesos (EBIS Business Techschool, 2025–2026).
> Autores: **Natalia Grech** y **Xavier Vall**.

## El problema

Una empresa de transporte discrecional de viajeros (transfers, excursiones y circuitos de varios días) vive de llenar las horas valle de su flota. Allí el presupuesto no es un trámite: **quien responde antes y mejor se lleva el servicio**.

Antes del proyecto, todo el proceso era manual y dependía de una sola persona:

- Cada presupuesto costaba **entre 15 y 40 minutos**, unas **146 horas al mes**.
- El cliente podía esperar **hasta 48 horas** la respuesta.
- Los presupuestos de varios días tenían una tasa de error estimada **del 5 al 10 %**.
- La oferta salía como texto en el cuerpo de un email, sin documento formal ni seguimiento del estado.

## La solución

Un sistema de extremo a extremo: desde que llega la solicitud (por email o por formulario web) hasta que el cliente recibe el presupuesto en PDF y lo acepta o lo rechaza.

```mermaid
flowchart LR
  EM[Email del cliente] --> CL[Agente clasificador<br/>Claude Haiku]
  FW[Formulario web] --> EX
  CL -->|NUEVO| EX[Agente extractor<br/>Claude Sonnet]
  CL -->|CAMBIO / OTROS| FIN[Fuera del flujo]
  EX --> AT[(Airtable<br/>peticiones y tramos)]
  AT --> CALC[Cálculo determinista<br/>tarifas + Google Maps]
  CALC --> HITL{¿Notas, extras<br/>o varios días?}
  HITL -->|Sí| REV[Revisión humana]
  HITL -->|No| PDF[PDF corporativo<br/>+ email al cliente]
  REV --> PDF
  PDF --> RESP[Acepta o rechaza<br/>con un botón]
  RESP --> ASIG[Asignación de<br/>conductor y vehículo]
```

Once flujos de n8n especializados, cada uno con una sola responsabilidad: orquestador, alta de cliente, alta de usuario interno, formulario web, datos para el formulario, cálculo, envío, respuesta del cliente, recordatorios, asignación de recursos y un flujo global de errores.

## Decisiones de diseño

- **La IA interpreta y el código calcula.** Los agentes solo clasifican el email y convierten el texto libre en JSON estructurado. El precio lo calculan reglas deterministas en n8n: cada euro del presupuesto se puede explicar con una regla y no depende de un modelo generativo.
- **Dos modelos según la tarea.** Claude Haiku clasifica cada email (tarea ligera y frecuente) y Claude Sonnet extrae la petición (texto desordenado, en cualquier idioma y con PDFs adjuntos).
- **Cero alucinación por diseño.** El extractor tiene prohibido inventar o deducir datos: si falta algo, el campo queda vacío y el sistema **pide al cliente que lo complete** con un formulario ya rellenado con lo que sí dijo.
- **Revisión humana por excepción.** Cinco puntos de control: alta de cliente nuevo, datos que faltan, alertas detectadas por la IA, extras de los servicios de varios días (dietas, alojamiento, segundo conductor) y una revisión general que se puede desactivar. Las peticiones limpias salen solas.
- **Distancias reales.** Cada petición se descompone en tramos y se calculan kilómetros, tiempos y horas de llegada con Google Maps, en lugar de estimarlos.
- **Cambio de stack con criterio.** La propuesta inicial era RPA con UiPath, el ERP del sector y PostgreSQL. Durante el desarrollo pasamos a n8n, Airtable y PDFKit porque se implementaba más rápido y costaba menos, sin perder rigor. Volver a una base de datos relacional y conectar el ERP quedan como evolución.

## Resultados

Validado de extremo a extremo con un kit de pruebas de cinco escenarios principales (transfers, servicios de un día, paradas intermedias, más de 55 plazas con varios vehículos y circuitos de tres días) y varios casos de excepción. Todos los casos pasaron.

| Indicador | Antes | Después |
| --- | --- | --- |
| Presupuesto sencillo | 15 min | ≤ 4 min de revisión (−73 %) |
| Presupuesto complejo | 40 min | ≤ 10 min (−75 %) |
| Carga mensual del proceso | ~146 h | ≤ 19 h (−75 %) |
| Tiempo de respuesta al cliente | hasta 48 h | < 15 min tras la aprobación |
| Presupuestos con PDF y estado trazable | 0 % | 100 % |
| Error de cálculo | 5–10 % en varios días | 0 % en las pruebas |

**Business case:** ahorro neto superior a **20.000 € al año**, retorno de la inversión en **unos 3,7 meses** y coste de herramientas inferior a **1.400 € al año**.

También hicimos una revisión de seguridad del servidor (cortafuegos, HTTPS, gestión de credenciales y enlaces no predecibles para los clientes) y aplicamos las mejoras antes de cerrar el proyecto.

## Stack

n8n · Claude API (Haiku y Sonnet) · Airtable · Google Maps Distance Matrix · PDFKit · Gmail · Telegram

## Qué no se publica

El entorno era de laboratorio y solo contenía datos de prueba. No se publican los flujos, los prompts completos ni las tarifas.
