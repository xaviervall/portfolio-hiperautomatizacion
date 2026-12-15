# Cotizador automático de memorias de obra

> Herramienta interna que he construido para mi propia actividad como agente comercial: represento a fabricantes de puertas y armarios (Grupo Unidoors) y preparo las ofertas que piden constructoras e instaladores.
> Sin tarifas, catálogos ni datos de clientes: este caso explica el proceso y la solución.

## El problema

Una constructora o un instalador envía por email una **memoria de obra**: un documento con decenas de partidas de puertas, armarios, cercos y tapetas, escrito cada uno a su manera, en castellano o catalán. Convertirla en una oferta exigía leerla entera, interpretar cada partida, buscar cada concepto en las tarifas del fabricante y montar la oferta a mano.

**Unos 45 minutos por oferta**, con riesgo de errores de transcripción y varias ofertas por semana.

## La solución

```mermaid
flowchart LR
  E[Email con memoria de obra] -->|etiqueta en Gmail| N8N[n8n]
  N8N -->|extracción estructurada| LLM[Claude<br/>agentes con salida JSON]
  LLM --> R[Reglas de la casa<br/>y detección de dudas]
  R -->|dudas| OP[Comercial<br/>revisión por email]
  OP -->|respuestas| R
  R --> X[Plantilla Excel<br/>que cotiza sola]
  X --> PDF[Oferta en PDF y Excel<br/>LibreOffice en Docker]
  PDF --> OP
```

1. **Entrada**: etiqueto el email en Gmail y n8n lo recoge.
2. **Extracción con IA**: agentes de Claude leen la memoria y devuelven cada partida como datos estructurados (tipo de puerta, medidas, acabados, herrajes, unidades), con un esquema JSON validado.
3. **Reglas de negocio**: lo que la memoria no dice se completa con las reglas de la casa (por ejemplo, cuántos pernios lleva una hoja según su grosor y su ancho, o qué ancho de cerco va con cada tabique). Cada supuesto queda anotado en un apartado «He interpretado» para que lo revise.
4. **Dudas, no inventos**: si falta un dato que cambia el precio, el sistema me pregunta por email en lugar de suponer. Es el punto de revisión humana del proceso.
5. **Cálculo en Excel, no en la IA**: los datos se escriben en las hojas de entrada de una plantilla; el precio lo calculan **fórmulas nativas de Excel** sobre las tarifas del fabricante. La IA nunca pone precios.
6. **Oferta**: un servicio con LibreOffice sin interfaz en Docker recalcula la plantilla y genera la oferta en PDF y en Excel para el cliente, con las opciones de precio aparte en su propio bloque.

## Resultado

- **De 45 a 5 minutos por oferta (−89 %)**, sin errores de transcripción.
- Paso de transcribir a **revisar**: compruebo los supuestos, contesto las dudas y envío la oferta.

## Decisiones técnicas

- **Separar lo que hace la IA de lo que hace el cálculo.** La IA interpreta texto libre; el precio sale de fórmulas auditables. Así una tarifa nueva no obliga a tocar prompts.
- **Validación contra la realidad.** Las hojas de cálculo se validaron contra ofertas hechas a mano y contra la tarifa completa del fabricante (por ejemplo, los 356 armarios completos de una tarifa).
- **Avisos por línea.** Cada línea lleva una columna de aviso cuando no es fabricable o faltan datos, en lugar de dar un precio equivocado.
- **Baterías de pruebas** versionadas para los extractores, las reglas y el formato de la oferta.

## Tecnología

`n8n` · `Claude API` · `Gmail API` · `Excel` · `Python` · `LibreOffice (UNO)` · `Docker`

[Volver al portfolio](../../README.md)
