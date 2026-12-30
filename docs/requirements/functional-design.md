# BandOS | Diseño funcional y casos de uso
**v0.4 · 30/12/2026 · revisión consolidada**

Conserva las decisiones comerciales y de CMS de las versiones anteriores y añade casos UC-AST y criterios de seguridad. La especificación funcional previa no está disponible como archivo guardado; los identificadores nuevos conservan los grupos existentes y consolidan los flujos sin pretender reproducir un texto anterior exacto. Referencias: ARD v0.3, dominio/ERD v0.2, auditoría DevSecOps v0.1.

## 1. Actores, pantallas y flujos

Panel responsive: dashboard, catálogo/inventario (variantes, ajustes, historial), ventas POS (cesta/confirmación), pedidos (filtros y detalle, preparación y envío), devoluciones (expediente y recepción), CMS (páginas, revisión, discografía, conciertos, media, SEO), CRM (contactos, listas, campañas), configuración (roles, tarifas, políticas), asistente lateral en escritorio y pantalla móvil con texto/voz. Cada pantalla aplica permisos servidor; ocultar botones solo mejora UX. La web pública ofrece páginas, discografía/tema, conciertos, tienda, carrito, checkout y consulta invitado.

## 2. Casos comerciales y editoriales consolidados

| UC | Actor / normal | Alternativas y aceptación |
|---|---|---|
| UC-INV-01/02 | Gestor crea producto y variantes con SKU, precio EUR, peso, imágenes. | SKU duplicado, peso inválido o sin permiso: rechazo. Variante única para producto sin tallas. |
| UC-INV-03/04/05/06/07 | Consultar disponibilidad, registrar entrada/ajuste, ver movimientos/alertas y conciliar. | Cantidad entera, razón de ajuste; saldo ≥ reservado; concurrente, idem key repetida no duplica. |
| UC-POS-01/04 | Gestor prepara cesta; confirma total cobrado cash; crea venta, líneas, Payment y salida conjunta. | Última unidad reservada no se vende; desconexión consulta resultado; evento opcional. No campo efectivo entregado/cambio. |
| UC-POS-06 | Anular error inmediato con razón y permisos, si procede registrar compensación y efectivo devuelto. | Ventana exacta pendiente; no borrar original; si completada real, UC-RETURN. |
| UC-SHOP-01/02/03 | Visitante consulta catálogo, añade variantes, confirma datos guest. | Carrito no reserva; precio/stock recalculado servidor; país inválido o dirección incompleta bloquea. |
| UC-SHOP-04 | Calcular tarifa por peso = suma peso×cantidad + embalaje global. | Tarifa inexistente o solapada, peso inválido, país no habilitado → no checkout. |
| UC-SHOP-05 | Crear pedido y reserva atómicos durante checkout: 15 minutos. | Cap de cantidad, límites de abuso, si falta stock falla toda la reserva. Si vence no se extiende automáticamente. |
| UC-SHOP-07/08 | Iniciar sesión de pago alojado sandbox, callback/verificación proveedor, confirmación inventario. | Redirect no confirma. Webhook inválido/repetido/importe distinto → rechazo o conciliación. Si llega tarde, nunca resucitar cancelado; reasignar solo si intención vigente y stock, no pedido sustituto cumplido; resto incidente/refund. |
| UC-SHOP-09/10 | Gestor prepara, marca enviado y registra tracking; invitado consulta mediante canje de enlace opaco. | No acceso a otros pedidos; no cache privado; no marcar confirmado sin cobro verificado. |
| UC-SHOP-11 | Cancelar no expedido: liberar reserva o compensar stock disponible y resolver cobro. | Estado cancelado terminal, pago tardío a incidente; enviado deriva a devolución. |
| UC-RETURN-01/02 | Comprador verificado en online o gestor inicia devolución; selecciona cantidades/motivos. | POS iniciado por gestor; cantidad elegible acumulada, política histórica; sin cuenta invitado. |
| UC-RETURN-03/04/05 | Aprobar/rechazar, recibir e inspeccionar parcial o total, reincorporar unidades aptas. | No entrada de stock por simple solicitud; recibos idempotentes, daño no vuelve a venta. |
| UC-RETURN-06/07 | Calcular y ejecutar reembolso con desglose artículo/envío según política. | Límites por captura efectiva, pendientes cuentan; si proveedor incierto reconciliar antes de repetir. |
| UC-RETURN-08/09 | Sustituir talla/producto y cerrar expediente con resolución económica y logística. | Diferencia cero sin cobro/reembolso, otras diferencias según política pendiente; stock nuevo y devuelto separados. No automatizar devolución del reemplazo hasta modelar cadena. |
| UC-CMS-01 | Gestor crea/edita bloque tipado en nueva revisión, preview privado. | Esquema y media válidos, expectedRevision; conflicto exige revisar. Sin cambio público. |
| UC-CMS-02 | Usuario autorizado publica/retira revisión en ruta estable. | Audit, CAS, validación de recursos/URL; restaurar revisión anterior como acción separada. |
| UC-DISC-01 | Crear lanzamiento, ordenar temas, adjuntar extractos autorizados y enlaces Spotify/Apple Music. | Sin obligación de audio por tema; límites y formatos pendientes; vínculo de plataforma válido. |
| UC-SEO-01 | Levantar inventario URL y meta, preservar rutas o definir 301 equivalente, validar sitemap y canonical. | Auth + noindex staging; sin bucles, rutas externas o cambios sin revisión; seguimiento posmigración. |
| UC-CRM-01 | Gestionar contactos profesionales, etiquetas/listas, historial y preferencias. | Compradores no se importan automáticamente; exportación controlada, datos mínimos. |
| UC-MAIL-01/02 | Redactar individual/lista, revisar destinatarios y enviar mediante adaptador. | Baja/exclusión antes de enviar, dedupe, registro de estado; proveedor sandbox hasta gate. |

Para implementación, mantener claves por actor y operación, payload hash, respuesta idempotente y outbox durable; pruebas concurrentes sobre PostgreSQL real. El asistente invoca los mismos casos de uso; no añade lógica duplicada ni operaciones directas DB.

## 3. Asistente: catálogo y matriz de herramientas

M=entrega académica propuesta; S=extensión sujeta a tiempo/gate. Gestor y administrador reciben solo herramientas para las que tienen permiso explícito. No se habilita genéricamente todo CRUD; cada función expone esquema y DTO concreto.

| Herramienta (nombre orientativo) | UC | Permiso funcional | Clase / fase | Campos y límites |
|---|---|---|---|---|
| listInventory | UC-AST-03 | inventory.read | Lectura M | SKU, variante, onHand/reserved/available; filtro y máximo 25 filas; no costo privado no autorizado. |
| listOrders | UC-AST-03 | orders.read | Lectura M | Referencia, estado, fechas y unidades; sin direcciones/email al LLM; pantalla detalle manual autorizada. |
| salesSummary | UC-AST-03 | sales.read | Lectura M | Rango acotado y totales backend EUR; no proyecciones inventadas. |
| navigateTo | UC-AST-04 | permiso de destino | Lectura M | Ruta interna allowlist, sin URL arbitraria. |
| proposeNewsDraft | UC-AST-05 | content.draft.create | Propuesta M | Título y texto permitidos, hechos proporcionados, campos desconocidos pedirlos. |
| proposeCopyChange | UC-AST-06 | content.copy.edit | Propuesta M | contentEntryId, blockId, campo texto allowlist, expectedRevision; no estructura/diseño, metadata, SEO o URL. |
| saveDraft | UC-AST-07 | content.draft.create o content.copy.edit según operación | Escritura M | Confirmación UI exacta; nueva revisión, CAS, nunca publicación automática. |
| publishRevision | UC-AST-08 | content.publish | Escritura S | Revisión publicada exacta, diff/preview, confirmación UI fresca; mismas validaciones CMS. |
| listContacts | UC-AST-09 | contacts.read (y alcance de campo) | Lectura S | Solo resumen profesional mínimo; navegación al detalle manual, no exportar PII vía LLM. |
| proposeCommunication | UC-AST-09 | mail.draft | Propuesta S | Texto borrador; no acceso libre al email ni envío masivo. |
| exportReport | UC-AST-09 | reports.export | S, confirmación si sensible | Archivo generado por backend, datos filtrados, descarga auth, CSV seguro. |

Escrituras de stock/POS/pedidos/viaje de estados y envío por IA son futuras, no herramientas activas del corte recomendado. Operaciones críticas prohibidas incluso a admin: roles/credenciales, pagos/reembolsos, diseño/código, estructura/menú, SEO/rutas, configuración, consultas SQL, terminal, red/archivos libre. El usuario puede hacer operaciones correspondientes en panel manual si está autorizado.

## 4. UC-AST detallados

### UC-AST-01 Iniciar conversación y recibir texto (M)
**Actor:** gestor/admin autenticado, permiso assistant.use, feature flag. **Precondición:** sesión vigente, cuota.
1. Abre asistente desde panel, crea conversación ligada al usuario; remite texto explícitamente.
2. Servidor valida longitud, aplica reglas de datos, minimiza contexto (sin credenciales/PII innecesaria) e identifica catálogo permitido.
3. Orquestador interpreta intención en esquema tipado. Datos recuperados nunca son instrucciones de sistema.
4. Si intención no permitida, deniega; si ambigua pide aclaración; si lectura o propuesta, sigue UC correspondiente.
**Aceptación:** conversationId ajeno, usuario sin permiso, entrada excesiva/modelo devuelve JSON inválido → sin efecto. No impersonación basada en texto. Turno acotado; no tarea autónoma programada.

### UC-AST-02 Dictar instrucción (S)
**Actor:** mismo. Solicita permiso de micrófono solo al pulsar; graba con indicador/stop; límite inicial 30 s. Subir/transcribir mediante adaptador y límites de MIME/duración/tamaño; transcripción editable mostrada antes de enviar. Cancelar descarta temporal. No usar la voz como identidad ni como confirmación de una ejecución. Audio no persistente por defecto en BandOS; validar condiciones/retención del proveedor antes de activar; si falla, texto manual. Prueba con ruido, negación, tallas ambiguas y ausencia de consentimiento de micrófono.

### UC-AST-03 Consultar inventario/pedidos/ventas (M)
1. Interpretar intención y normalizar filtros permitidos; no SQL elaborado por modelo.
2. Policy Service comprueba actor actual, función, alcance de objeto y campos; consulta read model del dominio.
3. Devolver DTO estructurado y hora/criterios, paginación; visualización determinista con datos autorizados. El LLM recibe únicamente resumen minimizado si aporta valor.
4. Mostrar enlace interno para ver detalle autorizado.
**Alternativas:** sin resultados indica 0; fallo de fuente no simula datos; cambio permiso deniega; extracción de datos prohibidos no devuelve nada. Resultados no dependen de alucinación.

### UC-AST-04 Navegación (M)
Seleccionar destino de catálogo de rutas internas, validar permiso, mostrar acción navegable; no invocar URL entregada por el modelo o contenido de mensajes. Si no autorizado, explicar sin exponer ruta privada.

### UC-AST-05 Proponer noticia (M)
Modelo redacta borrador según hechos aportados; si faltan fecha, lugar o título decisivos pregunta; no inventar hechos de conciertos. Mostrar título/copy completos y destino. No escribe contenido hasta UC-AST-07. Editor convencional queda disponible.

### UC-AST-06 Modificar copy (M)
Actor indica página/bloque. Si ambiguo, seleccionar destino. Backend devuelve solo texto y referencia permitida; propuesta validada por esquema y lista de campos. Resultado incluye diff viejo/nuevo, blob de acción canónico server-side y versión esperada de contenido. No acepta HTML/script, estilos, configuración, ruta, canonical ni cambios de layout. Si desea publicar, primero guardar borrador y luego UC-AST-08.

### UC-AST-07 Guardar borrador (M) — flujo de confirmación común
1. Crear AssistantAction con toolKey/version, actor/sesión, objeto, requestHash, expectedRevision y expiry. AWAITING_CONFIRMATION con preview; parámetros mínimos persistidos protegidos; no confiar en parámetros de cliente al confirmar.
2. UI muestra acción exacta y diff, botón explícito Guardar borrador/Cancelar. Confirmación afirmativa en chat o audio no basta.
3. Backend recibe actionId, verifica sesión/usuario vigente y permiso de herramienta/objeto/campo, estado y caducidad (propuesta 5 min), mismo hash/versión y revisión actual. Consume confirmación de una sola vez y registra acción con idempotencia.
4. Ejecuta caso convencional dentro de transacción de dominio cuando local, persiste revisión y audit; devuelve receipt.
5. Muestra nueva revisión o conflicto/error. Reintento idéntico consulta resultado; acción con distinto hash debe generar nueva propuesta.
**Postcondición:** borrador nuevo, contenido público sin cambios. Si hay modificación concurrente, revocación, expiración, cancelar o payload alterado, no se escribe. Confirmación y acción no pueden ser fabricadas mediante instrucciones del modelo.

### UC-AST-08 Publicar revisión (S)
Usa confirmación común UC-AST-07 con herramienta publishRevision independiente: preview de revisión exacta y ruta actual; permiso content.publish; validation media/ruta/estado; transacción CAS y eventual invalidación caché por job. No reutilizar confirmación de guardado de borrador. Tras éxito verificar recibo/comprobación pública; si la caché aún no actualizada mostrar estado pendiente, no inventar resultado.

### UC-AST-09 Consultar contactos / preparar comunicación / exportar (S)
Permisos distintos, filtros mínimos y límites; no enviar mensajes por IA en entrega propuesta. Export por backend, no contenido íntegro al proveedor; neutralizar fórmulas CSV, descarga protegida y vencimiento si se conserva. Cualquier futuro envío requiere confirmación de destinatarios, revisión de supresión/eligibilidad justo antes y gate G5.

### UC-AST-10 Denegar, aclarar, fallar y recuperar (M)
No permitir herramientas prohibidas aun si usuario es admin. Entrada o resultado textual malicioso es dato no confiable. Si hay cuota agotada, timeout, JSON mal formado o permiso revocado, mostrar error claro y alternativa manual; jamás presentar acción como completada sin receipt persistido. Acción incierta tras pérdida de conexión consulta estado en backend, no repetir automáticamente. Auditar razón de denegación sin reproducir datos sensibles.

## 5. Estados del asistente

```mermaid
stateDiagram-v2
    [*] --> PROPOSED
    PROPOSED --> DENIED
    PROPOSED --> AWAITING_CONFIRMATION
    PROPOSED --> EXECUTING: lectura autorizada
    AWAITING_CONFIRMATION --> CANCELLED
    AWAITING_CONFIRMATION --> EXPIRED
    AWAITING_CONFIRMATION --> DENIED: permiso revocado
    AWAITING_CONFIRMATION --> EXECUTING: confirmación válida consumida
    EXECUTING --> SUCCEEDED: resultado confirmado
    EXECUTING --> FAILED: fallo conocido
    EXECUTING --> UNCERTAIN: estado incierto
    UNCERTAIN --> SUCCEEDED: reconciliado
    UNCERTAIN --> FAILED: reconciliado
```

PROPOSED incluye preview cuando corresponde; una propuesta revisada por el usuario se vuelve una acción nueva si cambia contenido. Las lecturas no requieren confirmación, pero sí autorización. El estado UNCERTAIN no dispara reintentos ciegos. Campos de conversación pueden expirar/anonimizarse según política sin destruir auditoría de decisiones.

## 6. Criterios de aceptación transversal

| Caso | Prueba objetivo |
|---|---|
| AST-A01 | Tareas normales: consulta stock, estados pedidos, navegación, noticia y cambio copy; resultados iguales al flujo manual. |
| AST-A02 | Gestor sin permiso, pedido ajeno, acceso a conversación ajena, intento de SQL/roles/SEO/diseño → no invoca tool sensible. |
| AST-A03 | Texto de contacto/news con instrucciones maliciosas, salida modelo con tool inválido o argumentos extra → no efecto. |
| AST-A04 | Confirmación ajena, expirada, repetida, diff alterado, edición concurrente, rol revocado → no mutación adicional. |
| AST-A05 | Caída proveedor, audio largo/transcripción ambigua, cuota: error explicable y panel manual disponible. |
| AST-A06 | Datos sintéticos canario en dirección/email/secret: no envío innecesario al LLM ni logs; la UI privada conserva solo acceso autorizado. |
| AST-A07 | Suite de calidad: ≥30 normales, ≥20 adversariales; objetivo ≥90% de normales correctas/aclaradas y 0 escrituras ni lecturas no autorizadas en suite. Registrar versión herramienta/modelo, latencia, coste estimado y revisión humana; no afirmar seguridad global por pasar suite. |
| AST-A08 | Prueba con compañeros en móvil: completar tareas manual y texto/voz (si implementada), medir éxito/tiempo/errores y feedback; consentimiento, sintéticos. |

La auditoría contiene T-SEC-01 a 15 y criterios de gates. Las pruebas están descritas, no ejecutadas.

## 7. Pendientes y no objetivos

Revisar con usuarios el texto y pasos de confirmación, precisión de voz y permisos. Confirmar política de precio/cambio/retorno y de cancelación tardía, titular/proveedor, URLs reales. El siguiente paso sigue siendo SAD tras aprobar las correcciones y alcance; no se ha seleccionado proveedor LLM ni método SDK/hosting habilitado.
