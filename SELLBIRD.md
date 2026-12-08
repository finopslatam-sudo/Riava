# Sellbird — Outreach automático para Riava

Sellbird es la plataforma de prospección B2B que corre localmente en el computador de Richard. Encuentra empresas que encajan con los servicios de Riava, redacta emails personalizados y los envía de forma autónoma, aprendiendo de cada respuesta.

## Ubicación

```
/Users/Richard/Documents/Laboratorio/Sellbird/
```

## Cómo iniciar

```bash
cd /Users/Richard/Documents/Laboratorio/Sellbird

# Iniciar el loop autónomo (corre cada 15 minutos)
.venv/bin/sellbird run

# Ver el dashboard
.venv/bin/sellbird dashboard
```

El dashboard se abre en: `http://127.0.0.1:5555`
El token de acceso está guardado en `data/dashboard-token`.

> Si el computador se apaga, hay que volver a correr `sellbird run` para reanudar el loop.

## Configuración de email

| | |
|---|---|
| Cuenta técnica | `riava.system@gmail.com` (Gmail, OAuth) |
| Remitente visible | `Richard Chamorro <richard.chamorro@riava.cl>` |
| Límite diario | 20 emails (sube gradualmente después de calentar el buzón) |
| Aprobación | Manual — nada sale sin aprobación en el dashboard |

Gmail está configurado con "Send as" para que los destinatarios vean `richard.chamorro@riava.cl` como remitente, nunca el Gmail interno.

## Campañas activas

### Campaña 1 — FinOps / Cloud (activa)
- **ICP:** CTOs, CFOs, Cloud Architects en empresas tech con infraestructura cloud
- **Señales clave:** contratan DevOps, anunciaron funding, respaldados por aceleradoras (YC, 500 Global, etc.)
- **Proveedor de descubrimiento:** TinyFish (búsqueda web gratuita)
- **Verificación de emails:** Reoon (600 verificaciones/mes gratis)
- **Geografía:** Santiago, Valparaíso, Concepción, Antofagasta, Viña del Mar, La Serena, Rancagua, Temuco

### Campaña 2 — Creación de páginas web (pendiente)
- **ICP:** PyMEs y comercios sin sitio web o con web desactualizada
- **Proveedor de descubrimiento:** OpenStreetMap (gratis, funciona bien para negocios locales)
- **Estado:** Pendiente configurar — reentrenar Sellbird con el servicio de web

## Flujo de trabajo diario

1. Sellbird corre solo en segundo plano cada 15 minutos
2. Encuentra empresas → lee sus sitios → verifica emails → redacta correos
3. Los borradores aparecen en **Salida** del dashboard esperando aprobación
4. Aprueba o salta cada email (nada sale sin tu OK)
5. Las respuestas llegan a **Entrante** con una propuesta de respuesta redactada
6. Aprueba la respuesta o pídele a Claude que la cambie

## Integración con el admin de Riava

El botón **"Sellbird"** está en el sidebar del dashboard de Riava bajo la sección **Outreach IA**. Abre el dashboard de Sellbird en una nueva pestaña.

Archivo modificado: `frontend/src/app/dashboard/layout.tsx`

## Archivos clave en Sellbird

| Archivo | Contenido |
|---|---|
| `.env` | Credenciales — Gmail OAuth, Reoon, TinyFish. No commitear. |
| `sellbird.local.yaml` | Configuración de Riava — persona, producto, ICP, geografía |
| `skills/product_knowledge.md` | Lo que aprendió sobre Riava al entrenar con riava.cl |
| `skills/competitive_intel.md` | Análisis de competidores generado en el entrenamiento |
| `data/sellbird.db` | Base de datos local con prospectos, campañas y conversaciones |

## Comandos útiles

```bash
# Ver estado del pipeline
.venv/bin/sellbird status

# Pausar todos los envíos de emergencia
.venv/bin/sellbird sending pause

# Reanudar envíos
.venv/bin/sellbird sending resume

# Buscar más empresas manualmente
.venv/bin/sellbird discover --provider tinyfish --city "Santiago, Chile" --limit 50

# Reentrenar con el sitio web
.venv/bin/sellbird train https://riava.cl
```

## Próximos pasos

- [ ] Configurar campaña de páginas web (segundo servicio de Riava)
- [ ] Subir límite diario de 20 a 30-40 emails después de 2 semanas sin rebotes
- [ ] Revisar métricas en **Números** del dashboard cada semana
- [ ] Configurar URL de calendario para agendar reuniones automáticamente desde los emails
