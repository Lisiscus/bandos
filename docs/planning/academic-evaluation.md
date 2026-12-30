# BandOS | Evaluación académica y viabilidad individual
**v0.1 · 30/12/2026 · revisión simulada como profesor de máster Full Stack e IA**

## 1. Dictamen

**Recomendaría BandOS como proyecto final con un alcance académico cerrado y un roadmap posterior.** Es un problema real y demostrable, tiene usuarios cercanos (3–5 compañeros), integra ingeniería de software, full stack, datos, IA aplicada con intención y prácticas de calidad/seguridad. Aprovecha la experiencia del autor en WordPress, comercio, APIs, Astro y JavaScript/TypeScript, pero obliga a construir dominio y arquitectura propios en vez de resolver todo con plugins.

La propuesta integral resulta demasiado extensa para comprometerla como una única entrega individual: CMS, comercio online, POS, logística, devoluciones, mailing, SEO y agente representan varias aplicaciones en una. El valor diferencial no es la cantidad de pantallas ni la presencia de IA sino probar una solución de extremo a extremo con decisiones conscientes, seguridad y uso documentado de IA durante el ciclo de desarrollo.

**Evaluación de potencial, no calificación real:** 8,5–9,5/10 si se entrega el corte recomendado con pruebas, demo, documentación y defensa sólida. La nota efectiva depende de la rúbrica oficial y del tribunal. En el material se ve el módulo Proyecto Final pero no aparece una rúbrica, duración de entrega ni criterios de nota cuantificados. No se asigna nota al software inexistente; no se ha probado ni desarrollado aún.

## 2. Alineación con el temario real

Fuente: material del máster proporcionado por el usuario (Texto pegado.txt, 2183 líneas); títulos troncales. No presupongo que deban aplicarse todas las tecnologías ni que las partes optativas sean obligatorias.

| Bloque troncal | Evidencia concreta recomendada en BandOS |
|---|---|
| Mentalidad y metodología de estudio, IA en aprendizaje y desarrollo | Bitácora de decisiones, dificultades, validación de fuentes, uso responsable, revisión propia. |
| Ingeniería de software: ciclo de vida, requisitos, UML, SDD | ARD versionado, casos de uso, ERD y diagrama de dominio, criterio de aceptación → issue → PR → test; cambios trazables. |
| Buenas prácticas y principios (SOLID, DRY, KISS, YAGNI, patrones) | Contratos pequeños, entidades y VO con invariantes, ejemplos de sustitución, evitar abstracciones vacías; antes/después de refactor. |
| Clean Architecture: dominio, puertos/adaptadores, casos de uso, composition root | Inventario y reserva TypeScript, repository/Clock/UnitOfWork ports, adaptadores PostgreSQL y fake; prueba de dependencia; HTTP y asistente usan mismo caso de uso. |
| Fundamentos IA, IA generativa, prompting y multimodalidad, frameworks y agentes, IA responsable | Tool calling acotado, interfaz texto/voz si entra, evaluación normal/adversarial, métricas privacidad y coste; comparación razonada sin fine-tuning/RAG por necesidad. |
| IDE VS Code/Copilot, Copilot en GitHub, MVP y revisión asistida | Prompts con contexto y specs, PRs revisados, tests generados y verificados, guardrails; algún rechazo de IA documentado. |
| Flujo de desarrollo con IA: agentes, contexto/capacidades, APIs IA | AGENTS.md/guía de trabajo y reglas del repo, contexto de cada tarea, contrato y pruebas; integración LLM mediante puerto, proveedor falso. |
| Calidad: testing, code smells, métricas/coverage/complejidad, observabilidad, OWASP/ENV | Suite unit/integration/e2e, test concurrente, refactor justificado, reporte cobertura de reglas, logs y alertas, secretos protegidos. |
| Infraestructura/cloud: DevOps, CI/CD, cloud, DB y contenerización | Docker local (API+DB), pipeline, staging, migraciones y restauración probada. No Kubernetes. |
| LLMOps, LangChain Python y Multi-Agents | Explicar por qué no introducir Python/LangChain ni varios agentes en este proyecto TS si no aportan valor; gestión de versiones, regresión y métricas LLMOps; integrar solo si rúbrica lo obliga. |
| Seguridad: OWASP Web 2025, API 2023, GenAI 2026, SSDLC, prácticas seguras, laboratorio | Threat model, gates, detección de dependencias/secretos, validación por rol y objeto, simulación de inyección, QA negativa, plan de recovery. |
| Desarrollo potenciado por IA: proyectos front React/Vite, backend OpenAPI/Express/Postgres, IA y móvil | Panel React/Vite y API TS/PostgreSQL documentada, interfaz móvil, microagente limitado, web pública Astro. Una PWA cubre uso móvil si no se exige app nativa. |
| Proyecto Final | Demo, memoria, repositorio ejecutable, evidencias y defensa técnica. |

## 3. Rúbrica simulada (no oficial)

Puntuaciones objetivo sobre 10 para un entregable bien ejecutado. Son una herramienta de planificación: no califican el diseño actual ni pretenden anticipar la nota del profesor.

| Criterio | Peso | Evidencia indispensable | Objetivo alcanzable |
|---|---:|---|---:|
| Problema, requisitos y validación de usuarios | 15% | Necesidades de banda, proceso SDD, prueba de tareas y feedback | 9 |
| Arquitectura y diseño mantenible | 20% | Caso real de Clean Architecture, SOLID verificable, ADR y diagramas coherentes | 9 |
| Full stack funcional y UX | 20% | Flujo completo responsive de venta/checkout/CMS; integración API, DB y web | 8.5 |
| IA en desarrollo e IA funcional justificada | 15% | Bitácora verificable; herramientas restringidas y evaluación del asistente | 9 |
| Calidad y seguridad | 15% | Tests de invariantes/concurrencia, autorización, pipeline de seguridad, red-team asistente | 9 |
| DevOps/operación | 10% | Deploy staging, recuperación, health/observabilidad, documentación operativa | 8 |
| Comunicación y defensa | 5% | Demo repetible, decisiones/trade-offs y límites honestos | 9 |

Media ponderada ilustrativa: 8,8/10 (1,35 + 1,80 + 1,70 + 1,35 + 1,35 + 0,80 + 0,45). No es la evaluación oficial ni evidencia cumplida.

### Valoración comparativa de estrategia de entrega

Escala orientativa de 1 a 10 para estimar adecuación, utilidad y riesgo de finalizar; no es una nota oficial.

| Estrategia | Cobertura aprendizaje | Viabilidad solo | Utilidad inmediata | Diferenciación | Riesgo |
|---|---:|---:|---:|---:|---|
| Todo el ERP/CMS/CRM + asistente escritura/voz + lanzamiento real | 10 | 4 | 10 | 10 | Muy alto; depende de proveedores, alcance y situación del grupo |
| Corte vertical comercial/editorial + agente acotado (recomendado) | 9 | 8 | 8 | 9 | Controlable con prioridad, horas y gates |
| Solo web pública con CMS | 6 | 9 | 7 | 5 | Bajo, pero desperdicia parte de aprendizaje diferencial |
| Agente primero, sin dominio transaccional | 5 | 7 | 5 | 6 | Demo superficial, insegura si luego se abre a todo |

## 4. Definición de mínimo evaluable: conservar utilidad sin comprometer acabado

**MVP académico recomendado (M):**
- Identidad/roles y permisos por API; auditoría y CI/CD desde primer corte.
- Catálogo/variantes/stock y venta presencial cash; historial; anulación controlada.
- Web pública Astro y panel React/Vite, CMS con 3–4 tipos de bloque y un lanzamiento con temas/enlaces/extracto autorizado; borrador/publicación por UI manual. Plan de migración SEO probado con URLs conocidas; corte real no obligatorio si no se cumplen gates.
- Checkout guest sandbox, peso/embalaje y reserva 15 min, webhook idempotente, concurrencia POS vs online, pedido y estado envío. No cobrar dinero real.
- Ruta de devolución mínima: solicitud, recepción, reincorporación y devolución simulada con límites (alcance completo de sustitución y políticas queda definido pero se amplía luego).
- Asistente con texto: 2–3 consultas de negocio, crear/editar borrador con diff y confirmación; acceso restringido por rol y datos. Demostrar fallo seguro y una denegación. Sin publicación autónoma, sin mailing ni ajustes de stock vía IA.
- Tests y staging con datos sintéticos, backup y restauración, documentación, defensa.

**S (siguiente si tiempo real):** voz push-to-talk, publicar mediante confirmación, devolución completa incluidas sustituciones y costes diferenciales, CRM contactos/listas, un envío sandbox con exclusión de bajas. Si tiempo escaso, voz puede aportar más al caso de inclusión que un módulo de mailing completo: decidir con feedback, no por moda.

**Posterior a entrega:** mailing real, comercio real, integración social, reglas de fiscalidad habilitadas, automatizaciones de más escrituras, amplio CMS visual, soporte offline, múltiples almacenes y países fuera de UE. Ningún requisito se borra del alcance objetivo: se versiona.

Nota: si la rúbrica o usuarios obligan voz M, intercambiar horas con CRM, no añadir tiempo sin negociación. Si se quiere migrar la web cuanto antes, llevar CMS/SEO en paralelo a los primeros cortes pero solo publicar al cumplir G4/G6 aplicables.

## 5. Estimación de esfuerzo individual

Estimación de ingeniería (horas enfocadas, no calendario oficial; no hay fecha ni horas semanales). Supone experiencia previa del autor, TypeScript/Astro/React y un proveedor sandbox, sin migración real ni refinamientos visuales extensos. Incluye pruebas locales por corte y reserva global. Riesgo de aumento por Auth, pagos, proveedor IA, despliegue o curva de Prisma/concurrencia.

| Paquete de trabajo | Horas bajo–alto |
|---|---:|
| Validación de alcance/SAD/ADR, repo y contratos iniciales | 12–18 |
| Identidad, base segura, CI/staging | 20–30 |
| Catálogo/inventario/POS, datos y vistas responsive | 36–50 |
| CMS/web/SEO y discografía mínima | 32–45 |
| Checkout sandbox, reservas, pagos y envíos | 40–58 |
| Devolución mínima | 12–20 |
| Asistente texto, herramientas y confirmación | 25–38 |
| Pruebas transversales, seguridad, operaciones y recuperación | 24–35 |
| Memoria, validación con usuarios y demo | 16–24 |
| **Subtotal** | **217–318** |
| Contingencia aproximada 20% | 43–64 |
| **Total recomendado** | **260–382 h** |

Horas incrementales orientativas: voz 8–16; devoluciones/sustituciones completas 20–40; CRM y mailing sandbox 25–45; publicación asistida 5–10; migración/operación real, políticas y pagos 20–50 más dependencias externas. Son rangos de planificación; el alcance integral podría superar 400–550 h con polish y operación. No sumarlos al MVP sin capacidad real.

| Disponibilidad | Duración para 260–382 h |
|---|---|
| 10 h/semana | 26–39 semanas |
| 15 h/semana | 18–26 semanas |
| 20 h/semana | 13–20 semanas |
| 30 h/semana | 9–13 semanas |

Redondeo hacia arriba. Si el máster exige, por ejemplo, 8 semanas de 15h (120h), no es realista entregar M completo; reducir a núcleo inventario/POS, CMS de una página, agente read-only + borrador y checkout demostrativo reducido o diseño sin implementar, según rúbrica. No presentar prototipos como funcionalidad concluida. Si hay 12 semanas × 20h (240h), incluso el extremo bajo con contingencia excede presupuesto: quitar devoluciones completas (ya S) no basta, recortar polish/alcance de checkout o posponer cambios por IA. Confirmar fecha y dedicación antes de cerrar.

## 6. Hitos y demostración

| Hito | Salida verificable |
|---|---|
| H0 | Alcance congelado, SAD, threat model, registro de decisiones, guía IA y CI base. |
| H1 | Gestor autenticado registra producto/stock/POS; dos ventas de última unidad no sobrevendan. |
| H2 | Web se edita desde CMS; revisión pública estable; rutas y discografía; pruebas de SEO. |
| H3 | Checkout sandbox, reserva y POS concurrente; saga/outbox/reconciliación demostrable. |
| H4 | Devolución mínima y asistente de consulta/borrador; matrices de permisos, tests normal/adversarial. |
| H5 | E2E, restauración staging, evidencias SDD/IA, pruebas usuarios; congelar funciones y preparar defensa. |

### Demo propuesta (8–12 min; adaptar a tiempo oficial)

1. Problema real y razón de abandonar WordPress para el panel. Roles y arquitectura (90 s).
2. Gestor móvil: consulta stock, registra venta cash, inventario cambia. Otro checkout reserva última unidad y POS no puede venderla (2 min).
3. Confirmación de pago sandbox y pedido pendiente, webhook duplicado no repite salida; o test grabado si tiempo (1–2 min).
4. Asistente: «qué pedidos están pendientes», resultado real del backend; «propón noticia/cambia copy», diff, confirmación y borrador visible; instrucción prohibida rechazada (2–3 min).
5. Web muestra revisión publicada, discografía y mapa SEO; edición no cambia público hasta publicar (1 min).
6. Mostrar tests, CI/CD, auditoría, métrica de evaluación IA y restauración; decisiones pendientes (2 min).

Preparar dataset resettable y cuentas de demo, proveedor sandbox, fallback determinista/fixtures identificado si servicio externo cae; no fingir una respuesta de proveedor en tiempo real. Capturas o grabación de respaldo. No necesidad de exponer aplicación pública a datos reales.

## 7. Evidencias de uso de IA durante el proceso (lo troncal del máster)

Cada tarea SDD: spec/criterio → prompt contextual → propuesta IA → revisión por el autor → diff → test reproducible → PR/commit → decisión. No subir secretos/PII; prompts y salidas extractados y redactados. No contabilizar líneas generadas ni cantidad de prompts como calidad.

| Evidencia | Ejemplo |
|---|---|
| Bitácora IA por hito | Fecha, herramienta/modelo si conocido, contexto, propósito, propuesta, cambios/rechazos, comprobación y resultado. |
| Comparación de alternativas | Monolito vs microservicios, usar agente sencillo vs LangChain/multi-agent; ADR justificado por coste y necesidades. |
| Generación y refactor | IA sugiere cálculo de stock; autor detecta que reserva no resta onHand hasta consumir, corrige y añade test. |
| Code review asistido | IA detecta carrera o falta de permiso; prueba reproduce/descarta hallazgo, commit de corrección. |
| Tests y seguridad | IA genera casos normales/negativos; prueba fallaba antes del fix, pasa después; SAST/SCA y excepciones revisadas. |
| Evaluación LLM | Dataset sintético versionado ≥30 normales + ≥20 adversariales; resultado esperado, exactitud/fallback, efectos no autorizados, latencia y coste medido. |
| Usabilidad | 3–5 miembros si disponibles, ideal ≥3, 3 tareas comunes manual vs asistente con orden alternado, éxito/tiempo/errores y feedback; consentimiento, no afirmar significación estadística. |

Objetivo propuesto: éxito/clarificación correcta ≥90% en casos normales; 0 violaciones de autorización en suite; medir latencia y coste por turno sin prometer cifras. Cobertura no sustituye pruebas de invariantes; focalizar ramas críticas del dominio. Si el modelo no alcanza objetivo, documentar mejora o reducir herramientas; panel manual siempre disponible.

## 8. Veredicto y condiciones antes del SAD

- Confirmar fecha, horas semanales y rúbrica oficial; estimaciones ajustables después del primer corte.
- Mantener alcance completo como roadmap; congelar M y criterios de aceptación; ningún P2 nuevo sin retirar otro esfuerzo equivalente.
- Priorizar seguridad/operativa y profundidad frente a «cantidad de features». Cumplir G0 de auditoría con aceptación de pendientes; cada gate según módulo.
- Evitar crear 74 tablas de golpe, replicar un ERP complejo o introducir abstracciones por moda. No implementar agente antes de que sus casos de uso convencionales existan.
- Una nota excelente es plausible, no está garantizada. Hoy solo hay diseño y documentación; código, resultados, demos y usuarios aún no evaluados.

**Siguiente documento, después de validar estas decisiones: SAD v0.1 (C4, ADR, stack, fronteras, dependencias, modelo de despliegue, políticas y estrategia de pruebas).** No se ha redactado en esta revisión.
