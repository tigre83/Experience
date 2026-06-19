# AGENT EXPERIENCE — Middleware (Teams → AgentHub)

Es el mismo conector que usamos con DOC PIIA, pero apuntando al agente
**AGENT EXPERIENCE**. Solo cambian dos valores (el flow y el canal del agente nuevo).

## Pasos (igual que la vez pasada)

### 1. Subir a GitHub
1. Crea un repositorio nuevo en GitHub (por ejemplo `agent-experience-mw`).
2. Sube estos archivos: `index.js`, `package.json` y `.env.example`.
   (NO subas valores reales de contraseñas; esos van en Railway.)

### 2. Conectar Railway
1. En Railway: **New Project → Deploy from GitHub repo** y elige el repo que creaste.
2. Railway detecta Node y lo despliega solo (usa `npm start`).

### 3. Cargar las variables en Railway
En el servicio de Railway → pestaña **Variables**, agrega:

| Variable | De dónde sale |
|---|---|
| `CORTEX_BASE` | `https://agenthub.saludsa.com.ec` (la URL nueva de AgentHub). |
| `CORTEX_USER` | La misma del doc-piia. |
| `CORTEX_PASS` | La misma del doc-piia. |
| `BOT_APP_ID` | La misma del doc-piia si reusas el mismo bot de Teams; si es un bot nuevo, el App ID de ese bot en Azure. |
| `BOT_APP_PASSWORD` | El secret de ese bot en Azure. |
| `CORTEX_FLOW_ID` | **NUEVO** — el ID del flujo/agente AGENT EXPERIENCE. |
| `CORTEX_CHANNEL_ID` | **NUEVO** — el ID del canal de AGENT EXPERIENCE. |

### 4. Obtener la Webhook URL
Cuando Railway termine, te da una URL pública (algo como
`https://agent-experience-mw-production.up.railway.app`).
Tu **Webhook URL** es esa URL con `/api/messages` al final:

```
https://TU-URL-DE-RAILWAY/api/messages
```

Esa es la que registras en el bot de Teams (Azure Bot → Configuration → Messaging endpoint),
igual que hiciste con DOC PIIA.

### 5. Probar
- Abre `https://TU-URL-DE-RAILWAY/` en el navegador → debe responder
  `{"agent":"AGENT EXPERIENCE","status":"online"}`.
- Escríbele al bot en Teams y debe contestar usando la base de conocimiento AGENT EXPERIENCE.

## ¿Qué es lo único realmente nuevo?
`CORTEX_FLOW_ID` y `CORTEX_CHANNEL_ID` del agente AGENT EXPERIENCE. Son el equivalente a
los que pusiste para DOC PIIA, pero del agente nuevo. Si no los ubicas, manda una captura
de la pantalla donde configuraste el agente/canal en AgentHub y te señalo cuáles son.
