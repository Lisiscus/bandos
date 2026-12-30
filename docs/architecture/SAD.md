# BandOS — Software Architecture Document (SAD)
**v0.2 · 30/12/2026 · revisión para aprobación · arquitectura propuesta, no implementada**

**Cambios v0.2:** Node.js 26.15.1 LTS como objetivo de bootstrap, repositorio público hasta evaluación y TDD obligatorio; AGENTS.md v0.1 en inglés. No se declaran controles implantados ni se cambia el alcance R0.1.

**Actualización 2026-12-30:** G0-BOOT-001 aprueba el stack tecnológico de bootstrap para preparar SPEC-001. Véase [G0-Bootstrap-Approval.md](G0-Bootstrap-Approval.md). Esta aprobación no verifica compatibilidad, implementación ni el cierre completo de G0.

## 0. Control del documento y alcance

Complementa ARD v0.4, diseño funcional v0.4, dominio/ERD v0.2 (74 entidades lógicas, 99 relaciones), auditoría DevSecOps v0.1, evaluación académica v0.1 y plan enero v0.2. No los sustituye ni reduce el alcance objetivo. Las 74 entidades no son un compromiso de crear 74 tablas en enero.

**Decisiones confirmadas:** React para dashboard, Astro para web pública; prioridad móvil, SOLID/Clean Architecture, monolito modular propuesto, tienda/stock/CMS/SEO/comunicaciones y asistente con permisos/voz; no condicionar arquitectura a Hostinger. Objetivo de demo el 30/01/2027 (no plazo académico obligatorio), 160 h planificables en 4 semanas (136 h trabajo, 24 h reserva).

**Suposiciones:** el usuario dio conformidad a continuar, pero no completó la selección explícita de las diez preguntas. Se toman recomendaciones como base provisional: Express, TypeScript, PostgreSQL/Prisma, npm workspaces, Tailwind, librería probada de identidad local (Better Auth candidato), proveedor LLM alojado, almacenamiento compatible S3 y Docker Compose local. Coste, proveedor definitivo, fechas de lanzamiento y valores operativos reales pendientes; no se contratan ni activan servicios. Confirmar ADR antes de decisiones irreversibles.

**Estado:** diseño lógico/técnico y primer corte de implementación. No hay repositorio de producto creado, código ejecutado, infraestructura contratada ni controles probados. Los contratos son borradores, no OpenAPI definitivo. La revisión de seguridad sigue abierta hasta evidencia.

## 1. Objetivos arquitectónicos y restricciones

| Driver | Decisión | Evidencia verificable |
|---|---|---|
| AD-01 Mantenibilidad/SOLID | Monolito modular, puertos y adaptadores, dependency rule | Pruebas de imports y casos de uso independientes de React/Express/Prisma/SDK |
| AD-02 Web usable y SEO | Astro SSR + islas React, HTML público semántico, contenido publicado | Render de ruta, SEO y comportamiento móvil, borrador aislado |
| AD-03 Consistencia | PostgreSQL transaccional, idempotencia, restricciones, ledger, outbox posterior | Concurrencia real, rollback y reintentos sin efectos duplicados |
| AD-04 Acceso seguro | Identidades separadas, permisos backend por función/objeto/campo y orígenes separados | Prueba invitado ajeno, rol revocado, CSRF y XSS |
| AD-05 IA justificada y opcional | Herramientas estrechas, salida tipada, confirmación externa al proveedor | Pruebas normales/adversariales, manual funciona sin IA |
| AD-06 Operación fácil | Entornos reproducibles, DB/media, CI/CD y recuperación | Restore y smoke tests, logs, health checks |
| AD-07 Capacidad individual | Corte R0.1 de enero; no construir todo de golpe | Demo incremental, backlog, 24h reserva |
| AD-08 Portabilidad | API y procesos Node, PostgreSQL y objeto S3 compatible, proveedores por puertos | Ejecutable local sin proveedor, selección hosting aplazada |
| AD-09 TDD obligatorio | Red–Green–Refactor por comportamiento ejecutable; criterios previos para configuración/infraestructura | Evidencia por tarea, pruebas negativas, regresión y CI verde |
| AD-10 Repositorio público | Código y documentación saneados; entorno/datos/secretos segregados | Escaneo de secretos, CI de mínimo privilegio, seeds sintéticos, revisión de artefactos públicos |

## 2. Stack y comparación de alternativas

La versión exacta de cada dependencia se fija en el bootstrap mediante lockfile y versiones soportadas; no se usan etiquetas latest en CI/producción. Node.js 26.15.1 LTS elegido por el autor (validar matriz de compatibilidad antes de fijar runtime y dependencias; reconsiderar solo si el spike demuestra un bloqueo), npm workspaces, TypeScript strict y ESM. No introducir prereleases ni cambiar versiones mayores durante enero sin motivo.

| Capa | Decisión inicial | Alternativas evaluadas / razón |
|---|---|---|
| Web | Astro + @astrojs/node + React islands | Next.js/full React posibilitan full stack, pero duplicarían aprendizaje y complejidad; SSG puro requiere rebuild/invalidation del CMS. Astro combina SSR y SSG y ya es conocido por el autor. |
| Dashboard | React + Vite, router cliente, TanStack Query candidato | Next.js admin no necesita SSR/SEO, SPA suficiente; React Query facilita estado remota, no permanece en cache privada tras logout. |
| API | Express 5 + TS | Express encaja con backend troncal del máster, libertad para Clean; Fastify sujeto a decisión si validación/estructura aportan valor; NestJS útil en equipos/proyectos grandes, introduciría convenciones/DI y curva extra. No afirmar superioridad de rendimiento sin prueba. |
| Persistencia | PostgreSQL + Prisma ORM (candidato versión estable compatible) | SQL directo da control pero más código; Drizzle más cercano SQL. Prisma acelera esquema y CRUD limitado; usar SQL parametrizado/migraciones manuales para restricciones donde ORM no basta. ORM solo infraestructura. |
| Validación y OpenAPI | Zod + OpenAPI 3.1, un origen de contratos | JSON Schema/AJV alternativa. Validar entradas/salidas en fronteras; generar/verificar documento compatible, no dos fuentes divergentes. Validaciones dominio independientes. |
| UI | Tailwind + componentes accesibles reutilizables | Evitar plantilla genérica excesiva y librerías enormes. UI propia, utilizar componentes base probados si aporta ahorro; compartir tokens, no sincronizar estados privados. |
| Autenticación | Better Auth estable como candidato local con Prisma/PostgreSQL + TOTP | Tiene integración Express/Prisma y 2FA según docs oficiales. Spike obligatorio: cookies, revocación, protección alta, hash de password según auditoría (Argon2id si local; comprobar configuración compatible), flujo MFA y ausencia de alta pública. Si no satisface, identidad gestionada demostrada, detrás de IdentityPort; no implementar auth/crypto manual. |
| Testing | Vitest, Supertest, Playwright, PostgreSQL real en integración | Sin framework adicional de test por moda. No sustituir pruebas SQL concurrentes por mocks. |
| Repo | npm workspaces, un Git público durante desarrollo/evaluación | Separación de deploys sin separar repos; pnpm/Nx/Turborepo solo si necesidad medible. Usar npm ci y scripts. |
| Infra local | Docker Compose para DB y auxiliares; apps Node locales inicialmente | Dockerizar apps al preparar deploy reproducible si destino requiere; no Kubernetes. |
| Automatización | GitHub Actions | Herramientas actuales del autor; revisión humana y dependencias, no exponer credenciales a PR no confiable. |
| IA | LLM alojado, cliente/SDK oficial elegido tras comparar coste, privacidad, tool calling y disponibilidad; STT aparte | Candidato no contratado. Fake determinista para tests; no LangChain/multiagente/RAG ni fine-tuning en R0.1. |
| Media | MediaStoragePort + local privado y opción S3-compatible/CDN para destino | Evitar rutas ligadas a disco efímero o proveedor; local solo para demo/desarrollo; pública por referencia validada. |
| Pagos/mail | Gateway alojado/SMTP transaccional o API; decisión después de R0.1 | Sin cobros ni mailing real; seleccionar según titular, funcionalidades webhook y coste. |

Decisiones documentadas en ADR catalogado por ID; versiones exactas, paquetes de esquemas y proveedor se consolidan en el spike de arranque. No tomar decisiones de precio en nombre del usuario; staging gratuito si cubre gates es preferible, presupuesto todavía por validar.

## 3. C4 — niveles 1 y 2

Los diagramas son vistas C4 conceptuales en Mermaid, editables. Una caja de contenedor significa unidad de ejecución/despliegue, no microservicio.

### 3.1 Contexto (C1)

```mermaid
flowchart LR
    visitor["Visitante / comprador invitado"]
    manager["Gestor / administrador<br/>3–5 usuarios internos"]
    band["BandOS<br/>Web pública, comercio, CMS, CRM y asistente"]
    pay["Pasarela alojada<br/>solo sandbox hasta autorización"]
    mail["Proveedor correo<br/>transaccional y comunicación"]
    ai["Proveedor IA y STT<br/>adaptadores opcionales"]
    media["Almacenamiento objetos / CDN"]
    visitor -->|Navegación, checkout y consulta propia| band
    manager -->|Gestión autenticada, móvil y texto/voz| band
    band <-->|API y webhooks firmados| pay
    band <-->|API o SMTP y eventos| mail
    band <-->|DTO mínimos y propuestas tipadas| ai
    band <-->|Objetos autorizados| media
```

BandOS es una única aplicación de negocio lógica. Las partes no implementadas están deshabilitadas; ningún invitado dispone de asistente. Los servicios externos no acceden directamente a la DB.

### 3.2 Contenedores (C2) y rutas de confianza

```mermaid
flowchart TB
    visitor["Navegador público / invitado"]
    admin["Navegador gestor / admin"]
    publicEdge["Proxy TLS público<br/>dominio principal"]
    adminEdge["Proxy TLS privado<br/>panel.dominio"]
    web["Astro SSR + islas React"]
    dash["Dashboard React SPA<br/>static assets"]
    api["Express API<br/>monolito modular"]
    worker["Worker Node<br/>mismo código de aplicación, entrypoint separado"]
    db[("PostgreSQL privado")]
    gateway["Servicios externos<br/>pago, correo, IA/STT"]
    obj[("Objetos privados / CDN público")]
    visitor --> publicEdge
    admin --> adminEdge
    publicEdge -->|HTML| web
    publicEdge -->|API pública y guest limitada| api
    adminEdge -->|SPA| dash
    adminEdge -->|API admin + auth, same-origin| api
    web -->|HTTP interno solo DTO público| api
    api --> db
    worker --> db
    api -->|LLM/STT acotado| gateway
    worker -->|Procesar y conciliar jobs| gateway
    gateway -->|webhook específico firmado| publicEdge
    api --> obj
    worker --> obj
```

- **Separar origen público del panel:** dominio actual del grupo para web; subdominio de panel (nombre provisional). Reverse proxy enruta /api/v1/public y futuro /api/v1/guest solo desde público; /api/v1/admin y /api/auth solo desde panel. Webhooks por ruta específica pública cuando habilitados. Cada ruta conserva autorización en API independientemente del proxy. Nada de CORS abierto.
- Cookie administrativa host-only, HttpOnly, Secure, SameSite apropiado; no Domain compartido. Verificar Origin/CSRF en escrituras y auth porque subdominios pueden ser same-site aunque sean orígenes diferentes. No tokens administrativos en localStorage, no cookies admin enviadas al dominio público. SSR Astro no recibe secretos de admin ni acceso DB. Proxies confiables configurados estrictamente; revisar forwarded headers.
- Frontend dashboard: assets estáticos, API relativa same-origin; Nginx/Caddy/reverse proxy o routing plataforma a decidir. Astro Node adapter standalone, API interna HTTP; /api path browser usa proxy público. Para local, Vite/Astro dev proxies, preferir hostnames distintos (cookies no se aíslan por puerto); no exponer dev servers a Internet; datos sintéticos.
- PostgreSQL red privada, TLS según entorno, usuario aplicación con mínimo privilegio, credencial migrations independiente. Worker posterior comparte módulos y DB, no requiere broker; proceso scheduler duradero/lease cuando haya jobs. Sin worker activo en R0.1 si no hay efectos externos asíncronos. Media local no es almacenamiento productivo; no guardar archivos de usuario en ruta pública directa sin validación.
- Si hosting no soporta esta topología, adaptar colocación de frontend/proxy y API sin modificar dominio; no eliminar fronteras ni elegir plataforma por disponibilidad actual. Separar configuración, no secretos en bundle.

### 3.3 Componentes del backend (C3)

```mermaid
flowchart LR
    http["HTTP controllers<br/>Express, validación DTO"]
    agent["Assistant orchestrator<br/>IntentModelPort"]
    policy["Authorization / ToolPolicy<br/>actor y permiso por caso"]
    uc["Application use cases<br/>UoW y puertos"]
    domain["Domain<br/>agregados, VO e invariantes"]
    repo["Infrastructure<br/>Prisma repos y gateway adapters"]
    db[("PostgreSQL")]
    sdk["LLM / Mail / Payment / Storage"]
    http --> policy
    http --> uc
    agent --> policy
    agent --> uc
    uc --> policy
    uc --> domain
    repo -. implementa puertos .-> uc
    repo --> db
    repo --> sdk
```

Las flechas de dependencia del código apuntan hacia dentro: HTTP e infrastructure importan Application/Domain; Application importa Domain, no Express/Prisma/SDK. El orquestador se ubica en módulo assistant Application; el SDK está en adaptador. Las colaboraciones entre módulos solo por fachadas/contratos públicos y composición. Composition root externo inyecta dependencias. El dominio no conoce el modelo relacional ni el origen HTTP/IA.

## 4. Límites de módulos y propiedad de datos

| Módulo | Propietario / responsabilidades | R0.1 |
|---|---|---|
| identity | mapeo identidad a User, Role, Permission; actor/Scope; sesión técnica de librería | sí |
| catalog | producto, variante, SKU, precio/peso y publicación catálogo | sí |
| inventory | saldo por variante, ledger y operaciones; reserva cuando checkout | sí, saldo y movimientos |
| sales | venta cash, líneas snapshots, total, compensación posterior | sí, venta |
| orders | checkout, guest, estados cumplimiento y cancelación | diseño, no rutas activas |
| payments | captura/refund, inbox webhooks, reconciliación | posterior |
| shipping | zona, tarifa peso, snapshot de expedición | posterior |
| returns | recepción, inspección, sustitución y resolución | posterior |
| content | entrada/revisión inmutable, bloque tipado, publicar/preview | sí, 2–3 bloques |
| discography | release, tema/revisión, enlaces y extracto autorizado | sí, un lanzamiento |
| events | calendario y vínculo opcional a venta | posterior |
| seo | rutas canónicas, mapa/redirect interno, validación de migración | plan, prueba |
| crm | contactos profesionales, listas, preferencias e historial | posterior |
| mailing | campaña, destinatario y resultados | posterior |
| assistant | conversaciones/acciones, herramientas, confirmación, cuota, vista DTO segura | texto lectura; escritura condicionada |
| operations/audit | idempotencia, audit logs, jobs/worker y observabilidad; soporte, no negocio duplicado | idem/audit mínimos |

No CRUD genérico entre módulos. Inventory único escritor de existencias; Sales solicita operación de inventario por puerto y ambos persisten en la misma transacción local. Content controla la publicación; Discography conserva identidad/revisión y se publica conjuntamente con la revisión de contenido. Assistant solo utiliza contratos de Application, nunca repositories/ORM de otros módulos. Dashboard lee proyecciones específicas, no agrega lógica comercial.

### 4.1 Lista inicial de puertos (no todos se implementan ahora)

- CatalogPort / ProductRepository, InventoryRepository, StockOperationRepository, SaleRepository, ContentRepository y ReleaseRepository.
- AuthorizationPort/CurrentActor, IdentityPort (sesión/auth), Clock, UnitOfWork, AuditPort, IdempotencyPort.
- ShippingQuotePort, PaymentGateway, EmailGateway, MediaStoragePort.
- IntentModelPort, TranscriptionPort, AssistantToolPolicy y ConfirmationRepository.
- OutboxRepository, WebhookInboxPort y JobScheduler (posteriores si no hay efecto externo durable en R0.1).

No crear interfaces vacías preventivas ni un repositorio por tabla. Puertos cerca de los consumidores, funciones pequeñas, inyección manual en composition root. Implementar solo cuando haya caso de uso y test.

## 5. Estructura del repositorio

```text
bandos/
  apps/
    web/                         # Astro, React islands, SSR
      src/
        pages/
        components/
        islands/
        lib/api/
    admin/                       # React + Vite
      src/
        app/
        features/
        components/
        lib/api/
    api/                         # Express backend modular
      src/
        bootstrap/
          app.ts                 # composition root HTTP
          worker.ts              # posterior, mismo backend
        modules/
          inventory/
            domain/
            application/
            infrastructure/
            presentation/
            index.ts             # fachada pública estrecha
          catalog/
          sales/
          identity/
          content/
          discography/
          assistant/
        shared/
          domain/                # Money, Quantity (solo si común)
          application/           # Clock y contratos transversales mínimos
          infrastructure/        # DB, audit, logs, UoW
          presentation/         # error mapping, schemas, middleware
      prisma/
        schema.prisma
        migrations/
        seed.ts
      tests/
        integration/
  packages/
    contracts/                   # DTO/schemas Zod y OpenAPI, sin ORM/secretos
  docs/
    architecture/
    adr/
    requirements/
    api/
    ai-log/
  infra/
    compose.yml                  # DB local, extras solo al necesitar
  .github/workflows/
  .env.example                  # nombres, nunca valores reales
  AGENTS.md                     # reglas, límites, cómo probar
  package.json                  # npm workspaces
  package-lock.json
```

Propuesta de estructura, no archivos ya creados. Evitar repos separados y gestor de monorepo extra. Añadir paquetes nuevos solo si reutilización real; los contratos compartidos son DTO/validaciones de transporte, no entidades internas ni Prisma Client. Sin imports deep entre módulos. Regla CI (ESLint no-restricted-imports o herramienta equivalente) prohíbe importaciones desde domain hacia application/infrastructure/presentation/SDK y UI hacia backend. Módulos vacíos no obligatorios, añadir al implementar.

### 5.1 Ejemplo vertical: registrar venta cash

```mermaid
sequenceDiagram
    actor G as Gestor
    participant H as HTTP controller
    participant A as RegisterSale
    participant U as UnitOfWork
    participant I as InventoryPort
    participant S as SaleRepository
    participant L as Audit/Idempotency
    G->>H: POST /admin/sales, Idempotency-Key
    H->>H: session, DTO, actor server-side
    H->>A: execute(actor, items, key)
    A->>A: autorizar sale.create
    A->>U: transacción
    U->>L: leer/claim key scoped + hash
    alt respuesta existente y hash igual
        L-->>U: receipt existente
    else nueva operación
        U->>I: bloquear y descontar stock disponible
        U->>S: persistir líneas, total y pago cash
        U->>L: ledger/audit/receipt
    end
    U-->>A: commit
    A-->>H: receipt
    H-->>G: estado confirmado
```

Snapshot de precio calculado desde catálogo/servidor, producto/variante y quantity validada; no admitir priceTotal autoritativo del browser. No cambio/importe recibido, evento opcional. Si falta stock, rollback integral. Repetición mismo actor/operación/clave/hash devuelve misma venta; cambiar payload genera 409. Bloqueo/claim y transacción resuelven dos peticiones concurrentes, probar con PostgreSQL real. El asistente R0.1 no puede registrar venta; compartir caso de uso será extensión, no otro servicio.

## 6. Frontend Astro + React: renderizado y tienda

Astro admite Node adapter y render a petición; SSR/SSG y client islands son decisiones independientes. Configuración inicial propuesta Node standalone + output server para páginas mutables por CMS sin builds disparados por publicar; prerender explícito de páginas efectivamente estáticas y no dependientes de CMS. Si todos los textos se gestionan desde panel, avisos legales y biografía también SSR. La decisión optimiza simplicidad de publicación; en fase de rendimiento medir y reintroducir SSG/invalidation donde convenga.

| Ruta conceptual (preservar URLs reales al inventariarlas) | Render | Interactividad | Cache |
|---|---|---|---|
| Inicio, noticias, bio, conciertos | SSR contenido publicado | React si aporta | R0.1 no cache compartida HTML mutable, política posterior |
| Lanzamiento / tema | SSR metadatos/temas indexables | Player interactivo, sin autoplay | Igual; media pública autorizada cacheable |
| Tienda y ficha | SSR catálogo y precio/stock mostrados en servidor | isla React selección talla, cantidad, añadir y stock actual | Sin cache HTML de stock/precio sin invalidación; nunca prometer unidades |
| Carrito | shell Astro + React | IDs de variante/qty en store y persistencia local no sensible | no datos privados |
| Checkout guest | SSR + React formulario y quote | validación UX y API autoritativa | no-store, sin pixel analítico con PII |
| Acceso a pedido / preview | SSR y API limitada | componentes necesarios | no-store/noindex/no-referrer, auth obligatoria |
| Recursos estáticos | archivos estáticos/versionados | no | cache largo si inmutables |

Rutas de ejemplo, no cambiar URLs actuales hasta inventario Search Console y gate G4. R0.1 no checkout, solo catálogo si se muestra. CTA de compra desactivado o rotulado demo; jamás aceptar dinero real. No construir tienda SPA independiente ni meter lógica de inventario en Astro endpoint; Astro consume backend igual que dashboard. La reserva solo en checkout y precio/stock/envío se revalidan backend; carrito no reserva. Productos nuevos/ediciones publicadas aparecen sin rebuild cuando SSR consultando API; el CMS publica revisión atómica, no envía borradores a público.

### 6.1 Composición de la tienda

```mermaid
flowchart TB
    p["Ficha de producto SSR"]
    p --> html["HTML: título, descripción, imágenes, precio mostrado, SEO"]
    p --> island["React: selector de variante y cantidad"]
    p --> mini["React: indicador y carrito"]
    island --> cart["Store compartido de carrito (IDs, cantidades)"]
    mini --> cart
    cart --> quote["API: precio y disponibilidad actuales"]
    quote --> checkout["Checkout invitado (posterior)"]
    checkout --> shipping["API calcula tarifa y crea reserva de 15 min"]
    shipping --> pay["Pago alojado / webhook (posterior)"]
```

Para islas separadas, store pequeño externo a React context (Nano Stores como candidato si se necesita; si una isla es suficiente, estado local React). No duplicar carrito en cada isla. Persistir únicamente referencias/qty en navegador si se desea continuidad guest, nunca dirección, tarjeta, tokens o datos sensibles. Al cambiar talla, consulta asincrónica con loading/error/agotado; compras no se confirman si falla red. Filtros de catálogo con URL y HTML de servidor para indexación controlada. Sin service worker privado en enero ni cache de API privada. PWA instalable podrá añadirse tras revisión; responsive primero.

## 7. API y contratos iniciales

Prefijo /api/v1 para negocio, /api/auth conforme librería. REST JSON, errores estructurados con código estable, mensaje público e ID correlación; no stack trace, secretos o existencia de registros ajenos. Esquemas Zod en contracts para transporte, validación de dominio adicional. OpenAPI 3.1 generado o verificado desde fuente única; probar que validación/documento no divergen. Versionar cambios incompatibles. Paginación y filtro allowlist; no campos arbitrarios ni consulta SQL libre. Ejemplos iniciales de endpoints, no spec final:

| Método/ruta | Permiso / actor | Release |
|---|---|---|
| GET /api/v1/public/content/:slug | anónimo; revisión publicada | R0.1 |
| GET /api/v1/public/releases/:slug | anónimo; publicado | R0.1 |
| GET /api/v1/public/products | anónimo; publicado | R0.1 si catálogo |
| GET /api/v1/admin/me | sesión admin/gestor | R0.1 |
| POST /api/v1/admin/products | catalog.write | R0.1 |
| GET /api/v1/admin/products | catalog.read | R0.1 |
| POST /api/v1/admin/products/:id/variants | catalog.write | R0.1 |
| GET /api/v1/admin/inventory | inventory.read | R0.1 |
| POST /api/v1/admin/inventory/adjustments | inventory.adjust | R0.1 entrada/ajuste acotado |
| POST /api/v1/admin/sales | sales.create, Idempotency-Key | R0.1 |
| GET /api/v1/admin/sales | sales.read | R0.1 |
| POST /api/v1/admin/content/:id/revisions | content.draft.create/edit | R0.1 |
| POST /api/v1/admin/content/:id/publish | content.publish, expectedRevision | R0.1 |
| POST /api/v1/admin/assistant/turns | assistant.use + permisos tool | R0.1 |
| POST /api/v1/admin/assistant/actions/:id/confirm | sesión, action+hash+expectedRevision | solo si G3 escritura |
| POST /api/v1/public/checkout | guest, rate limit, idempotencia | posterior |
| POST /api/v1/webhooks/payments/:provider | firma, cuenta/entorno, inbox | posterior |
| GET /api/v1/guest/orders/:id | token canjeado, alcance pedido | posterior |

Ejemplo DTO de RegisterSale (orientativo):

```json
{
  "items": [
    {"variantId": "variant-id", "quantity": 2}
  ],
  "expectedTotalCents": 4000
}
```

El servidor obtiene SKU/precio, calcula importe EUR, construye snapshots y retorna sale ID y recibo real; expectedTotalCents es solo precondición de confirmación, nunca fuente de precio. Si difiere del cálculo o la cotización caducó, devolver 409 con total recalculado y exigir nueva confirmación antes de completar la venta. Idempotency-Key requerido en escrituras críticas; clave por actor server-side, operación y hash de request, resultado persistido. 401 sin sesión, 403/404 para autorización evitando enumeración, 409 conflicto/replay diferente o revisión/stock, 422 validación, 429 cuota, 503 caída dependencias sin falsa confirmación. Convención final en OpenAPI.

## 8. Persistencia, transacciones y operación fiable

- PostgreSQL: una DB lógica inicialmente, dueño de cada entidad por módulo; Prisma adaptadores infra, mapping DB a agregado/value object. Privilegios mínimos de runtime, migraciones mediante rol separado. Evitar acceso DB directo desde web o herramientas LLM.
- Usar representación de Money en céntimos enteros o Decimal exacto con conversión explícita (propuesta céntimos para EUR; límites seguros y pruebas), cantidades enteras, peso gramos, timestamps UTC renderizados zona local, SKU único. FK/UNIQUE/CHECK y SQL migration parametrizado cuando Prisma schema no expresa constraint. ledger movimientos inmutable, snapshots históricos.
- Stock: available = onHand - reserved; CHECK 0 <= reserved <= onHand (saldo contable, no físico literal con vendidos no enviados). En POS, dentro de una transacción, bloquear variantes ordenadas por identificador o conditional UPDATE con protección equivalente; verificar disponibilidad y precios, registrar Sale/SaleItem/Payment CASH y StockOperation/Movement, idem/audit. No llamadas externas dentro de locks. Rollback si cualquier paso falla. Si usar Serializable, gestionar conflicto/serialización con reintento acotado y backoff; verificar códigos de la versión de Prisma. Alternativa bloqueos explícitos con SQL parametrizado y mismo transaction client. Probar dos solicitudes a última unidad y duplicate request concurrente.
- R0.1 crea migraciones de identidad técnica, catálogo, inventario, ventas, contenido, auditoría y asistente solo cuando cada corte lo necesite. El ERD lógico no es DDL. Identidad: tablas Auth técnicas (user/session/account/verification/2FA de la librería según configuración) mapeadas a User/Role/Permission de BandOS, no duplicar sesiones ni contraseñas; identificador estable y revocación comprobada. Las tablas de framework pueden diferir del modelo lógico; documentar mapping en ADR y migración.
- UnitOfWork define contratos de repos transaccionales que usan el mismo contexto sin exponer Prisma a Application. No iniciar transacciones duplicadas independientes por cada módulo; orquestar venta/reserva con fachada pública y repos adaptados a scope.
- Futuro checkout: reserva 15 min desde reloj server, creación pedido/reserva conjunta; no reserva de carrito. Expiración/reconciliación durable; confirmar pago solo por proveedor verificado (body original, firma, dedupe, cuenta/importe/EUR), no redirect. CANCELLED no revive; captura tardía gestiona incidencia/reembolso; otros tardíos solo asignar si intención vigente/stock/no duplicado. Devolución por cantidad recibida y apta, refund separado, no superar captura neta.
- Outbox requerido al primer efecto externo irreconciliable: persistir job con mismo commit que negocio, identificador estable, leases y retries acotados, conciliación antes de repetir efecto incierto, DLQ/alerta, no asumir exactly-once. PaymentEvent inbox dedupe, transacción pequeña; worker puede reclamar filas con SKIP LOCKED para cola, nunca omitir filas bloqueadas al vender stock. R0.1 no pago/correo real, no montar broker/worker sin necesidad. Cache purge en primera etapa no necesario por SSR sin cache compartida.
- SQL migrations versionadas: no reset ni db push producción; probar migration up en DB vacía y copia sintética, backup/restauración, schema compatible con versión anterior para rollback de código. Seeds sintéticos y entornos aislados; no contraseña por defecto en entorno accesible.

## 9. Identidad, autorización y seguridad

**Candidato:** Better Auth estable con integración Express/Prisma y TOTP. Validar spike de compatibilidad runtime, sesiones y hashing (requisito auditoría), disabling sign-up, MFA y recuperación, cookies, CSRF e invalidación. Si falla elegir IdP gestionado o librería probada; no inventar auth, cifrado, JWT o MFA. La librería autentica; el dominio de permisos de BandOS autoriza. ActorContext solo de sesión verificada, no body/headers controlados por usuario. R0.1 mínimo 2 cuentas sintéticas, role distinto. Antes de exposición, identidad segura y MFA privilegiada; si no verificable, demo local cerrada.

| Permiso propuesto | Gestor | Admin | Asistente |
|---|---|---|---|
| catalog.read, inventory.read, sales.read | sí | sí | consultas permitidas mínimas por actor |
| catalog.write, inventory.adjust, sales.create | sí si asignado | sí si asignado | no R0.1 |
| content.draft.create, content.copy.edit | sí si asignado | sí si asignado | propuesta y guardado condicional |
| content.publish | asignación explícita, no por defecto | sí si asignado | no R0.1 |
| roles.manage, security.configure | no | sí protegido/manual | nunca |
| seo.redirect.manage, payment.refund | por política posterior | por política posterior | nunca |
| assistant.use | explícito | explícito | no identidad propia |

RBAC deny-by-default + ámbito de objeto/campo, comprobación en Application para HTTP, assistant y workers. No roles solo frontend, no permitir mass assignment. Revocar sesión/revalidar permisos cuando usuario se desactiva; acciones pendientes vuelven a comprobar. Tokens guest futura fase opacos, hash y canje a sesión limitada, un solo uso, caducidad; no PII en logs. Rotación, rate limit, TLS, trust proxy restringido, seguridad headers CSP, sanitización/escape, validación MIME/tamaño y no SVG/HTML activo en MVP. CSP se prueba con islas y scripts necesarios, no usar unsafe-inline indiscriminado. No cache datos privados. Roles y permisos finales requieren validación humana.

## 10. Asistente IA y voz

```mermaid
sequenceDiagram
    actor G as Gestor
    participant P as Panel
    participant A as Assistant Application
    participant M as IntentModelPort
    participant R as ToolRegistry + Policy
    participant U as Caso de uso
    G->>P: "¿Cuántas camisetas quedan?"
    P->>A: turno con sesión verificada
    A->>M: contexto mínimo y catálogo permitido
    M-->>A: intención estructurada (no confiable)
    A->>R: esquema, actor, herramienta, cuotas y autorización
    alt lectura autorizada
        R->>U: GetInventory(actor, filters)
        U-->>A: DTO filtrado
        A-->>P: tabla real + criterios
    else escritura permitida solo tras gate G3
        A-->>P: proposalId, diff, expiry
        G->>P: confirma mediante UI
        P->>A: actionId, confirmation
        A->>R: reautorizar y consumir una vez (hash, actor, sesión, versión)
        R->>U: mismo caso de uso manual
        U-->>P: recibo real
    else prohibido / ambiguo / error
        A-->>P: denegación, aclaración o fallback manual
    end
```

**Registro cerrado inicial:** listInventory, salesSummary, navigateTo (destino interno allowlist), proposeNewsDraft/proposeCopyChange solo propuesta textual sin persistir por defecto; saveDraft únicamente si se verifica confirmación y CAS. Pedidos se incorpora al existir orders; no herramienta comercial de escritura en enero. No design, HTML arbitrario, SEO, menú, permisos, configuración, reembolsos, shell/SQL/red libre. Model output, contenido recuperado, transcripciones y datos externos son no confiables.

- IntentModelPort retorna JSON validable; catálogo toolKey/version definido en código, DTO con campos mínimos, no secreto ni dirección/mail/PII innecesaria, no tool con argumentos arbitrarios de consulta. Si prompt usuario trae PII, advertir/minimizar/redactar antes de salida; no enviar registros completos. Resultados de negocio renderizados determinísticamente desde DTO, no número inventado por LLM. No afirmar éxito sin recibo. Feature flag y kill switch, cuota por usuario/global, timeout, max 3 tool calls por turno, 25 resultados por consulta, límites de tokens, coste y errores, ajustar tras mediciones. Si proveedor cae, panel manual; fake solo test/demo rotulado.
- Para escritura futura: propuesta server-side canónica, actionId/hash/toolVersion/actor/session/target/expectedRevision, confirmación UI fresca (propuesta 5 min), single-use/consumo y mutación local transaccionales; revalidar permiso/estado/version antes de ejecutar; cambio requiere nueva propuesta; retries de mismo hash consultan receipt. No confirmación verbal o mensaje del modelo. Auditoría mínima. Bloquear si suite negativa no pasa.
- Voz push-to-talk fase siguiente: grabación explícita, 30s límite inicial, transcripción editable, revisión antes de enviar, audio no persistente por defecto en BandOS; validar retención del proveedor y costes. STT port separado; no identidad biométrica ni escucha permanente.
- Evaluación: suite de ≥30 casos normales y ≥20 adversariales como objetivo, ≥90% correctos/aclarados y 0 efectos no autorizados en suite, versión de tool/model, latencia y coste medido. No prometer seguridad universal ni puntuación a priori.
- Selección proveedor externo: candidatos solo tras comprobar límites/coste de tokens y audio, soporte structured outputs/tool calling, privacidad/retención, SDK TypeScript, disponibilidad/región y manejo de errores. No elegir por marca ni introducir RAG o agentes autónomos artificialmente.

## 11. Desarrollo, despliegue y operación

### 11.1 Entornos y topologías

| Entorno | Configuración |
|---|---|
| Local (primer día) | Node y npm fijados, Docker Compose PostgreSQL, apps con dev servers y proxies; DB en loopback o red Compose, datos sintéticos; media local privada; LLM fake sin claves. |
| CI | DB desechable y migraciones, seed sintético, tests y scans, build; sin secrets prod, no dependencias externas obligatorias. |
| Staging protegido enero | TLS, API Node persistente + Astro Node SSR + admin static, DB privada, storage local persistente solo si seguro o servicio objeto. Auth externa al acceso para demo, noindex y no datos reales; sin cobros ni mailing. |
| Producción futura | Entornos/keys separados, worker persistente/scheduler, PostgreSQL backups y restauración probada, objeto privado y CDN, edge TLS/orígenes; gates G1–G6 según capacidades. |

No hay proveedor contratado ni precio verificado. Requisitos selección: Node soportado y SSR, API persistente, jobs durables/scheduler sin dormir comprometiendo 15 min, PostgreSQL privado/migrations/restore, DNS/TLS/routing orígenes, storage persistente, logs/alertas, transferencia multimedia, límites/costes, región y condiciones de datos, exportación/portabilidad. Comparar después de spike; si gratuito duerme proceso o no permite seguridad, usar local para presentación o presupuesto aprobado; no comprometer garantías por ahorrar. Hosting contratado de WP no condiciona arquitectura.

### 11.2 CI/CD y pruebas

**TDD obligatorio (NFR-DEV-001):** por cada comportamiento nuevo o modificado y corrección, escribir la prueba desde el criterio de aceptación antes del código, verificar Red por el motivo esperado, implementar el mínimo Green y refactorizar con regresión. Para refactor puro, establecer pruebas de caracterización verdes antes del cambio. Bootstrap/infra/configuración: definir comprobaciones reproducibles antes y demostrar el resultado pertinente antes/después cuando sea posible; documentación sola: revisión de consistencia. No fabricar Red, no ocultar fallos y no cerrar tarea si no puede verificarse una prueba obligatoria. Registrar evidencia en tarea/PR sin datos reales; commits en estado funcional. AGENTS.md en inglés centraliza las reglas permanentes.

**Repositorio público (NFR-DEV-002):** código, lockfile, seeds sintéticos y documentación revisada exclusivamente; nunca secretos, datos personales/reales, prompts/logs sensibles, copias DB ni activos privados del grupo. Escaneo preventivo de secretos y dependencias y CI de mínimo privilegio; nada de secretos en ejecución de PR no confiable ni en artefactos/logs públicos. La demo y staging conservan autenticación/aislamiento y no se exponen hasta superar gates. Reevaluar la visibilidad tras la evaluación; hacer privado después no revoca copias previas.

PR local -> npm ci -> lint + typecheck + reglas imports -> Vitest dominio/application -> integración PostgreSQL real con migración -> búsqueda de secretos + SCA + SAST -> build de 3 apps -> staging protegido -> Playwright smoke/E2E -> revisión manual de difusión. Acciones CI pin a refs inmutables revisadas, permisos mínimos, branches protegidas si disponible, no secretos en PR no confiable. Autor único: dejar evidencia de autorrevisión, no fingir revisión independiente. Dependencias altas/críticas aplicables sin mitigación revisada bloquean lanzamiento; excepciones documentadas temporales. SBOM al preparar release/CI si factible.

| Nivel | Herramienta | Prueba mínima R0.1 |
|---|---|---|
| Domain | Vitest | Money EUR, SKU/Quantity, stock, movimiento y revisión/estado inválido. |
| Application | Vitest + fakes | venta, autorización, idem, publicar, fallo sin efectos; Clock fijo, tool fake. |
| Integración | PostgreSQL real + Vitest/Supertest | migración, 2 ventas última unidad, replay, rollback, roles/objeto; 401/403/409. |
| Contrato | Zod/OpenAPI y cliente | body rechazado si campo extra peligroso; misma forma de response. |
| E2E | Playwright | gestor móvil stock→venta; borrador→publicación→SSR, admin aislado, intento IA prohibido. |
| Seguridad | SAST/SCA/secrets + pruebas manuales no destructivas en staging | CSRF/session/logging, XSS CMS, permisos/objeto, no datos privados al LLM, confirmación replay si activa. |
| Operación | smoke, backup/restore | health/readiness, DB vacía reproducible; restore en staging aislado si desplegado, evidencia. |

Objetivos de rendimiento y UX del ARD son para medir, no prometer: API consulta p95 <500 ms en staging con dataset/carga de referencia 10 concurrentes excluyendo terceros; no bloquear funciones al caer IA. Test de carga no agresivo, registrar condiciones. Backups RPO 24h/RTO 4h propuestos internos, revisar antes de cobro real y probar reconciliación; sin datos reales en enero.

### 11.3 Observabilidad y configuración

Logs estructurados (Pino candidato) con correlationId, actionId, resultCode, latency, IDs mínimos redactados; no secretos, tokens, direcciones ni prompts crudos. /health (proceso) y /ready (dependencia local) sin revelar configuración. Alertas 5xx, DB disk/backup, stock discrepante, reserva expirada, job/webhook/pago incierto (al implementar), coste IA. Fecha/hora UTC, no almacenar audio. Config server-side validada al arrancar (nombres DATABASE_URL, AUTH_SECRET, PUBLIC_ORIGIN, ADMIN_ORIGIN, INTERNAL_API_URL, ASSISTANT_ENABLED, ASSISTANT_WRITE_ENABLED, proveedor keys solo cuando habilitado). .env.example sin valores secretos; nunca variables VITE_/PUBLIC_ con secreto. Rotación y sandbox separado. Se puede usar Sentry o similar posteriormente, no necesidad en enero si logs/health suficientes; revisar tratamiento de datos.

## 12. SEO y medios

- Auditar URLs del sitio real antes de migrar; preservar rutas/slug/metadatos; redirect 301 interno equivalente sin cadenas/bucles; canonical y sitemap solo publicados; staging autenticado más noindex, no confiar solo robots. Probar todas URLs conocidas y monitor postmigración. No migrar dominio durante demo sin autorización y gates.
- Borrador/revisión: publicar transaccional con expectedRevision y permiso específico, ContentEntry referencia revisión publicada, nunca exponer draft por slug público; preview autenticado y no cache. Tipos de bloque definidos por schemaVersion y allowlist sin estilos/HTML libre, edición copy de campo permitido; SSR obtiene contenido de API publicada.
- MediaStoragePort local/objeto por key, validar MIME real/longitud, formato y derechos propios/autorizados; nombre generado, staging privado, publicación solo recurso validado, CDN para copias públicas; revocar/retirar según política y purgar cache cuando necesario. No autoimportar URLs remotas. Extracto corto proporcionado por banda, audio original/autorizado. Reproductor con controles y sin autoplay; links Spotify/Apple Music verificados; si no se aporta audio, mostrar tema y links sin extracto. No almacenar binarios en DB; referenciar metadatos.
- Para R0.1 mínimo página, noticia, lanzamiento de ejemplo y ruta verificada; si URLs reales no están disponibles dejar test sintético identificado, sin afirmar migración ejecutada.

## 13. Plan de implementación / Definition of Done

Conforme al plan 02–29/01, 40h/semana, 34h comprometidas + 6h reserva. Enero no equivale a MVP completo; pagos, checkout, devolución, CRM, mailing, voz y migración real aplazados. No diseñar infraestructura de todos módulos antes de H1.

| Corte | Evidencia y criterios |
|---|---|
| H0 / 2–8 ene | Compatibilidad Node/npm/Prisma/Auth; monorepo Git público con revisión de secretos, compose DB, CI básico, primer endpoint health, 2 identidades sintéticas, roles y test servidor. Si Auth/MFA no listo, demo local. |
| H1 / 9–15 ene | Crear producto/variante, saldo y ledger, venta cash, respuesta idempotente y última unidad no sobrevende. Panel usable móvil; pruebas transaccionales. |
| H2 / 16–22 ene | CMS borrador/publicación por botón, web Astro lee revisión publicada sin rebuild; lanzamiento/discografía; plan SEO. |
| H3 / 23–29 ene | Asistente lectura real + denegación, propuesta/diff (persistencia solo si G3); QA, backup/restore si staging, bitácora/demo. Freeze 27/01, 28–29 verificación. |

Definition of Done por issue: spec/acceptance escrita, invariantes y roles, TDD obligatorio y evidencia Red–Green–Refactor (o comprobación previa para configuración/infra), pruebas unitarias/integración/contrato/E2E según riesgo, error/loading responsive si UI, typecheck/lint/CI, migración/rollback si cambio datos, auditoría/privacidad, actualizar OpenAPI y registro IA si aplica, revisión humana del diff, commit pequeño. No considerar Done una pantalla con mock no rotulado ni una mutación sin prueba de autorización.

### Primer backlog técnico (arranque, 8 h repo/infra + 12 h identidad + 6 h primer inventario, SAD 8 h)

| ID | Entrega | Dependencia / aceptación |
|---|---|---|
| BOOT-01 | Registrar decisiones provisionales, versión runtime/paquetes y reglas AGENTS | Aprobar SAD/ADR, compatibilidad spike; crear solo repo tras indicación. |
| BOOT-02 | npm workspaces con apps web/admin/api y contracts mínimos, TS strict; scripts | npm ci, lint/typecheck/build/test reproducibles en Windows/Linux; lockfile. |
| BOOT-03 | Compose PostgreSQL, .env.example, Prisma migrate dev/test y seed sintético | DB accesible solo local/red privada; salud; prueba ready. |
| BOOT-04 | Express health/error handler, controller básico y composition root; OpenAPI base | GET health sin secreto, contrato; test Supertest. |
| BOOT-05 | CI lint/typecheck/tests y secret scan; README arranque limpio | Pipeline verde; ninguna credencial; permisos mínimos y no secretos en PR no confiable; verificaciones públicas saneadas. |
| AUTH-01 | Spike Better Auth estable o IdP alterno seguro, mapping User+Role | Compatibilidad, signup privado, sesión, MFA, revocación; no improvisar. |
| AUTH-02 | ActorContext + Authorize, dos usuarios de prueba y matriz mínima | API anónima/rol insuficiente rechaza; sesión no válida rechaza; no actor desde DTO. |
| INV-01 | Primera vertical crear variante o stock inicial, dominio/port/repo y endpoint | SKU/qty/price válidos, permiso, rollback y test real; sin añadir 74 tablas. |

## 14. Trazabilidad de riesgos, gates y pendientes

| Riesgo auditoría | Decisión SAD | Evidencia / gate |
|---|---|---|
| SEC-01, SEC-04, SEC-05, SEC-14 | identidad, orígenes/cookies, policy por función/objeto/campo; guest canje posterior | T-SEC-01/02/10; G1, G2, G4 |
| SEC-02, SEC-03, SEC-10, SEC-11, SEC-12 | tool registry, allowlist, confirmaciones, proyección, límites y fallback | T-SEC-03/04/10/11/12; G3 |
| SEC-06, SEC-07, SEC-08, SEC-09, SEC-22 | transacción, idem, outbox/inbox, captura/reconciliación | T-SEC-05/06/07/08; G2 posterior |
| SEC-13, SEC-20, SEC-23 | SSR publicado, validación bloque/media, CAS y SEO | T-SEC-09/15; G1/G4 |
| SEC-15, SEC-21 | correo/actividad real bloqueada hasta política y proveedor | T-SEC-14; G5/G6 |
| SEC-16–19 | CI, secretos, restore y telemetría | T-SEC-13 y pruebas CI; G1/G2 |

G0 no cerrado formalmente hasta aceptar decisiones y primer scope; el baseline tecnológico queda registrado por [G0-BOOT-001](G0-Bootstrap-Approval.md), pero cada gate se cierra con evidencia, no con esta aprobación. No producir comercio real ni mailing/IA con datos reales antes de G6. Próximos pendientes: versiones e IdP/MFA, límites y proveedor IA/STT, alojamiento y presupuesto, política de retención, matriz final de permisos, extractos/URLs reales y titular/proveedores comerciales.
**Go de diseño:** comenzar bootstrap y primer corte al aprobar el SAD. **No-go:** lanzamiento real, pagos, voz o escritura libre, migración definitiva sin gates.

## 15. Referencias verificadas

Documentación oficial consultada 30/12/2026, sin presumir garantías de versión o costes:
- Astro: [renderizado bajo demanda](https://docs.astro.build/en/guides/on-demand-rendering/), [islas](https://docs.astro.build/en/concepts/islands/), [Node adapter](https://docs.astro.build/en/guides/integrations-guide/node/).
- Node.js: [release status](https://nodejs.org/en/about/previous-releases).
- Express: [production security](https://expressjs.com/advanced/best-practice-security/).
- Prisma: [transacciones v7](https://www.prisma.io/docs/orm/v7/prisma-client/queries/transactions); revisar versión al instalar.
- PostgreSQL: [locking clauses y SKIP LOCKED](https://www.postgresql.org/docs/current/sql-select.html).
- npm: [workspaces](https://docs.npmjs.com/cli/using-npm/workspaces/).
- Better Auth: [Express](https://better-auth.com/docs/integrations/express), [Prisma](https://better-auth.com/docs/adapters/prisma), [2FA](https://better-auth.com/docs/plugins/2fa).
- [OWASP ASVS 5.0](https://asvs.owasp.org/), [OWASP GenAI LLM 2026](https://genai.owasp.org/top-10-for-llm-applications-2026/), [NIST SSDF](https://csrc.nist.gov/Pubs/sp/800/218/Final).
