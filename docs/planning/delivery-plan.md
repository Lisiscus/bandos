# BandOS | Plan de entrega incremental — enero de 2027
**v0.2 · 30/12/2026 · propuesta de planificación para validar**

**Cambios v0.2:** TDD obligatorio desde el bootstrap y repositorio público durante desarrollo/evaluación. Se mantienen los timeboxes, sin asumir horas adicionales; recortar alcance antes que calidad.

## 1. Restricciones y objetivo

- Sin fecha límite académica comunicada. El 30/01/2027 es un hito personal de demo, no entrega definitiva del máster.
- Dedicación estimada por el autor: aproximadamente 6 h/día, al menos 40 h/semana. Se planifica con 40 h, no con horas extra ni con jornada sin descanso.
- Ventana conservadora: 02/01/2027–29/01/2027 (4 semanas), 160 h. Los días 30/12–01/01 son opcionales para preparación y descanso; no se cuentan. Si hay más tiempo, no se compromete por adelantado.
- 136 h de trabajo planificado + 24 h de contingencia (15% de la capacidad; 6 h por semana). Es un objetivo de timebox y no una garantía de ejecución. Reevaluar al completar cada corte.
- Hito R0.1: **producto demostrable**, vertical y seguro, no todo el MVP académico ni un lanzamiento comercial. El ARD v0.4 y dominio/ERD v0.2 siguen siendo alcance objetivo; no se eliminan requisitos. La Evaluación académica v0.1 estimó 260–382 h para el MVP completo: 100–222 h por encima de 160 h, sin contar incertidumbre ni posibles retrabajos.

## 2. Alcance R0.1 (propuesta)

| Área | Mínimo demostrable al 29/01 | Después del hito |
|---|---|---|
| Identidad y seguridad | Dos identidades de prueba, administrador/gestor, permisos de casos de uso/objeto, sesión protegida, auditoría mínima y staging privado. Identidad con librería/servicio probado, MFA para roles privilegiados cuando se expone el panel; si no está resuelto, demo local cerrada. | Invitaciones/recovery completos y matriz final. |
| Catálogo/inventario/POS | Crear producto y talla/variante, SKU/peso/precio, movimiento de entrada, listado y venta cash, stock/historial real; transacción e idempotencia. Prueba de última unidad simultánea. | Anulación y devolución completas, alertas, filtros avanzados, conciliaciones. |
| CMS/web | Página de inicio y noticia con dos/tres tipos de bloque, borrador/publicación por botón autorizado, un lanzamiento de discografía con temas ordenados y enlaces; extracto propio/autorizado si se aporta y se valida, si no, sin audio. Astro consume contenido publicado; panel responsive. | CMS integral, menú, media avanzada, más páginas/conciertos, extractos y migración real. |
| SEO | Plan/inventario de URL públicas actuales si se dispone de acceso, preservar rutas, prueba de redirect/canonical en staging protegido. No afirmar conservación de ranking, no reemplazar web actual aún. | Mapa completo contrastado con Search Console, puesta en marcha y seguimiento. |
| Asistente | Consulta autorizada de inventario y resumen de ventas, respuesta desde datos backend y denegación de operación prohibida. Guardar borrador de noticia/copy con diff y confirmación ligada a actor/sesión/revisión/hash solo si control completo verificado; si no, propuesta de texto sin persistencia. | Voz push-to-talk prioritaria, publicar confirmado, consultas de pedidos tras implementar comercio; CRM y mailing. |
| Comercio online | Diseño, especificación e inventario listos, catálogo visible; checkout/pago deshabilitados y etiquetados como pendientes. | Reserva 15 min, guest, peso/envío, pago alojado sandbox, webhook seguro, outbox, conciliación, devolución. |
| Calidad/operación | TDD obligatorio y pruebas automatizadas de permisos, invariantes y concurrencia; CI con lint/typecheck/tests y secretos/dependencias; datos sintéticos, backup y prueba de restauración si staging, demo reproducible. | Completar gates G2/G3/G4/G5/G6 por capacidad, pruebas más amplias, operación real. |

**No comprometer** checkout completo, pagos, envíos, devoluciones, mailing, CRM, voz, web pública real ni todos los bloques en enero. No se sacrifica seguridad, consistencia ni Clean Architecture para añadir pantallas. No ejecutar herramientas de IA de escritura si falta confirmación y autorización; panel manual disponible. Si los usuarios requieren voz antes que edición por IA, intercambiar extensión solo tras verificar lectura segura; no sumar horas sin capacidad. La voz sigue siendo requisito confirmado del producto, no se descarta.

## 3. Calendario de 4 semanas

| Semana | Trabajo planificado (34 h) | Reserva | Entregable / criterio de salida |
|---|---|---:|---|
| 02–08/01 | SAD/ADR y scope 8h; repo público/entornos/CI y comprobaciones previas de bootstrap 8h; identidad, roles y autorización 12h; primer corte inventario y migración 6h. | 6h | App ejecutable con base de datos reproducible; dos actores; API rechaza operaciones no autorizadas; primera vertical. |
| 09–15/01 | Catálogo/variantes/movimientos 12h; venta cash y UI responsive 10h; verificación de integración, concurrencia e idempotencia 8h (tests iniciales escritos antes de implementar cada comportamiento); dashboard mínimo 4h. | 6h | Crear producto/stock y vender desde móvil; saldo/historial reales; doble clic y última unidad no generan venta duplicada. |
| 16–22/01 | CMS de dos/tres bloques, revisión y publicación 14h; frontend Astro 10h; discografía demostrable 6h; ruta SEO y staging 4h. | 6h | Web y panel enlazados, publicar desde UI protegida, borrador no afecta versión pública, tema/enlace válido y preview privado. |
| 23–29/01 | Asistente de lectura con herramienta real 12h; propuesta/diff y guardar borrador solo si pasa seguridad 8h; QA, staging, restore y seguridad 8h; memoria/demo/feedback 6h. | 6h | Flujo texto→consulta autorizada→respuesta real; denegación; si escritura se habilita, confirmación y pruebas de replay/revocación. Demo repetible con datos sintéticos y límites visibles. |

Total 4 × 34 = 136 h planificadas, 4 × 6 = 24 h de reserva, 160 h. La semana final congela nuevas capacidades a partir del 27/01; 28–29/01 reservados a verificación, arreglos, documentación y preparación. Las horas por tarea son presupuestos timebox, no estimaciones precisas.

## 4. Reglas de ejecución y adaptación

- SDD + TDD obligatorio: criterios de aceptación -> tareas pequeñas -> plan/revisión humana -> prueba Red previa al código -> Green mínimo -> Refactor/regresión -> commit/PR -> documentación. Para bootstrap/infra/configuración, definir y comprobar aceptación reproducible antes/después cuando sea posible; documentación: revisión de consistencia. Registrar evidencia sin publicar datos sensibles. Si una comprobación obligatoria no puede ejecutarse, la tarea queda incompleta. No delegar decisiones o permisos al modelo. Mantener bitácora de IA, decisiones ADR, problemas, correcciones y evidencia.
- Priorización en cada semana: 1) funcionamiento e invariantes; 2) autorización y tests (en cada incremento desde Red, no retrospectivos); 3) UX móvil; 4) apariencia y extras. No dejar todos los tests para la última semana.
- Al finalizar cada semana contrastar horas consumidas, demo y riesgos. Si falta tiempo, recortar antes dashboard decorativo/filtros, variedad de bloques o multimedia; si persiste, dejar asistente solo lectura y propuesta sin persistencia. Si identidad/autoridad no es suficiente, no desplegar ni habilitar escritura.
- No consumir las 24h de reserva como compromiso de voz/pagos. Extra de voz (8–16h según evaluación anterior) se evalúa únicamente después de pruebas de texto y permisos; no es una promesa.
- La preparación del SAD establece arquitectura, decisiones de stack, límites, contratos y seguridad, no detalla los 74 modelos de persistencia como trabajo del primer mes. Implementar únicamente entidades necesarias por corte, migraciones incrementales.
- Repositorio de código público durante desarrollo/evaluación: solo documentación saneada, datos ficticios y configuración ejemplo; escaneo de secretos/dependencias y CI de mínimo privilegio. Datos de prueba, sin cobros ni destinatarios reales; sin exposición pública de la aplicación/staging hasta gates. Usar material musical propio/autorizado; ninguna parte depende de IA para funcionar de forma manual.

## 5. Definición de «presentable»

1. Un compañero abre el panel en móvil con cuenta individual y consulta stock real.
2. Crea una venta en efectivo; se actualiza stock y queda historial. Se demuestra prueba que impide dos ventas de última unidad.
3. Edita una noticia o el copy de una página, revisa el borrador y publica desde el panel; la web Astro consume la revisión publicada.
4. Navega por un lanzamiento y sus temas/enlaces.
5. Pide al asistente consultar stock o ventas: recibe datos de backend, no inventados. Intenta una operación fuera de permisos y se deniega. Si escritura está verificada, prepara texto y confirma guardado del borrador; si no, propuesta visible sin mutación.
6. Mostrar CI, pruebas representativas y evidencia de seguridad, decisiones y uso de IA durante desarrollo, entorno reproducible y backup/restore si staging. Enseñar claramente qué queda pendiente. Si proveedor externo falla, usar fallback determinista identificado o panel manual; no simular éxito en producción.

No se garantiza una nota; no existe rúbrica oficial completa aportada. El objetivo es una demostración convincente, no una prueba de seguridad exhaustiva del producto.

## 6. Roadmap después de enero

1. Cerrar checkout guest y reservas de 15 min, shipping por peso, pago sandbox, webhooks y reconciliación; preparar pedidos y flujo mínimo de devolución.
2. Voz y ampliación segura del asistente, incluyendo consultas de pedidos y edición/publicación confirmadas; completar CMS y migración SEO.
3. Devoluciones/sustituciones completas, CRM, mailing, política de supresión/eligibilidad, pruebas de operativa y validación de usuarios.
4. Comercialización real únicamente después de resolver titularidad, proveedores y gates de auditoría; migración real después de comprobar URL, SEO, seguridad y rollback.

El cálculo previo 260–382h / 40 h semanales = 6,5–9,55 semanas de esfuerzo total teórico para el MVP académico. No es fecha de entrega prometida; ajustar según productividad real de los primeros cortes y duración de integraciones.

**Siguientes pasos:** aplicar la actualización tecnológica aprobada en [G0-BOOT-001](../architecture/G0-Bootstrap-Approval.md), revisar SAD v0.2, ADR v0.2 y AGENTS.md v0.1, y obtener la aprobación humana final de [SPEC-001](../specs/SPEC-001.md). Esta aprobación no autoriza AUTH-001, INV-001 ni posteriores funciones comerciales.
