# enkoria · Asistentes con IA por WhatsApp y voz para eventos y hoteles

> Producto propio de IA4Pymes, en producción desde octubre de 2026.
> Este caso explica el problema, la arquitectura y las decisiones técnicas. El código del producto no es público.

**enkoria** es un mismo "cerebro" conversacional con dos productos encima:

- **enkoria Events**: el asistente de una feria o fiesta popular. El visitante escanea un QR, habla por WhatsApp y el asistente le responde sobre horarios, actividades, expositores, cómo llegar o dónde comer cerca. El organizador lo prepara desde un panel web sin saber nada de IA.
- **enkoria Hotels**: un conserje virtual por voz (un dispositivo en la habitación) y por WhatsApp, que atiende peticiones, crea avisos para el personal y responde con la información del hotel.

---

## enkoria Events

### El problema

Un organizador de eventos (una cámara de comercio, un ayuntamiento) recibe siempre las mismas preguntas: a qué hora empieza, dónde está tal parada, dónde aparcar, si hay lavabos. Contestarlas no escala y la información está repartida entre PDFs, webs y la cabeza del organizador.

### Qué hace

- **Asistente de visitantes por WhatsApp**: entiende texto y notas de voz, responde en el idioma del visitante y cita la información del evento (programa, documentos y webs que sube el organizador).
- **Información de alrededor**: aparcamientos, farmacias, restaurantes y transporte, con búsqueda de sitios cercanos y valorados en Google Maps.
- **Panel del organizador**: datos del evento, actividades (gratuitas, de pago o solo informativas), ubicaciones en el mapa, documentos, avisos a los visitantes y una pestaña «Qué falta» que dice qué completar y en qué orden.
- **Expositores y patrocinadores**: cada expositor rellena su ficha desde un enlace, tiene su propio asistente (web y WhatsApp) y puede responder a los visitantes.
- **Reto del asistente**: un concurso con misiones sencillas para que los visitantes descubran el asistente, con premios que configura el organizador.
- **Conector MCP**: el organizador puede preparar el evento hablando con Claude. Todo lo que propone la IA queda pendiente hasta que el organizador lo aprueba en el panel.

### Arquitectura

```mermaid
flowchart LR
  V[Visitante<br/>WhatsApp] -->|mensaje / nota de voz| META[WhatsApp Cloud API]
  META -->|webhook firmado| GW[Pasarela propia<br/>firma, límites, plantillas]
  GW --> N8N[n8n en modo cola<br/>principal + trabajadores + Redis]
  N8N -->|function calling| LLM[Gemini Flash<br/>+ respaldo Flash-Lite]
  N8N --> DB[(PostgreSQL 16<br/>+ pgvector)]
  N8N --> MAPS[Google Maps Places]
  ORG[Organizador] --> PANEL[Panel web<br/>Node.js / Express]
  PANEL --> DB
  CLAUDE[Claude + conector MCP<br/>OAuth 2.1] -->|propuestas| PANEL
  N8N -->|respuesta| GW --> META --> V
```

- **Orquestación**: n8n autoalojado con más de 90 flujos activos, en **modo cola** (proceso principal, trabajadores y Redis) sobre PostgreSQL.
- **IA**: Gemini con **llamada a herramientas** (buscar en la información del evento, actividades, ubicaciones, sitios cercanos, reto…), salida estructurada, un paso de revisión de la respuesta y un **modelo de respaldo** si el principal falla.
- **RAG**: documentos y webs del evento troceados y vectorizados en **pgvector**, separados por organización (multicliente).
- **WhatsApp**: migración de un proveedor no oficial a la **API oficial de Meta** con una pasarela propia que verifica la firma, gestiona la ventana de 24 h y las plantillas aprobadas, y respeta el límite diario de conversaciones (las emergencias nunca esperan).
- **Paneles**: Node.js + Express + EJS, con sesiones en PostgreSQL, 2FA por WhatsApp y limitación de peticiones.
- **Infraestructura**: Docker Compose en un VPS de Hetzner, nginx con Let's Encrypt y copias de seguridad antes de cada despliegue.

### Decisiones técnicas destacadas

- **Pruebas de carga antes del primer evento.** Monté un entorno aislado (copia de n8n, base de datos y panel, sin acceso a internet) con imitaciones de Meta y de Gemini y un simulador de visitantes. Resultado: el cuello de botella era n8n, no la IA. Tras pasar a modo cola, el servidor aguanta **picos de 100 visitantes simultáneos sin pérdidas** y 300 sin perder ningún mensaje, aunque con respuestas más lentas.
- **Elegir modelo con datos, no a ojo.** Comparé modelos con las mismas conversaciones reales: el modelo ligero respondía bien en castellano pero fallaba al traducir al catalán, así que las traducciones se quedaron en el modelo completo y el ligero pasó a ser solo el respaldo.
- **Coste medido en un evento real.** En el primer evento con público (Mercat de Nadal de la Cambra de Comerç de Valls, diciembre de 2026) medí el coste variable: **unos 12 céntimos por visitante** entre IA y WhatsApp. El coste de WhatsApp superó al de la IA, y el 92 % del coste de IA era la entrada de la llamada principal: ahí está la siguiente optimización (caché explícita).
- **Un HTTP 200 no prueba nada.** Varios fallos reales solo aparecieron leyendo el contenido de las respuestas: un cambio en la API de Gemini devolvía un error que el flujo convertía en una respuesta genérica de "no tengo ese dato". Desde entonces, cada cambio se verifica con conversaciones reales de punta a punta.
- **La IA propone, la persona decide.** El conector MCP nunca escribe directamente en el asistente: crea propuestas que el organizador aprueba. Lo mismo con los datos de los expositores.

---

## enkoria Hotels

### Qué hace

- **Conserje por voz en la habitación**: un dispositivo ESP32-S3 con micrófono y pantalla. El huésped pulsa y habla; el sistema transcribe, decide y responde con voz.
- **Acciones reales, no solo respuestas**: crear un aviso de avería, pedir servicio de habitaciones, programar un despertador, pedir salida tardía o pasar con una persona. Cada aviso llega por WhatsApp al empleado de guardia que cubre esa habitación.
- **WhatsApp antes y durante la estancia**, con la misma memoria de conversación que el dispositivo.
- **Base de conocimiento del hotel** (cartas, normas, horarios) con RAG, que el propio hotelero mantiene desde su panel.
- **Emergencias**: mensaje hablado a todas las habitaciones con confirmación.

### Arquitectura

```mermaid
flowchart LR
  D[Dispositivo ESP32-S3<br/>pulsar para hablar] -->|audio + firma HMAC| N8N[n8n]
  H[Huésped<br/>WhatsApp] --> N8N
  N8N --> STT[Voz a texto]
  N8N -->|function calling| LLM[Gemini]
  N8N --> TTS[Texto a voz]
  N8N --> DB[(PostgreSQL 16<br/>+ pgvector)]
  N8N -->|aviso| G[Empleado de guardia<br/>WhatsApp]
  HOT[Hotelero] --> PANEL[Panel del hotel]
  PANEL --> DB
  PMS[PMS del hotel] -.->|API canónica| N8N
```

### Decisiones técnicas destacadas

- **Seguridad del dispositivo**: cada dispositivo genera su propio secreto al registrarse (trust on first use) y firma cada petición con **HMAC-SHA256 y marca de tiempo** (ventana de 5 minutos contra repeticiones, comparación en tiempo constante).
- **Actualizaciones remotas del firmware (OTA)** con vuelta atrás automática si la nueva versión falla.
- **Privacidad desde el diseño**: los datos de la estancia se purgan al hacer la salida, auditorías de ciberseguridad y RGPD, y separación estricta entre hoteles.
- **Integración con PMS** mediante una API canónica propia, independiente del fabricante del PMS.
- **Piloto** en el hotel El Camí de Cambrils.

---

## Tecnología

`n8n` · `PostgreSQL 16` · `pgvector` · `Redis` · `Gemini` · `Claude` · `MCP` · `WhatsApp Cloud API` · `Google Maps Places` · `Node.js` · `Express` · `Docker` · `nginx` · `ESP32-S3` · `Arduino`

[Volver al portfolio](../../README.md)
