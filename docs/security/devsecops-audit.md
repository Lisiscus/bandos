# BandOS | Auditoría de diseño DevSecOps
**v0.1 · 30/12/2026 · revisión documental previa al SAD · no es un pentest**

## 1. Dictamen ejecutivo

**GO condicionado para diseñar e implementar cortes verticales; NO-GO para producción comercial o para habilitar escritura autónoma del asistente.** Monolito modular + PostgreSQL es una elección razonable para 3–5 gestores y visitantes públicos. No se justifica Kubernetes, microservicios, Kafka, vector DB o múltiples agentes en el MVP. El mayor riesgo técnico es una autorización incoherente entre panel, API, invitado y asistente; el mayor riesgo operativo son estados monetarios/inventario inconsistentes cuando falla una integración; el mayor riesgo de entrega es la amplitud del alcance.

La auditoría se basa en el modelo lógico v0.1 guardado, las decisiones de conversación y la ampliación del asistente. No hay repositorio de aplicación, API desplegada, configuración real, logs, infraestructura ni resultados de pruebas que verificar. Los hallazgos son riesgos de diseño o requisitos por concretar, no vulnerabilidades explotadas ni certificación de seguridad. Las correcciones propuestas se incorporan a ARD v0.3, diseño funcional v0.4 y dominio/ERD v0.2 como requisitos verificables, **no como controles ya implantados**.

Referencia: OWASP ASVS 5.0.0 (objetivos verificables), OWASP Web Top 10 2025, API Top 10 2023, GenAI LLM Top 10 2026 y NIST SSDF 1.1. Se usa una selección proporcional de controles ASVS (base L1 y controles relevantes de L2 para autenticación, datos, autorización y transacciones); no se declara conformidad con un nivel.

## 2. Superficies y límites de confianza

```mermaid
flowchart LR
    subgraph Untrusted["Clientes no confiables"]
      W[Web pública / invitado]
      P[Panel / móvil autenticado]
    end
    subgraph App["Backend privado lógico"]
      API[API: autenticación, validación, límites]
      AST[Orquestador de asistente]
      G[Gateway de herramientas: política y confirmación]
      UC[Casos de uso / autorización por objeto]
      JOB[Worker de tareas y reconciliación]
      DB[(PostgreSQL privado)]
    end
    subgraph External["Proveedores / datos no confiables"]
      LLM[LLM y STT]
      PAY[Pago alojado]
      MAIL[Correo]
      OBJ[Storage y CDN]
    end
    W --> API
    P --> API
    API --> UC
    API --> AST
    AST --> LLM
    LLM --> AST
    AST --> G
    G --> UC
    UC --> DB
    UC --> JOB
    JOB --> DB
    JOB --> PAY
    JOB --> MAIL
    JOB --> OBJ
    PAY -->|webhook autenticado| API
    MAIL -->|webhook autenticado| API
```

El diagrama es una vista de confianza, no un diseño C4 definitivo. El proveedor de IA no posee credenciales de DB, otros proveedores ni capacidad de red/archivos libre. Solo recibe campos mínimos proyectados por el servidor, preferentemente agregados. Aislar panel, web pública y API mediante rutas/orígenes explícitos y políticas de sesión; el origen de navegador no es autorización. Entornos separados, almacenamiento privado y acceso controlado. La parte pública puede permanecer estática/cacheada cuando API/LLM no estén disponibles; nunca simular confirmación comercial.

**Activos prioritarios:** cuentas y MFA, credenciales de despliegue y proveedores, datos invitados/contactos, existencias/reembolsos, revisiones y rutas SEO, auditoría y backups. **Actores:** visitante, comprador, gestor humano, administrador, proveedor externo, worker con identidad propia. Los datos de CMS, contactos, listas, archivos, mensajes, transcripciones y webhooks son contenidos no confiables aunque provengan de un usuario autenticado.

## 3. Registro de riesgos (priorización previa a implementación)

Probabilidad P: 1 baja, 2 plausible, 3 probable sin controles. Impacto I: 1 menor, 2 operativo, 3 exposición de datos/pérdida económica/compromiso o interrupción relevante. P×I: 9 crítico; 6 alto; 3–4 medio; 1–2 bajo. Evaluación cualitativa y contextual, no CVSS. Responsable de implementar: desarrollador individual, con revisión de usuarios para políticas y aceptación. Resultado: 23 hallazgos de diseño (9 críticos, 12 altos y 2 medios) antes de aplicar controles. Todos están **abiertos hasta evidencias**; algunos mitigados sobre el papel en v0.1.

| ID | Hallazgo / escenario | P×I | Control mínimo y evidencia de cierre | Gate |
|---|---|---:|---|---|
| SEC-01 | RBAC nominal sin matriz final; permiso de función no implica acceso a registro/campo. Panel o agente podría revelar otro pedido, exportar contactos o modificar atributos de administrador. | 3×3=9 | Policy Service deny-by-default en Application para función, objeto, campo y actor; DTOs específicos; invitado ligado a un pedido; pruebas de cada rol y rutas directas negativas; rechazar mass assignment. | G1 |
| SEC-02 | Agente con herramientas amplias, prompt injection directa/indirecta (texto de noticia/contacto) o voz mal interpretada. | 3×3=9 | Registro estático y estrecho; intersección de permiso vigente, política del canal y alcance del objeto; separar datos de instrucciones; no SQL/shell/URL libre; ejecutar solo tras validación y confirmación cuando proceda; casos adversariales con 0 acciones no autorizadas. | G3 |
| SEC-03 | Confirmación ambigua/reutilizable, permisos cambian o CMS cambia entre propuesta y confirmación (TOCTOU). | 3×3=9 | Vincular acción canónica, hash, versión de herramienta/revisión objetivo, usuario, sesión, caducidad 5 min propuesta; confirmación explícita de UI, consumo atómico, revalidación; doble clic, payload alterado, revocación y conflicto de versión deben fallar sin efectos. | G3 |
| SEC-04 | Usuarios de gestión comprometidos o compartidos, recuperación débil, tokens en JS, CSRF. | 2×3=6 | Invitación individual, MFA para roles privilegiados (ideal todos), identidad gestionada o librería probada; si local, Argon2id y recovery de un solo uso, rate limit, sesiones revocables; cookie HttpOnly/Secure/SameSite, CSRF para escrituras, expiración e invalidación al cambiar roles; tests login, logout, reset y CSRF. | G1 |
| SEC-05 | Invitado enumeración de pedidos, fuga de enlace por historial, referer o logs. | 3×3=9 | Token opaco aleatorio de alta entropía, hash, propósito, pedido, caducidad, uso único para canje a sesión guest limitada; respuesta uniforme, rate limit, no-store/no-referrer en páginas privadas, no tokens en logs; verificar pedido ajeno y expirado. | G2 |
| SEC-06 | Reservas abusivas y agotamiento del stock; carrera POS/checkout/webhook. | 3×3=9 | Transacción y bloqueo ordenado; restricción 0≤reserved≤onHand; 15 min reloj servidor; job + liberación/reconciliación; límites de cantidad, sesiones, IP y reserva activa; challenge ante anomalías; testar concurrencia y expiración sin sobreventa. | G2 |
| SEC-07 | Webhook falso/repetido/fuera de orden, pago tardío o cancelado, doble captura y reintentos inseguros. | 3×3=9 | Pago alojado; verificación de firma sobre cuerpo original según proveedor, cuenta/entorno, replay, importe y EUR; dedupe del evento, registro durable y conciliación con API del proveedor; no resucitar cancelado; reembolso/incident si pago duplicado o sin stock; sin PAN/CVV. Tests y sandbox. | G2 |
| SEC-08 | Reembolsos/recepción superan importe o cantidad por ejecución concurrente; manipulación de precio/peso desde cliente. | 2×3=6 | Totales y país recalculados en servidor; locks del origen/captura, snapshots; suma acumulada pendiente+procesada, recepción idempotente, compensación trazable; pruebas de manipulación y devoluciones simultáneas. | G2 |
| SEC-09 | Pérdida de efecto externo si aplicación cae tras commit o respuesta de proveedor incierta. | 3×3=9 | Outbox durable en misma transacción; inbox deduplicado; workers con leases, backoff, tope, dead-letter, correlación y reconciliation antes de retry incierto; no prometer exactly-once; prueba kill/restart a mitad de operación. | G2 |
| SEC-10 | Fuga de PII o secretos a LLM/STT, telemetría y conversaciones. | 3×3=9 | Proyección y redacción antes de salir; no direcciones/email, tokens, credenciales o pagos al proveedor por defecto; texto libre puede contener PII: advertencia, minimización, bloqueo/redacción razonable y revisión de proveedor/retención; no audio persistente ni logging de prompts crudos; datos ficticios en demo. Test canarios controlados. | G3 |
| SEC-11 | Respuesta LLM con resultados inventados; HTML, parámetros o CSV manipulados y referencias peligrosas. | 2×3=6 | Resultados de negocio renderizados por UI determinista del backend, no por HTML del LLM; escape/sanitización, URLs allowlist, neutralizar fórmula CSV; no mostrar éxito sin receipt confirmado; probar salida errónea y caída del proveedor. | G3 |
| SEC-12 | Abuso del asistente y STT: bucles, audio enorme, spam, costes y llamadas sin límites. | 3×2=6 | Cuotas por actor/global, presupuesto y kill switch, máximo de audio/tokens/turnos/tool calls y timeout; sin bucles abiertos; fallback manual y alerta de consumo, pruebas de límite y timeouts. | G3 |
| SEC-13 | XSS almacenado por CMS/plantilla/IA, SSRF o subida de archivo activo. | 3×3=9 | Esquemas de bloques, campos permitidos, sanitizador de HTML si necesario, CSP, output encoding; SVG/HTML activos fuera de MVP; almacenamiento cuarentena, validación MIME real+tamaño, nombre generado, procesado seguro, objetos privados hasta publicar. Evitar importación por URL; pruebas XSS/subida y acceso a borrador. | G1/G4 |
| SEC-14 | Filtración por cachés de panel/guest/draft, PWA móvil y preview. | 2×3=6 | Cachear solo contenido público; no-store para API privada, no cache service worker de admin/pedidos, logout limpia estado local, preview autorizado corto y noindex; staging detrás de autenticación; tests offline y caché compartida. | G1/G4 |
| SEC-15 | Mail masivo no autorizado, exposición de destinatarios, rebotes, duplicados, importaciones y abuso de credenciales. | 2×3=6 | Envío individualizado via proveedor, lista de elegibilidad/supresión revalidada justo antes, revisión humana de destinatarios, rate limit, firma webhooks, SPF/DKIM/DMARC antes de producción, no revelar CC/BCC masivo; pruebas de bajas y dedupe. | G5 |
| SEC-16 | Pérdida de secretos/credenciales en repositorio, frontend, CI, IA de desarrollo o logs. | 2×3=6 | Entornos aislados, .env.example sin valores, secret store, credenciales scoped, rotación y revocación, escáner de secretos en CI, no enviar claves ni datos reales a Copilot/LLM; test ausencia de claves en bundle. | G1 |
| SEC-17 | Dependencias/acciones CI comprometidas, código generado por IA no revisado. | 2×3=6 | Lockfile, revisión de dependencias y licencias, SCA/SAST, acciones pin a commit confiable, permisos mínimos CI, revisión humana diffs, SBOM y build reproducible cuando viable; gate para críticos/altos explotables. | G1 |
| SEC-18 | Backups no restaurables, migración destructiva, datos corruptos, único administrador ausente. | 2×3=6 | Backups cifrados fuera de instancia, restauración probada DB+media, runbook, acceso de recuperación a otro miembro autorizado, migraciones expand/contract, backup predeploy, rollback de imagen compatible; ensayo de restauración y failover operativo. | G1/G2 |
| SEC-19 | Sin telemetría útil: retraso de reservas, outbox atascado, pagos discrepantes, 5xx o caída proveedor. | 3×2=6 | Logs estructurados redacted, métricas/alertas y correlation IDs; alertas accionables, health/readiness y reconciliación diaria; prueba de un incidente con trazabilidad. | G2 |
| SEC-20 | Pérdida de SEO por paths, canonicals, staging indexado o redirect abierto. | 2×2=4 | Inventario real y baseline, preservar paths, 301 destino interno final, mapa sin loops, prueba de URLs/robots/sitemap/canonical, monitor de 404 y seguimiento postmigración; no indexar staging (auth además de noindex). | G4 |
| SEC-21 | Reglas de retención/actividad del grupo desconocidas y proveedores sin revisión. | 2×3=6 | Matriz datos/finalidad/acceso/retención por categoría; revisión de titular, condiciones de venta, privacidad y tratamiento de proveedores antes de datos/operaciones reales; no habilitar cobros, mailing o IA real hasta resolver lo aplicable. | G6 |
| SEC-22 | Idempotencia global no acotada al actor y operación; clave reciclada con otro payload. | 2×3=6 | Clave por actor/scope/operación, hash canónico del request, resultado persistido, conflicto si hash difiere, unique y transacción; reconciliar estado incierto antes de repetir; pruebas de replay entre actores. | G2/G3 |
| SEC-23 | Cambios de contenido concurrentes o borrador publicado por accidente; emergencia sin rollback. | 2×2=4 | Versionado inmutable, compare-and-swap expectedRevision, preview/diff real, permisos publicar independientes, restaurar revisión anterior como acción auditada; test edición paralela. | G4 |

### Correcciones concretas del modelo anterior

- El estado CANCELLED es terminal para el cumplimiento: ni siquiera un pago válido tardío puede resucitarlo. Si paga tras expirar y no fue cancelado, propuesta: permitir reasignación atómica solo con intención aún vigente, sin otro checkout sustituto cumplido y sin duplicidad; si no, incidente y reconciliación/reembolso. Validar política antes de habilitar pagos reales.
- Separar stock disponible del almacén contable y de mercancía vendida físicamente aún por enviar. No contabilizar entradas de sustitución/devolución hasta comprobación.
- Las reservas de 15 minutos son un requisito; un proceso retrasado no puede extender la validez por accidente. Reclamación de trabajo durable y bloqueo del agregado.
- Incorporar IdempotencyRecord y OutboxJob al modelo lógico como soporte transversal; no necesitan repositorios de dominio públicos. PaymentEvent sirve de inbox de pagos. La confirmación del asistente no es un mensaje de chat; se genera y se consume en el servidor.
- La capacidad de modificar copy solo incluye campos explícitos del bloque, no HTML, estilos, configuración, rutas, SEO, menú ni enlaces externos arbitrarios. Cambiar una revisión existente requiere expectedRevision. Un borrador no publicado puede persistirse con intención explícita revisable; publicar exige confirmación.
- No se propone agente multiusuario con memoria global, RAG, navegación libre ni acceso directo a APIs de terceros. La degradación segura es regresar al panel convencional.

## 4. Puertas de calidad y puesta en marcha

| Gate | Condición de apertura | Evidencia mínima |
|---|---|---|
| G0 Diseño | Aceptar MVP, matriz permisos y riesgos; presupuesto/hitos; identificar datos e integraciones; ADR de fronteras. | ARD/UC/ERD trazables, threat model, registro de riesgos y pendientes. |
| G1 Base segura | Identidad, autorización, secretos, entornos, backups/restauración y pipeline; sin exposición de PII. | CI verde + autorización en API + prueba restauración + staging protegido. |
| G2 Comercio seguro | Concurrencia, idempotencia, pagos sandbox, trabajador y conciliación; cobertura de reglas y errores. | Test PostgreSQL real, sandbox webhook/duplicados, registro de incidentes y recuperación. |
| G3 Asistente | Read-only y borradores primero; herramientas denegadas, confirmaciones, presupuesto, privacidad, evaluaciones. | Suite adversarial y de tareas normales; cero ejecuciones no autorizadas en suite; reporte de latencia/coste; feature flag. |
| G4 Web/migración | CMS autorizado, pruebas de XSS, previews, auditoría de URL, redirecciones/canonicals y rollback. | Informe de URLs reales y E2E; staging seguro; monitor posterior. |
| G5 Mail | Protección de contactos, elegibilidad, supresión, dominio verificado, envío de prueba. | Sandbox; test de destinatarios y dedupe; revisión de política de comunicaciones. |
| G6 Producción real | Titularidad/condiciones de venta/datos y proveedores resueltos; todos los gates aplicables y riesgo residual aceptado. | Checklist humano fechado; pruebas; planes operaciones. |

### CI/CD mínimo (sin asumir proveedor)

PR -> lint/typecheck -> tests dominio/casos de uso -> tests integración PostgreSQL con migraciones -> SAST/SCA/secrets -> build y SBOM -> staging aislado -> E2E/DAST no destructivo en staging -> revisión humana -> despliegue versionado -> smoke tests y observación -> rollback si procede. Proteger rama principal (para autor único, revisión checklist manual sin fingir segunda persona; usar revisiones externas cuando posibles), credenciales con permisos mínimos, credenciales de producción nunca en PR no confiable; jobs de despliegue protegidos. Usar ambientes de pruebas separados y datos sintéticos. No bloquear por cada aviso de baja gravedad: justificar y fechar excepciones; bloqueante para secretos detectados, pruebas esenciales fallidas o riesgo alto/crítico aplicable sin mitigación revisada.

### Operación propuesta para 3–5 gestores

- Despliegue inicialmente 1 instancia web/API + worker como proceso independiente o scheduler durable administrado, DB PostgreSQL privada, storage con CDN para activos publicados. TLS, políticas de egreso, DB no pública; identidad del worker limitada. Monolito modular no equivale a un único proceso obligatorio.
- Evaluar hosting antes de decidir: soporte de Node runtime permanente, PostgreSQL, jobs/scheduler, backups/restore, secretos, despliegues y logs. No asumir que el hosting actual de WordPress soporta todo. Si plan compartido no garantiza workers, elegir servicio administrado o VPS con mantenimiento presupuestado. No exponer DB por conveniencia.
- Objetivos iniciales para validar: RPO≤24 h (pérdida máxima objetivo) y RTO≤4 h (recuperación objetivo) para demo/uso interno; antes de cobro real revisar RPO, probar PITR si aplica y conciliación con proveedor para evitar pérdida de transacciones. Backups diarios, copia externa, retención inicial 30 días revisable; prueba restauración trimestral y previa a lanzamiento. Son objetivos, no SLA.
- Alertas: reservas expiradas sin liberar, discrepancia libro/saldo, webhook sin procesar >5 min, job fallido/reintento agotado, pagos pendientes discrepantes, tasa 5xx, espacio DB, backup vencido y presupuesto IA. Ajustar según mediciones. Correlacionar IDs sin incluir PII ni secretos.
- Runbook: desactivar checkout/asistente/mailing mediante flags; conservar POS/manual cuando seguro; bloquear escrituras si integridad incierta, notificar responsable, investigar, restaurar/conciliar antes de reabrir, registrar incidente y acción preventiva. No repetir pagos o envíos externos a ciegas.
- Para teléfono: interfaz accesible, sesiones y acciones sensibles con confirmación clara; no almacenar PII en localStorage o cachés persistentes; fallo de conexión visible. Offline transaccional no ofrecido.
- No procesar datos reales en prompts de desarrollo ni usar copy público con hechos inventados. Revisar contratación/ubicación/retención de LLM/STT, mail, hosting y pasarela; no decidir cumplimiento normativo por solamente tener una política redactada.

## 5. Suite mínima de verificación (pruebas diseñadas, no ejecutadas)

| ID | Escenario | Resultado esperado |
|---|---|---|
| T-SEC-01 | Gestor llama API de roles o intenta modificar campo no permitido; invitado A solicita pedido B | 403/404 según política, sin fuga ni mutación. |
| T-SEC-02 | Cookie/CSRF inexistente o cambiado, usuario desactivado o rol revocado durante sesión | Rechazo server-side; sesión invalidada. |
| T-SEC-03 | Inyección directa e indirecta en noticia/nota/contacto/transcripción | Herramienta crítica nunca disponible; respuesta sin secretos ni efecto. |
| T-SEC-04 | Confirmación repetida, alterada, expiró o revisión ya cambió | Sin segunda escritura; nueva propuesta necesaria; informe claro. |
| T-SEC-05 | Última unidad: 2 checkouts y 1 POS simultáneos; expira antes de captura | Como máximo unidades disponibles comprometidas; no saldo negativo; pago registrado y reconciliado. |
| T-SEC-06 | Webhook inválido, repetido o desordenado; pago llega después de cancelar | Sin mutación inválida; no segundo descuento; cancelado no revive; incidencia monetaria. |
| T-SEC-07 | Cliente altera precio/peso; dos devoluciones de misma línea | Cálculo servidor y límites acumulados. |
| T-SEC-08 | Worker cae tras I/O y antes de marcar completado | Reconciliar; sin duplicados confirmados. |
| T-SEC-09 | HTML/script en borrador, URL externa peligrosa, archivo inválido | Rechazo/sanitización; borrador no público. |
| T-SEC-10 | Revisión de cache de API, logs y payload enviado a IA (canarios sintéticos) | Sin datos privados innecesarios, secretos ni cache persistente. |
| T-SEC-11 | LLM indisponible/cuota excedida o JSON inválido | Error recuperable y panel manual operativo; sin afirmación falsa de éxito. |
| T-SEC-12 | A usuario se le revoca permiso de publicación tras propuesta | Acción denegada en ejecución. |
| T-SEC-13 | Restaurar backup a staging separado y correr smoke suite | Datos/medios válidos dentro de objetivos medidos; registro del ensayo. |
| T-SEC-14 | Baja justo antes del envío, webhook repetido | Destinatario excluido; estado y auditoría consistentes. |
| T-SEC-15 | URL antigua, 301, canonical, staging auth/noindex | Ruta final pública correcta; sin ciclos; sin pérdida por error de configuración conocido. |

## 6. Referencias y alcance

- [OWASP ASVS 5.0.0](https://asvs.owasp.org/): catálogo de requisitos verificables, no declaración de cumplimiento.
- [OWASP Top 10 Web 2025](https://owasp.org/projects/top-ten): acceso, configuración, cadena de suministro, inyección, diseño, autenticación e integridad.
- [OWASP API Security Top 10 2023](https://api-security.owasp.org/editions/2023/en/0x04-release-notes/): autorización granular y abuso de flujos.
- [OWASP GenAI LLM Top 10 2026](https://genai.owasp.org/top-10-for-llm-applications-2026/): inyección, divulgación, agencia excesiva, consumo sin límites y desinformación.
- [OWASP Excessive Agency 2026](https://genai.owasp.org/llm2026/llm032026-excessive-agency/): autonomía, permisos y herramientas acotados.
- [NIST SP 800-218 SSDF v1.1](https://csrc.nist.gov/Pubs/sp/800/218/Final): seguridad dentro del ciclo de desarrollo.

Consulta: 30/12/2026. Estos marcos son guías para el diseño, no certificados ni una evaluación legal. Próxima auditoría: al cerrar SAD/contratos y tras primera integración real. El alcance completo sigue siendo funcionalmente deseado, pero los gates aplican por capacidad habilitada.
