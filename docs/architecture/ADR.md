# BandOS — Architecture Decision Records (ADR)
**Registro consolidado v0.2 · 30/12/2026 · vinculado a SAD v0.2**

**Cambios v0.2:** elección confirmada de Node.js 26.15.1 LTS sujeta a spike (ADR-004); visibilidad pública confirmada durante desarrollo/evaluación (ADR-006); ADR-013 TDD obligatorio y reglas de agente en inglés. Se conserva la trazabilidad de anteriores decisiones.

Las decisiones siguientes son registros de arquitectura, no resultados de benchmark ni controles implantados. El usuario manifestó preferencia por Astro y React y aceptó continuar, sin responder de forma individual al último cuestionario; las opciones restantes son provisionales. Cada ADR puede sustituirse por otro sin borrar el historial. Estado: **propuesto**, **confirmado por requisitos** o **pendiente de spike**. Tras aprobación y evidencia, actualizar estado con fecha y responsable.

**Bootstrap aprobado:** G0-BOOT-001, registrado en [G0-Bootstrap-Approval.md](G0-Bootstrap-Approval.md), aprueba el baseline tecnológico para preparar SPEC-001. Esta aprobación no verifica compatibilidad, implementación, G0 completo ni gates posteriores. Los proveedores, permisos, MFA, hosting y decisiones comerciales siguen pendientes.

## ADR-001 — Monolito modular con Clean Architecture
- **Estado:** confirmado por requisitos de SOLID/Clean; monolito modular propuesto.
- **Contexto:** desarrollador individual, 3–5 gestores, lógica comercial consistente y servicios externos. La complejidad principal está en reglas/transacciones, no escala.
- **Alternativas:** MVC CRUD directo (rápido inicial, lógica dispersa y difícil probar), microservicios (red, despliegues, consistencia distribuida), monolito modular (límites explícitos y una DB).
- **Decisión:** Domain puro, Application con casos de uso/puertos, Infrastructure/Presentation externas; composition root, módulos con fachadas, import rules. Worker posterior comparte backend; no microservicio.
- **Consecuencia:** más diseño inicial que CRUD simple; menos carga operativa que servicios distribuidos. Prohibir acceso directo de un módulo a tablas de otro vía ORM.
- **Revisar si:** volumen/operación medidos o equipos independientes justifican separar un módulo. Evidencia: test imports, tests de casos sin DB y contrato, H1 vertical.

## ADR-002 — Astro para web/tienda con SSR + React Islands
- **Estado:** baseline aprobado para bootstrap por G0-BOOT-001; SSR por defecto provisional.
- **Contexto:** CMS gestionado desde panel, SEO conservado y páginas comerciales mutables.
- **Alternativas:** SSG puro + rebuild al publicar (simple alojar, latencia/invalidación y stock), SPA React completa (interacción fácil pero SEO/HTML de servidor extra), Next.js (SSR completo, nueva convención), Astro SSR + islas.
- **Decisión:** Node adapter standalone; output server, prerender solo páginas realmente estáticas, SSR de contenido publicado/ficha y precio mostrado. Islas React para stock/variantes/cart/checkout/player. API es única fuente de reglas. No SSR de contenido privado al origen público.
- **Consecuencia:** necesita runtime Node para web; publicación sin rebuild con SSR sin caché mutable; optimizar cachés después de medir. Los datos comerciales se validan en backend; no cache privado.
- **Revisar si:** coste SSR, caché medido o CMS publicación con invalidación fiable; mantener URLs. Evidencia: noticia aparece tras publicar y borrar borrador no cambia público; HTML SEO verificable.

## ADR-003 — React + Vite dashboard
- **Estado:** confirmado y baseline aprobado para bootstrap por G0-BOOT-001.
- **Contexto:** panel privado, móvil, interacción y tareas complejas, no SEO.
- **Alternativas:** Astro panel, Next.js SSR panel, React SPA.
- **Decisión:** React + Vite, router cliente, Tailwind y componentes accesibles; consultas tipadas y loading/error/empty. TanStack Query candidato si evita cache/requests manuales; mínima librería.
- **Consecuencia:** proxy API same-origin, deep links con fallback solo rutas SPA (no API), auth siempre servidor; borrar cache de datos al logout; no PWA offline privada en enero.
- **Revisar si:** necesidades nativas u offline justificadas; no migrar por moda. Evidencia: flujo de venta móvil y accesibilidad básica.

## ADR-004 — Express + TS REST / OpenAPI
- **Estado:** baseline aprobado para bootstrap por G0-BOOT-001; compatibilidad, versiones exactas y evidencia de ejecución pendientes.
- **Contexto:** encaje con temario de backend, experiencia JS/TS, plazo enero, necesidad de portabilidad.
- **Alternativas:** Express (mínimo y flexible, requiere organizar controles), Fastify (schemas/plugins, buena alternativa si se domina), NestJS (estructura/DI, más convenciones), endpoints Astro (acoplar web y negocio).
- **Decisión:** Express 5 candidato, Zod en transporte, OpenAPI 3.1 generado/verificado, Node.js 26.15.1 LTS elegido por el autor (antes candidato 24 LTS; compatibilidad completa pendiente de spike), TS strict / ESM. Express no llega al Domain. Sin duplicar schemas contract/manual; errores y DTO explícitos.
- **Consecuencia:** hay que definir middleware, composición, validación, autorización, límites y docs. No asume ventaja de rendimiento sin prueba.
- **Revisar si:** spike evidencia incompatibilidad o necesidad importante; permitir Fastify reemplazando adaptadores no dominio. Evidencia: health, contract tests, fixture controller, imports.

## ADR-005 — PostgreSQL + Prisma
- **Estado:** baseline aprobado para bootstrap sujeto a compatibilidad por G0-BOOT-001; acceso real aislado y versión exacta pendientes.
- **Contexto:** inventario compartido, relación de datos y restricciones transaccionales.
- **Alternativas:** SQLite (desarrollo simple, no representa concurrencia PostgreSQL objetivo), SQL directo (control, mapping manual), Drizzle (más SQL explícito), Prisma (mapping tipado/migraciones, deuda si se filtra al dominio).
- **Decisión:** PostgreSQL versión soportada, Prisma estable compatible; SQL parametrizado/DDL manual para constraints/locks cuando no se expresan directamente. Money exacto, peso gramos, snapshots. UnitOfWork transaccional; no Prisma en Domain/UI.
- **Consecuencia:** integración prueba PG real, no asumir que ORM garantiza integridad; migration role separado, no db push/reset prod. ERD 74 entidades no equivale a esquema físico inicial.
- **Revisar si:** feature/driver incompatibles, costes o query medido; preservar puertos. Evidencia: 2 ventas última unidad, rollback, idem request diferente 409, restore.

## ADR-006 — Monorepo npm workspaces y visibilidad pública
- **Estado:** monorepo y repositorio público durante desarrollo/evaluación aprobados por G0-BOOT-001; sustituye la propuesta de repo privado de v0.1.
- **Contexto:** un autor, 3 aplicaciones, contratos TS compartidos y mismo ciclo de revisión.
- **Alternativas:** multi-repo (despliegues totalmente separados pero coordinación/duplicación), pnpm/Nx/Turbo (funciones útiles pero nuevas herramientas).
- **Decisión:** un repo Git público durante desarrollo y evaluación académica, apps/web, apps/admin, apps/api, packages/contracts; un lockfile, versión runtime, scripts root, CI por workspace. Deploys independientes posibles; compartir DTO no dominio/prisma.
- **Consecuencia:** evitar dependencias circulares y deep imports con CI. No compartir versionado de deploy innecesariamente. Publicar solo código, documentación saneada, datos sintéticos y configuración de ejemplo; CI con permisos mínimos, escaneo de secretos/dependencias y sin acceso a secretos desde PR no confiable. No publicar datos operativos reales, claves, activos privados ni logs sensibles; staging sigue protegido. Reevaluar visibilidad tras evaluación; el cambio a privado no revoca copias externas.
- **Revisar si:** tamaño/build medido justifica caching, o equipos separados. Evidencia: npm ci y build reproducible en Windows/Linux.

## ADR-007 — Identidad probada, permisos del dominio y aislamiento de orígenes
- **Estado:** pendiente de spike; RBAC y no cuentas guest en panel confirmados.
- **Contexto:** usuarios no expertos, selectiva capacidad de admin, posibilidad de CMS XSS y abuso del agente.
- **Alternativas:** auth manual (riesgo inaceptable), librería self-hosted (control y mantenimiento), IdP gestionado (menos operación, dependencia/coste).
- **Decisión propuesta:** Better Auth estable como candidato local (Express/Prisma/TOTP documentados), spike de cookie/session/revocación/hash seguro y MFA; usar identidad gestionada si no satisface. No duplicar contraseñas/sesiones del framework; mapear User/Role/Permission de negocio. Origen público y panel separados, proxy same-origin en cada uno, cookies host-only y verificación Origin/CSRF. Auth autentica; Application autoriza función/objeto/campo.
- **Consecuencia:** restringir sign-up e invalidar/revalidar sesiones, bootstrap controlado sin claves por defecto, recovery no inventado; si G1 no pasa, demo local cerrada y no exponer panel.
- **Revisar si:** spike fail o coste operativo excesivo. Evidencia: usuarios/roles, MFA, revocación, CSRF, invitado ajeno futuro y permisos directos API. Sin cierre de G1 por mero uso de librería.

## ADR-008 — IA como adaptador con catálogo de capacidades
- **Estado:** objetivo asistente confirmado; proveedor y parámetros propuestos.
- **Contexto:** accesibilidad de compañeros, mantener operación manual y no conceder permisos de admin a IA.
- **Alternativas:** chat solo texto (sin utilidad operativa), agente autónomo con DB/herramientas genéricas (riesgo), tool calling acotado y backend determinista.
- **Decisión:** IntentModelPort, TranscriptionPort separados, API alojada candidata sin seleccionar proveedor, fake para pruebas. Herramientas fijas por función y actor, DTO mínimo, resultados reales backend. Confirmación única mediante UI ligada a hash/actor/session/revisión/version, reautorizar. Cero SQL/shell/red libre o operaciones críticas. R0.1 lectura/propuesta; escritura solo G3. Voz posterior.
- **Consecuencia:** coste/cuotas y privacidad pendientes, test fixtures normal/adversarial, fallback manual. No LangChain/RAG/fine tuning/multi-agent sin caso medible.
- **Revisar si:** producto requiere corpus propio/recuperación semántica y evidencia; no relajar permisos. Evidencia: listInventory, denegación, cuota, caída, confirmación/replay si se activa, test canario de datos.

## ADR-009 — Inventario consistente e idempotencia + outbox
- **Estado:** requisitos de consistencia confirmados; patrón técnico propuesto.
- **Contexto:** POS online comparten disponible, 15 min checkout, pagos y callbacks repetidos.
- **Alternativas:** CRUD con actualización sin lock (sobreventa), cola externa y microservicios (complejidad), transacción PG + ledger y outbox durable.
- **Decisión:** StockOperation/Movement + InventoryBalance, CHECK locales, UoW y lock/conditional update; idem por actor/operación/clave/hash; OutboxJob/PaymentEvent inbox cuando efecto externo; worker Node con lease/backoff y reconciliación; no asumir exactly-once. Sin llamadas externas dentro de transacción.
- **Consecuencia:** tests concurrentes, job monitor/restore, snapshots, cancelado no revive. Worker no obligatorio mientras no haya efecto externo durable; pagos reales no en enero.
- **Revisar si:** volumen/latencia de cola requiere broker; medir antes. Evidencia: última unidad, doble clic, worker restart y webhook (fase posterior).

## ADR-010 — Media portable y migración SEO controlada
- **Estado:** objetivo CMS/SEO/audio confirmado; infraestructura propuesta.
- **Contexto:** contenido cambia vía panel, imágenes/logos/audio propio, rutas indexadas actuales.
- **Alternativas:** DB blobs (backups grandes), disco local directo (no portable, permisos), object storage con CDN.
- **Decisión:** MediaStoragePort local privado en dev/demo y objeto compatible S3 + CDN candidato; validar MIME/tamaño/derechos; servir solo público publicado; URLs reales conservar/301 interno equivalente, staging auth/noindex, canonical/sitemap. SSR no requiere rebuild al publicar.
- **Consecuencia:** coste proveedor pendiente; no media activo arbitrario, sin URL remota autoimportada; si no audio autorizado aportado, no reproducirlo. Migración real se difiere al gate.
- **Revisar si:** requisitos de streaming, límites/regiones o coste; adapter no dominio. Evidencia: tema/enlace válido, borrador aislado, mapa real y pruebas antes de migrar.

## ADR-011 — Entorno reproducible, despliegue no ligado a proveedor
- **Estado:** Docker Compose local y GitHub Actions aprobados para el baseline de bootstrap por G0-BOOT-001; hosting y despliegue abiertos por instrucción del usuario.
- **Contexto:** renovación inminente hosting existente, necesita demo enero, costo y portabilidad.
- **Alternativas:** shared hosting existente sin validar Node/DB/jobs, VPS manual (control, operación), PaaS gestionado (menor operación, coste), demo local (sin hosting).
- **Decisión:** Docker Compose DB local, apps Node dev; CI con GitHub Actions, build, staging privado si cumple requisitos; imagen/procesos reproducibles y Postgres privado. Preferir coste bajo, presupuesto no aprobado; elegir infraestructura tras spike; si no cumple gates, presentar local.
- **Consecuencia:** no contratar ni depender de free tier o scheduler que duerma; TLS/orígenes, jobs y restauración probada. Migraciones separadas y rollback, secretos protegidos. No Kubernetes ni broker por defecto.
- **Revisar si:** presupuesto, suspensión/limites, logs, backups/restauración, proveedor SSR o jobs. Evidencia: README reproducible, pipeline, backup restore, health/smoke.

## ADR-012 — Entregas incrementales, no esquema completo de golpe
- **Estado:** plan enero propuesto y fecha/dedicación confirmadas.
- **Contexto:** 4 semanas a 40h hasta 29 enero (160h: 136+24), MVP académico estimado 260–382h.
- **Alternativas:** implementar 74 entidades completas, diseñar todo DDL antes de primera funcionalidad, vertical slice.
- **Decisión:** R0.1 auth/roles, variantes/stock/POS, CMS/SSR/discografía, asistente consultas, CI y prueba; guardar borrador solo si pasa G3. Checkout/pago/envío/devoluciones, voz, CRM/mailing posteriores; requisitos objetivo siguen vigentes.
- **Consecuencia:** datos sintéticos, catálogo sin pago, no migración real; congelar funciones el 27/01. No añadir stack por aprendizaje si no aporta.
- **Revisar si:** avance real semanal, fecha oficial o requisitos de rúbrica. Evidencia: demo y tests de cada corte, registro de IA SDD.

## ADR-013 — TDD obligatorio y reglas de agente
- **Estado:** confirmado por el autor.
- **Contexto:** el objetivo académico es demostrar un proceso de ingeniería asistido por IA con calidad y evidencia verificable.
- **Alternativas:** tests al final, TDD opcional, TDD obligatorio con verificaciones previas proporcionales para configuración.
- **Decisión:** Red–Green–Refactor para comportamiento ejecutable nuevo/modificado y defectos; caracterización previa verde para refactor sin cambio funcional. Bootstrap/configuración/infraestructura: criterios y comprobaciones reproducibles definidos antes, con evidencia antes/después cuando sea posible. Documentación: consistencia y enlaces. AGENTS.md en inglés, sin regla de idioma de respuesta; no duplicar requisitos.
- **Consecuencia:** la prueba inicial precede al código, los commits se mantienen funcionales y los gates son obligatorios; registrar Red por causa esperada, Green, regresión y revisión humana; no fingir resultados ni cerrar tareas bloqueadas. Recortar alcance de enero si el tiempo no basta, nunca omitir TDD.
- **Evidencia:** tarea/PR con resultados de pruebas, cambios pequeños, CI reproducible y trazabilidad SDD.

## Próxima revisión

Confirmar las decisiones propuestas con autor, comprobar versiones estables y licencias/advisories antes de instalación, ejecutar spike de identidad/runtime/Prisma, registrar cambios como ADR nuevo (ej. ADR-014 si reemplaza 007). Arquitectura y seguridad son hipótesis hasta código y pruebas. Fuentes técnicas en SAD v0.2.
