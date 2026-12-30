# BandOS | Análisis de requisitos (ARD)
**v0.4 · 30/12/2026 · consolidación para validación**

**Cambios v0.4:** TDD obligatorio en todo comportamiento ejecutable; repositorio público durante desarrollo y evaluación, con documentación y datos sintéticos revisados. Se conservan requisitos funcionales y prioridades.

**Control de cambios:** v0.2 incorporaba SOLID, Clean Architecture, decisiones de CMS/comercio; se añade RF-AST, aceptación de riesgos y objetivos de seguridad/operación. Se conserva el alcance funcional acordado y se distingue alcance objetivo, entrega académica propuesta y activación real. La v0.2 completa no está disponible como archivo guardado: esta revisión reconstruye sus decisiones de la conversación y del modelo v0.1; no pretende reproducir literalmente todo el documento anterior. Las prioridades y límites técnicos nuevos son propuestas pendientes de aceptación.

## 1. Problema y objetivos

Una banda de música pequeña con 3–5 gestores necesita una única plataforma de trabajo para actualizar la web pública, gestionar merchandising y comunicaciones. Hay compañeros con poca experiencia tecnológica. La IA de desarrollo es parte del proceso del máster; la IA dentro del producto se justifica exclusivamente como interfaz operativa accesible y opcional, no como dependencia de las funciones básicas.

- Centralizar inventario, ventas y pedidos con trazabilidad.
- Gestión web desde un panel propio (sin WordPress en el panel), responsive y apto para móvil.
- Conservar la indexación actual en una migración controlada.
- Facilitar consulta y edición a usuarios poco tecnológicos, incluyendo texto/voz.
- Documentar, probar y desplegar mediante un ciclo de desarrollo asistido por IA, con revisión humana y seguridad desde el diseño.

## 2. Actores y acceso

| Actor | Capacidades funcionales |
|---|---|
| Visitante | Contenido público, conciertos, discografía, tienda. |
| Comprador invitado | Comprar sin cuenta, consultar su pedido mediante acceso limitado, iniciar devolución de su pedido. |
| Gestor | Inventario, ventas, pedidos, edición y comunicaciones según permisos concretos. |
| Administrador | Capacidades asignadas + configuración y gestión de usuarios; no autoriza automáticamente herramientas del asistente. |
| Proceso interno | Caducidad de reservas, jobs, webhooks y reconciliación; identidad y poderes limitados por servicio. |
| Proveedores externos | Pago alojado, email, storage, LLM/STT; no tienen acceso directo a la DB. |

Roles iniciales propuestos GESTOR/ADMIN; permisos granulares por función/objeto/campo. Matriz final pendiente. No cuentas compartidas. Invitado no es usuario de panel ni dispone de asistente. Todo acceso denegado por defecto.

## 3. Requisitos funcionales (alcance funcional objetivo)

Prioridad propuesta de **entrega académica**, M=imprescindible corte principal, S=siguiente si hay capacidad, L=posterior. No es renuncia al alcance completo. La demo usa datos sintéticos y sandbox. No habilitar un módulo real sin sus gates de auditoría.

| ID | Requisito | Prioridad |
|---|---|---|
| RF-ID-001 | Identidades individuales, invitar/desactivar usuarios, sesión, roles/permisos, MFA y recuperación segura. | M |
| RF-ID-002 | Auditoría de acciones sensibles con actor, origen, resultado y correlación; no secretos. | M |
| RF-INV-001 | Productos con categorías, variantes/tallas, SKU, precio EUR, peso por variante y media. | M |
| RF-INV-002 | Único almacén lógico; onHand, reservado y disponible, movimientos/ajustes auditados. | M |
| RF-INV-003 | Alerta stock bajo, consulta y búsqueda móvil, historial. | M |
| RF-POS-001 | Registrar venta presencial cash con total cobrado; no importe entregado/cambio; evento opcional. | M |
| RF-POS-002 | Anular error inmediato con motivo y compensación; si operación completada real, devolución. Criterio temporal/permiso pendiente. | M |
| RF-SHOP-001 | Catálogo público, carrito y checkout invitado, datos mínimos, EUR. | M |
| RF-SHOP-002 | Reserva en checkout por 15 minutos, no en carrito, sin sobreventa. | M |
| RF-SHOP-003 | Pago alojado online en sandbox; verificación de eventos, deduplicación, contingencias. Proveedor y titular por resolver. | M |
| RF-SHOP-004 | Pedidos: preparación, envío, seguimiento, cancelación previa al envío y consulta autenticada del invitado. | M |
| RF-SHIP-001 | Países ES/UE habilitados; tarifas por peso de variante × cantidad + peso de embalaje global una vez; tramos sin intersecciones. LATAM y resto aplazados. | M |
| RF-RET-001 | Devolución parcial/completa de compra presencial u online; inicio comprador (online verificado) o gestor; inspección y reincorporación solo cuando proceda. | M (ruta mínima) |
| RF-RET-002 | Reembolso según motivo/política, incluye gastos de envío cuando corresponda; límites y trazabilidad; cambios de talla/producto, sin reembolso cuando diferencia cero. Política de diferencias y devoluciones en cadena por decidir. | S (alcance completo) |
| RF-CMS-001 | Gestión de toda web desde panel por tipos de bloque y revisiones borrador/publicado, media autorizada, menú. | M (tipos acotados) |
| RF-CMS-002 | Noticias, conciertos, datos de grupo y publicaciones; edición tipada, previsualización, publicar/retirar con permisos. | M |
| RF-DISC-001 | Álbum/EP/single, temas ordenados navegables, extractos cortos propios/autorizados y links Spotify/Apple Music; límites/formatos por validar. | M (un lanzamiento demostrable) |
| RF-SEO-001 | Inventario URL actuales y baseline, preservar paths, mapping 301 equivalente, metadatos/canonical, sitemap, robots, staging protegido y verificación antes/después de migrar. | M (plan y pruebas; migración real gate G4) |
| RF-CRM-001 | Contactos profesionales separados de compradores, etiquetas, listas, preferencias e historial. | S |
| RF-MAIL-001 | Comunicación individual o por listas, plantillas, borradores, revisión, supresión y dedupe; envío controlado y trazabilidad. | S |
| RF-MOB-001 | Todas funciones principales accesibles en móvil; responsive primero, PWA instalable opcional sin operaciones offline persistentes. | M |
| RF-AST-001 | Asistente privado para gestores/administradores mediante texto. | M |
| RF-AST-002 | Voz push-to-talk, transcripción editable, confirmación de texto antes de cualquier efecto; audio no persistente por defecto. | S |
| RF-AST-003 | Interpretar intención y proponer invocación estructurada a herramientas estrechas que reutilizan casos de uso. | M |
| RF-AST-004 | Aplicar permisos vigentes por función, objeto, campo y canal al proponer y ejecutar; ninguna escalada por rol admin. | M |
| RF-AST-005 | Mostrar diff/objeto/efecto e identificar operación; confirmación explícita de UI, única, caduca y ligada a acción exacta. | M |
| RF-AST-006 | Consultas de stock, pedidos y ventas; resultados de backend tipados, filtrados y paginados. | M |
| RF-AST-007 | Proponer publicación y editar campos de copy autorizados de bloques existentes; revisión de borrador, sin cambios de diseño. | M |
| RF-AST-008 | Prohibir cambios de estilos, estructura, rutas, SEO, menú, permisos, configuración, cobros/reembolsos, SQL/shell y red libre; incluso admin. | M |
| RF-AST-009 | Registrar acción, actor, herramienta/version, autorización, confirmación, ejecución y resultado real, sin prompts o secretos crudos en logs. | M |
| RF-AST-010 | Panel y móvil accesibles con salida estructurada y fallback convencional. | M |
| RF-AST-011 | Pedir aclaración ante ambigüedad, fallar seguro con proveedor no disponible, respetar cuotas/límites. | M |
| RF-AST-012 | Toda funcionalidad principal debe ser posible sin IA. Feature flag y kill switch. | M |
| RF-AST-013 | Publicación pública solo con permiso específico + confirmación exacta; se integra cuando el CMS convencional esté probado. Envío, ajustes, cambios de pedidos o ventas por IA no en el corte M. | S |

**Fuera del primer alcance:** múltiples almacenes, multi-banda/multi-tenant, monedas distintas de EUR, compras con cuenta, offline transaccional, POS electrónico, comercio fuera UE, constructor visual arbitrario, IA multiagente autónoma/RAG, audio en tiempo real, redes sociales directas. No se descarta ampliación posterior.

## 4. Reglas de negocio confirmadas

- Reserva única por intento de checkout de 15 minutos y venta POS desde disponibilidad compartida; reloj de servidor.
- La venta/cobro/pedido/envío/devolución tienen estados separados. No asumir reembolso por recepción. En operaciones financieras el servidor calcula y valida; no confirma por redirect del navegador.
- Pedidos y líneas mantienen snapshots de producto, cantidad, precio, peso, envío, política. No reescribir históricos.
- Envíos por peso entero, EUR con precisión fija; dirección en pedido, tarifa versionada/snapshot. País sin tarifa válida bloquea checkout.
- Devolución aprobada/recibida/inspeccionada y reembolso desglosado; sustitución sin reembolso cuando corresponda. Si no se conoce política, requiere decisión humana. No sobrepasar importes/stock; no borrar ventas.
- CMS solo publica una revisión válida; edición no cambia web pública. Discografía mantiene temas ordenados y links permitidos.
- Publicar/enviar acciones con efectos externos requiere autorización, trazabilidad y confirmación según canal; la IA no tiene principal privilegiado independiente.
- El grupo es informal. La demo no trata datos reales ni ejecuta cobros reales; lanzamiento requiere resolver titular, condiciones, proveedores y obligaciones aplicables.

## 5. Requisitos no funcionales y aceptación

| ID | Requisito | Criterio verificable (propuesta) |
|---|---|---|
| NFR-ARCH-001 | Clean Architecture/SOLID, monolito modular, dependency rule. | Dominio TS sin imports ORM/HTTP/SDK; tests arquitectura; puertos e inyección en composition root. |
| NFR-ARCH-002 | Independencia del modelo relacional; no clase/repositorio por tabla. | Reglas expresadas en agregados/VO y casos de uso, no controladores ni Prisma. |
| NFR-ARCH-003 | API documentada y DTOs validados; contratos y adaptadores intercambiables. | OpenAPI, pruebas de contrato, proveedor simulado reemplazable. |
| NFR-DEV-001 | TDD obligatorio para nuevo comportamiento, cambios de comportamiento y corrección de defectos. | Red–Green–Refactor registrado por tarea: prueba escrita antes, fallo por causa esperada, cambio mínimo, refactor y regresión; comprobaciones previas verificables para bootstrap/configuración; revisión de consistencia para documentación. No marcar Done si falta evidencia de un control obligatorio. |
| NFR-DEV-002 | Repositorio público durante desarrollo y evaluación académica. | Datos sintéticos, documentación saneada, lockfile, escaneo de secretos/dependencias, CI de mínimo privilegio y acceso a staging separado. Reevaluar visibilidad después de evaluación. |
| NFR-SEC-001 | Deny-by-default, RBAC granular, autenticación e invitado limitados. | G1/G2; tests negativos por rol/objeto/campo y sesión, MFA, CSRF. |
| NFR-SEC-002 | Datos mínimos, secretos y PII protegidos; no datos reales en desarrollo/demos. | G1/G3/G6; revisión payloads y logs, no-store, almacenamiento privado y estrategia retención. |
| NFR-SEC-003 | Validación/escape en fronteras; CMS y media seguros. | G1/G4; XSS, URLs permitidas, MIME/tamaño, no HTML/script arbitrario. |
| NFR-SEC-004 | Integraciones firmadas y fiables, rate limiting, idempotencia. | G2/G5; webhooks repetidos/falsos, límites y concurrencia. |
| NFR-SEC-005 | Contención del asistente. | G3; allowlist; confirmación ligada a hash/actor/sesión/revisión, reautorización; suite adversarial sin efectos no autorizados. |
| NFR-OPS-001 | Despliegue reproducible, entornos aislados, CI/CD con controles de seguridad. | Tests, SAST/SCA/secrets, migraciones y smoke staging; no vulnerabilidad crítica/alta aplicable sin mitigación revisada. |
| NFR-OPS-002 | Copia y restauración probada DB+media. | RPO 24h/RTO 4h objetivos internos iniciales, medir; revisar antes de producción comercial. |
| NFR-OPS-003 | Outbox durable, reconciliación, fallos recuperables y observabilidad. | Prueba caída worker, reintento seguro, alerta y trazabilidad; webhook backlog objetivo <5 min normalmente. |
| NFR-UX-001 | Responsive/usable por compañeros no técnicos. | 3–5 miembros invitados a pruebas de tareas, mínimo 3 si disponibles; medir tiempo, éxito y errores manual vs asistente; teclado/contraste/labels. |
| NFR-PERF-001 | Presupuesto de rendimiento razonable. | Medir en staging con dataset sintético y carga pequeña (10 concurrentes de referencia, no capacidad garantizada); API consultas p95 objetivo <500 ms excluyendo terceros; no bloquear funciones al caer IA. |
| NFR-AI-001 | Presupuesto IA, timeout y consumo acotados, sin loops autónomos. | Límites configurables iniciales propuestos: 30 s audio, 3 tool calls por turno, resultados paginados ≤25, confirmación ≤5 min, tope diario de solicitudes/coste; validar mediciones y tunear. |
| NFR-AI-002 | Calidad factual y evaluación de IA. | Suite de ≥30 casos normales y ≥20 adversariales; objetivo ≥90% de tareas normales correctamente realizadas o aclaradas y cero ejecuciones no autorizadas dentro de suite; no equivale a garantía universal. |
| NFR-SEO-001 | Preservación de SEO. | Auditoría de todas URLs conocidas; mapeo/canonical/301/sitemap y revisión real en Search Console tras migración; no garantía de ranking. |

Para detalles y gates: Auditoría DevSecOps v0.1. Las métricas son objetivos a medir y negociar; no resultados.

## 6. Decisiones y dependencias pendientes

| ID | Decisión |
|---|---|
| D-01 | Fecha exacta, horas semanales, rúbrica y entregables oficiales del máster. |
| D-02 | Titular jurídico, proveedor de pago/correo y condiciones reales; envío y devoluciones por razón, impuestos y territorios. |
| D-03 | Ventana/permiso anulación, diferencias de precio, devolución de reemplazo y política de pago tardío. |
| D-04 | Rutas del sitio actual, datos de Search Console, duración/formatos/derechos de extractos. |
| D-05 | Matriz final de roles, MFA/identidad, retención y datos personales, límites de agente y proveedor. |
| D-06 | Hosting y presupuesto real, SLA/RPO/RTO, secretos, SMTP y almacenamiento. |
| D-07 | Validar alcance académico recomendado; alcance de diseño no obliga a terminar 100% en una única entrega. |

**Actualización de bootstrap:** G0-BOOT-001 aprueba el stack tecnológico para preparar SPEC-001. Véase [G0-Bootstrap-Approval.md](../architecture/G0-Bootstrap-Approval.md). Esta aprobación no sustituye ni cierra el Gate G0 completo, G1 ni los gates posteriores.

**Gate G0:** validar requisitos, riesgos y alcance de evaluación antes del SAD. Respetar SOLID/Clean Architecture y TDD obligatorio desde primer corte; el código público no implica servicios públicos ni autorización para datos reales. No comenzar implementación de módulos críticos sin criterios de aceptación y controles.
