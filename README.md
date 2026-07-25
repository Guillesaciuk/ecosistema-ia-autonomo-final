# Ecosistema de Automatización IA Autónomo
### Atención y Conversión de Leads para una Tienda Online (e-commerce)

**Entrega Final — Curso _AI Automation_ (Coderhouse)**
**Autor:** Guillermo Saciuk

---

## 📌 Resumen ejecutivo

Este proyecto es un **ecosistema de automatización autónomo** que atiende las consultas de los clientes de una tienda online y clasifica sus leads, con un **agente de IA** en el centro y un **control de calidad humano (Human-in-the-Loop)** obligatorio antes de contactar al cliente.

Un cliente escribe —normalmente con **varios mensajes cortos y encadenados**, como en la vida real—. El sistema los **agrupa (buffer)**, la IA los **interpreta, clasifica y redacta** una respuesta usando las directrices privadas de la marca (RAG), y **se detiene** esperando la aprobación de una persona. Recién con el visto bueno, la respuesta se **distribuye** por el canal correspondiente.

> **Todo el flujo fue construido y probado de punta a punta** en n8n + Airtable + Google Gemini + Gmail (envío real).

---

## 🔗 Enlaces obligatorios

Ver el archivo **[`links_obligatorios.txt`](links_obligatorios.txt)** — contiene:
- Link en **modo lectura** a la Base de Datos (Airtable)
- Link al **Dashboard de Control Ejecutivo** (Airtable Shared View)

---

## 📦 Entregables de este repositorio

| Archivo | Contenido | Criterio de rúbrica |
|---|---|---|
| [`01-Diagrama-de-Arquitectura.pdf`](01-Diagrama-de-Arquitectura.pdf) | Mapa visual completo del ecosistema (triggers, routers, APIs, nodos de IA, destino) | **1 — Mapa de Arquitectura** |
| [`02-Manual-de-Estructuras-de-Datos.pdf`](02-Manual-de-Estructuras-de-Datos.pdf) | Esquema de tablas vinculadas (Omni AI) + diccionario de datos + esquemas JSON | **2 — Estructuras de Datos** |
| [`03-Estrategia-de-Optimizacion-de-Costos.pdf`](03-Estrategia-de-Optimizacion-de-Costos.pdf) | Cuadro comparativo + matriz de modelos + 50% de ahorro con Batches/Caching | **3 — Optimización de Costos** |
| [`04-Malla-de-Seguridad-y-Resiliencia.pdf`](04-Malla-de-Seguridad-y-Resiliencia.pdf) | Minimización de datos + Error Handlers + justificación del HITL | **4 — Seguridad y Resiliencia** |
| [`workflow-ecosistema-n8n.json`](workflow-ecosistema-n8n.json) | Lógica del flujo (importable en n8n) | Lógica del Flujo |
| Capturas `*.png` | Evidencia del flujo en funcionamiento (ver sección "Capturas de evidencia") | Evidencias |

---

## 🏗️ Arquitectura (resumen)

```
Cliente (varios mensajes)
      │
   [Webhook / Gmail]  →  [Buffer: agrupa y espera]  →  [RAG: directrices de marca]
      │
   [Motor de IA — Gemini: clasifica + prioriza + redacta]  →  [Airtable: Estado "En Revisión"]
      │
   ⏸  PAUSA HUMANA (HITL) — una persona tilda "Aprobado por Humano" ✓
      │
   [Schedule] → [Filtro: ¿aprobado?]  ── SÍ ──▶ [Envío REAL por Gmail] → [Estado "Enviado"]
                                        └─ NO ──▶ [Retenido]
```
Con **rama de manejo de errores** que registra fallas (API caída o datos incompletos) en una tabla de auditoría.

**El "Cerebro" (Airtable)** — 5 tablas vinculadas: `Clientes` · `Consultas` · `Mensajes` · `Base de Conocimiento` · `Registro de Errores`.

---

## ✅ Evidencia de funcionamiento

El sistema fue sometido a un **test de estrés (>5 ejecuciones)** clasificando correctamente las 4 categorías:

| Consulta del cliente | Clasificó | Prioridad |
|---|---|---|
| "somos una empresa, queremos cotizar 50 monitores con factura A" | **Lead VIP** | Alta |
| "mi notebook no enciende, ¿tiene garantía?" | **Soporte Técnico** | Media |
| "me cobraron dos veces, quiero la devolución" | **Reclamo** | Alta |
| "¿hacen envíos a Córdoba? ¿cuánto tarda?" | **Consulta General** | Baja |

**Prueba del HITL:** con varias consultas en revisión, **solo las aprobadas por un humano se enviaron** (quedan en estado *Enviado*) y **el resto permaneció retenido** en *En Revisión* — el freno humano funcionando.

**Prueba del "Camino Infeliz":** una consulta sin contenido **no** invocó a la IA — se desvió a la ruta de error y registró _"datos incompletos"_.

---

## 🛠️ Stack técnico

- **Orquestación:** n8n (self-hosted en Docker) — ejecuciones sin costo.
- **Base de datos / "Cerebro":** Airtable (esquema generado con **Omni AI**).
- **Motor de IA:** Google Gemini (API gratuita) — con estrategia multi-modelo documentada.
- **Canal de entrada:** **Webhook** real (probado, dispara todo el flujo).
- **Canal de salida:** **Gmail real y funcionando** — nodo Gmail con **OAuth2**, probado de punta a punta: una vez aprobada la respuesta por el humano, el sistema **envía el email al cliente** y marca la consulta como **"Enviado"** en Airtable. La arquitectura contempla salida multicanal (Gmail / Slack / WhatsApp / Telegram); el canal **implementado y operativo** en esta entrega es **Gmail**.

---

## 📸 Capturas de evidencia

**1. Panel de Control (Dashboard) — pipeline en tiempo real por Estado**
![Dashboard](01-dashboard-panel-control.png)

**2. Tabla Consultas — clasificación IA, prioridad, respuesta, estado y aprobación HITL**
![Consultas](02-tabla-consultas-clasificadas.png)

**3. Base de Conocimiento (RAG) — directrices privadas que alimentan al agente**
![Base de Conocimiento](03-base-conocimiento-rag.png)

**4. Flujo n8n completo — 18 nodos, dos ramas (recepción/IA/HITL y distribución con envío real por Gmail), rutas de error**
![Workflow n8n](04-workflow-n8n-completo.png)

## 🎯 Mapeo a la rúbrica (5 criterios · 20% c/u)

1. **Mapa de Arquitectura del Sistema** → `01-Diagrama-de-Arquitectura.pdf`
2. **Manual Operativo de Estructuras de Datos** → `02-Manual-de-Estructuras-de-Datos.pdf`
3. **Estrategia de Optimización de Costos y Recursos** → `03-Estrategia-de-Optimizacion-de-Costos.pdf`
4. **Malla de Seguridad, Privacidad y Resiliencia** → `04-Malla-de-Seguridad-y-Resiliencia.pdf`
5. **Dashboard de Control Ejecutivo (Enlace Web)** → ver `links_obligatorios.txt`
