# Huellelhue Marketing Flow 

**Panel web multi-empresa para gestión comercial, campañas, leads, contenido e integración asistida con IA.**

- **Demo online:** https://huellelhue-agent.onrender.com/panel/
- **Estado:** MVP / Demo portfolio
- **Tipo de proyecto:** Aplicación web backend-first
- **Stack principal:** FastAPI, PostgreSQL, SQLAlchemy async, Alembic, Jinja2, Docker y Render

---

## 1. Resumen del proyecto

**Huellelhue Marketing Flow** es una plataforma web MVP diseñada para centralizar la operación comercial y de marketing de una o más empresas desde un panel único.

El sistema permite gestionar empresas, leads, campañas, contenido, archivos, configuraciones de marketing, módulos visuales, campañas inteligentes y preparación de integraciones con Telegram e IA generativa.

Aunque el proyecto incluye módulos llamados “agentes”, “autopilot” y “marketing IA”, actualmente no se presenta como un agente autónomo completo. Su funcionamiento principal corresponde a una plataforma web con flujos controlados por el backend, donde la IA se integra como apoyo para generación de contenido, investigación, recomendaciones o preparación de piezas comerciales.

---

## 2. Problema que resuelve

Cuando una operación comercial administra distintas empresas, campañas o canales, la información suele quedar dispersa en herramientas separadas: planillas, chats, archivos, publicaciones, leads y configuraciones de marca.

Este proyecto busca resolver esa fragmentación mediante un panel centralizado donde se puede:

- Administrar empresas y su contexto comercial.
- Registrar leads y estados de seguimiento.
- Crear campañas y plantillas.
- Generar contenido comercial asistido por IA.
- Preparar imágenes, copies, hashtags, CTA y briefs visuales.
- Gestionar archivos por empresa.
- Preparar integraciones con Telegram y automatizaciones futuras.
- Visualizar métricas e insights básicos para campañas.

---

## 3. Objetivo del proyecto

El objetivo fue construir una base funcional de backend y frontend para demostrar un flujo real de operación comercial multi-empresa, integrando:

- Modelado relacional.
- Panel administrativo.
- Gestión de datos por empresa.
- Generación asistida de contenido.
- Campañas y leads.
- Carga de archivos.
- Modo demo seguro.
- Despliegue público en Render.

La arquitectura quedó preparada para evolucionar hacia automatizaciones más avanzadas, análisis de métricas, publicación asistida, memoria, planificación y agentes con mayor autonomía.

---

## 4. Demo online

La demo pública se encuentra disponible en:

```txt
https://huellelhue-agent.onrender.com/panel/
```

La demo funciona con datos ficticios y está pensada para evaluación técnica o revisión de portafolio. No depende de credenciales privadas, claves reales de OpenAI, sesiones de Telegram ni integraciones externas obligatorias.

En el panel principal se pueden observar módulos como:

- Dashboard general.
- Producción de contenido.
- Imágenes IA.
- Flujo Marketing IA.
- Marketing Autopilot.
- Campañas masivas.
- Leads & Chat.
- Calendario.
- Empresas.
- Bots de Telegram.
- API Docs.

---

## 5. Tecnologías utilizadas

### Backend

- Python 3.12
- FastAPI
- Uvicorn
- SQLAlchemy async
- Alembic
- PostgreSQL
- APScheduler

### Frontend / Panel

- Jinja2
- HTML
- CSS
- JavaScript

### IA e integraciones

- OpenAI API, opcional
- Fallback demo/mock cuando no existe API key
- Google GenAI como dependencia disponible
- Telegram / Telethon / python-telegram-bot como integración configurable

### Infraestructura

- Docker
- Docker Compose
- Render
- Git / GitHub
- Variables de entorno con `.env`

---

## 6. Arquitectura general

El proyecto está organizado bajo una estructura modular por capas:

```txt
src/
  application/
    use_cases/

  core/
    models.py
    services/
    marketing/
      agents/
      autopilot/
      providers/
      services/
      workflows/

  infrastructure/
    config/
    database/
    messaging/
    web/
      routers/

templates/
  admin/
  empresas/
  marketing/
  panel/
  telegram/

alembic/
  versions/

scripts/
Dockerfile
docker-compose.yml
render.yaml
requirements.txt
seed_demo.py
start.sh
README.md
PORTFOLIO.md
```

### Separación por responsabilidades

| Capa | Responsabilidad |
|---|---|
| `infrastructure` | Configuración, base de datos, routers web y mensajería |
| `core` | Modelos, servicios de negocio, marketing, workflows y lógica principal |
| `application` | Casos de uso que coordinan acciones del sistema |
| `templates` | Interfaces HTML renderizadas con Jinja2 |
| `alembic` | Migraciones y evolución del esquema de base de datos |

Esta separación permite mantener el código más ordenado, escalar módulos de forma progresiva y evitar concentrar toda la lógica en los routers.

---

## 7. Funcionalidades implementadas

## 7.1 Gestión multi-empresa

El sistema permite administrar empresas desde el panel, asociando a cada una su contexto comercial, tono de marca, configuración de marketing, prompts, archivos y datos relacionados.

**Incluye:**

- Registro de empresas.
- Listado y edición.
- Empresa activa para trabajar sobre campañas, contenido y marketing.
- Separación de datos mediante `empresa_id`.
- Configuración de contexto de negocio.
- Gestión de archivos asociados a la empresa.

---

## 7.2 Gestión de campañas

El módulo de campañas permite crear campañas asociadas a empresas, preparar mensajes, usar plantillas y cargar contactos.

**Incluye:**

- Creación de campañas.
- Asociación con empresa.
- Uso de plantillas.
- Carga manual de contactos.
- Carga de contactos por archivo.
- Preview de mensajes.
- Clonación de campañas.
- Registro de envíos y estados.
- Asociación opcional de envíos con leads.

---

## 7.3 Gestión de leads

El sistema cuenta con un modelo de leads orientado al seguimiento comercial.

**Incluye:**

- Registro de leads por empresa.
- Nombre, teléfono, estado conversacional e historial.
- Score comercial.
- Clasificación HOT/WARM/COLD.
- Fechas de interacción.
- Seguimiento y reengagement.
- Visitas agendadas.
- Oferta recibida.
- Endpoint administrativo para consulta de leads.

---

## 7.4 Producción de contenido

El módulo de contenido permite generar publicaciones desde un flujo web.

**Incluye:**

- Panel de contenido.
- Formulario de generación.
- API interna `/api/marketing/content/generate`.
- Publicaciones con tipo, canal, copy, hashtags, CTA, brief visual, prompt de imagen y estado.
- Configuración de tono, categoría, personalidad, palabras obligatorias/prohibidas e instrucciones por empresa.
- Fallback demo cuando no existe `OPENAI_API_KEY` o cuando `DEMO_MODE=true`.

---

## 7.5 Marketing visual

El módulo visual permite preparar o regenerar recursos visuales asociados a publicaciones.

**Incluye:**

- Panel `/panel/marketing/visual/`.
- Generación o regeneración de imagen asociada a publicaciones.
- Listado de publicaciones visuales.
- Configuración de modelo, tamaño y calidad mediante variables de entorno.
- Preparación para flujos de imagen con IA.

---

## 7.6 Marketing Autopilot

El módulo de campañas inteligentes fue diseñado como una base para flujos de marketing más avanzados.

**Incluye:**

- Creación de campañas autopilot.
- Objetivo, audiencia, canales, formatos, tono, CTA y fechas.
- Gestión de assets.
- Generación y revisión de piezas.
- Aprobación de piezas.
- Exportación manual de piezas.
- Registro de intentos de publicación.
- Carga de métricas manuales o por CSV.
- Generación y visualización de insights.

---

## 7.7 Telegram y webhooks

El proyecto incluye una integración configurable con Telegram, pensada para ser activada cuando existan credenciales válidas.

**Incluye:**

- Webhook `/webhook/telegram`.
- Panel de cuentas Telegram por empresa.
- Configuración de bot.
- Activación/desactivación.
- Selección de cuenta principal.
- Manejo opcional en modo demo.

---

## 7.8 Automatización y seguimiento

El sistema incluye servicios de automatización básica y seguimiento comercial.

**Incluye:**

- Scheduler iniciado con el ciclo de vida de FastAPI.
- Endpoint para forzar seguimiento.
- Endpoints de reengagement.
- Registro de eventos de automatización.
- Contacto de leads y estadísticas de seguimiento.

---

## 8. Modelos principales

| Modelo | Descripción |
|---|---|
| `Empresa` | Cliente o empresa administrada dentro del sistema |
| `ArchivoEmpresa` | Archivos asociados a una empresa |
| `ConfiguracionAgente` | Configuración clave/valor por empresa |
| `Lead` | Contacto comercial con estado, score y categoría |
| `Mensaje` | Mensajes asociados a leads |
| `EventoAutomatizacion` | Acciones automáticas registradas |
| `VisitaAgendada` | Visitas o eventos comerciales programados |
| `HorariosConfig` | Horarios disponibles para atención |
| `PlantillaCampania` | Plantillas reutilizables de campaña |
| `Campania` | Campañas comerciales por empresa |
| `EnvioCampania` | Registro de envíos de campaña |
| `TelegramCuenta` | Cuentas Telegram configurables |
| `ConfiguracionMarketingEmpresa` | Parámetros de marketing por empresa |
| `InvestigacionMercado` | Resultados de investigación comercial |
| `Publicacion` | Piezas de contenido generadas |
| `MetricaPublicacion` | Métricas asociadas a publicaciones |
| `TareaMarketing` | Tareas gestionadas por el módulo marketing |
| `CalendarioContenido` | Planificación editorial |
| `AutopilotCampaign` | Campañas inteligentes |
| `AutopilotAsset` | Recursos asociados a campañas autopilot |
| `AutopilotContentPiece` | Piezas generadas para autopilot |
| `AutopilotPublishAttempt` | Intentos de publicación/exportación |
| `AutopilotMetric` | Métricas por pieza autopilot |
| `AutopilotInsight` | Recomendaciones e insights |

---

## 9. Rutas principales

```txt
/panel/
/panel/empresas/
/panel/campanias/
/panel/contenido/
/panel/contenido/generar
/panel/marketing-team/
/panel/marketing/visual/
/panel/campanias-inteligentes/
/panel/telegram/
/admin/
/admin/api/leads
/admin/visitas
/admin/horarios
/webhook/telegram
/reengagement/ejecutar
/api/marketing/content/generate
/api/marketing/team/run
/api/autopilot/campaigns
/marketing/visual/generar
/docs
/health/
```

---

## 10. Decisiones técnicas relevantes

- Uso de **FastAPI** para construir un backend moderno, rápido y con documentación automática.
- Uso de **SQLAlchemy async** para trabajar con PostgreSQL de forma asíncrona.
- Uso de **Alembic** para mantener migraciones versionadas.
- Separación de lógica en **routers, servicios, workflows y providers**.
- Implementación de **modo demo** para publicar el proyecto sin credenciales reales.
- Uso de **Jinja2** para construir paneles administrativos simples sin depender de un frontend complejo.
- Preparación para integraciones externas sin obligarlas en la demo pública.
- Despliegue automatizado en Render con `render.yaml` y `start.sh`.
- Seed demo idempotente para cargar datos de ejemplo sin duplicarlos.
- Separación de datos por `empresa_id` para soportar operación multi-empresa.
- Diseño del autopilot como flujo asistido, no como publicación automática completa sin revisión humana.

---

## 11. Seguridad y buenas prácticas

El proyecto fue preparado para mostrarse públicamente como demo sin exponer información sensible.

**Buenas prácticas aplicadas:**

- Uso de variables de entorno.
- Exclusión de `.env`, sesiones, uploads y storage del repositorio.
- Modo demo con datos ficticios.
- Fallback mock para IA cuando no hay API key.
- Desactivación o uso opcional de integraciones sensibles.
- Separación de credenciales respecto al código fuente.
- Migraciones versionadas.
- Documentación de funcionalidades reales y pendientes.

**Pendiente antes de uso productivo:**

- Autenticación robusta.
- Roles y permisos.
- Auditoría de acciones administrativas.
- Validación avanzada de archivos.
- Almacenamiento externo seguro.
- Rate limiting.
- Gestión segura de tokens productivos.
- Monitoreo y logging avanzado.

---

## 12. Estado actual

El proyecto se encuentra en estado **MVP / Demo portfolio**.

Actualmente permite mostrar:

- Panel principal online.
- Gestión multi-empresa.
- Leads demo.
- Campañas demo.
- Producción de contenido.
- Marketing visual.
- Campañas inteligentes.
- Telegram configurable.
- Documentación API.
- Base técnica desplegada en Render.

No se presenta como un producto final listo para producción, sino como una base funcional que demuestra arquitectura, modelado, integración asistida con IA, paneles internos y despliegue.

---

## 13. Roadmap

Próximas mejoras posibles:

- Autenticación y roles.
- Dashboard avanzado de métricas.
- Publicación automática en redes sociales.
- Integración real con Instagram, TikTok, WhatsApp o email.
- Historial completo de interacción por lead.
- Análisis automático de métricas.
- Agentes con memoria y planificación.
- Aprobaciones humanas configurables.
- Reportes comerciales por empresa.
- Tests automatizados.
- Auditoría de acciones.
- Gestión avanzada de archivos.
- Integración con almacenamiento externo.

---

## 14. Cómo ejecutar localmente

### Con Docker

```bash
cp .env.example .env
docker compose up -d --build
docker compose exec web alembic upgrade head
docker compose exec web python seed_demo.py
```

Luego abrir:

```txt
http://localhost:8000/panel/
http://localhost:8000/docs
```

### Sin Docker

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
alembic upgrade head
python seed_demo.py
uvicorn src.infrastructure.web.main:app --reload --host 0.0.0.0 --port 8000
```

---

## 15. Variables de entorno principales

```env
DATABASE_URL=
OPENAI_API_KEY=
SECRET_KEY=
ENVIRONMENT=
DEMO_MODE=
APP_NAME=
DEBUG=
PORT=
UPLOAD_DIR=
STORAGE_DIR=
OPENAI_MODEL=
OPENAI_IMAGE_MODEL=
OPENAI_IMAGE_SIZE=
OPENAI_IMAGE_QUALITY=
TELEGRAM_BOT_TOKEN=
TELEGRAM_WEBHOOK_SECRET=
BOT_USERNAME=
USE_POLLING_FALLBACK=
SMS_PROVIDER=
REDIS_URL=
SCORE_THRESHOLD_HOT=
SCORE_THRESHOLD_WARM=
```

---



## 18. Nota

Este proyecto no es un agente autónomo completo.

Aunque incluye módulos de marketing IA, campañas inteligentes y automatización, en su estado actual corresponde a una plataforma web con generación asistida y flujos controlados por backend. La IA apoya procesos específicos, pero el sistema no toma decisiones autónomas continuas sin intervención o configuración humana.

La base construida sí permite evolucionar hacia agentes más autónomos incorporando planificación, memoria, uso de herramientas, análisis de métricas, evaluación de resultados y ciclos de mejora continua.

