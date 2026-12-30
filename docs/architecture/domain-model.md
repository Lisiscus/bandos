# BandOS | Modelo de dominio y modelo entidad-relación
**Versión 0.1 · 28/12/2026 · Borrador para validación**

Referencia: ARD v0.2 (SOLID y Clean Architecture), ampliación SEO del diseño funcional v0.1 y especificación comercial v0.3. Este documento desarrolla el modelo lógico y los límites del dominio; no es una migración ni un esquema Prisma definitivo. El PDF complementario contiene siete vistas ERD.

## 1. Objetivo y alcance

BandOS es una plataforma para 3–5 miembros de un grupo musical informal. Incluye web pública, panel privado responsive/PWA, merchandising online y presencial, CMS por bloques, discografía, eventos, contactos y correo. No incorpora IA en el producto por obligación: se empleará como apoyo verificable al desarrollo.

**Confirmado:** un almacén lógico, stock compartido por variante, peso en gramos por variante, embalaje global una vez por pedido, EUR, ventas presenciales solo efectivo (total cobrado), evento opcional, checkout sin cuenta, España y países UE habilitados, reserva de 15 minutos, devoluciones completas por comprador y gestor, sustituciones, gastos de envío según motivo/política, CMS por bloques, conservación SEO, SOLID y Clean Architecture.

**Restricción de lanzamiento:** el grupo es informal. Pagos reales y venta comercial requieren resolver titularidad, condiciones de venta y revisión administrativa/fiscal. Hasta entonces se prueba el flujo en sandbox. No se presupone que una pasarela autorice la actividad comercial. Latinoamérica, múltiples almacenes, divisas, terminal POS, integraciones sociales directas y sincronización offline completa quedan fuera del alcance inicial.

## 2. Modelo de dominio: límites y responsabilidades

Un monolito modular con dependencias explícitas, no microservicios. Una base relacional común no implica que todos los módulos puedan editar cualquier tabla. Los casos de uso coordinan módulos mediante sus contratos.

| Módulo | Raíces de agregados candidatas | Regla y propietario |
|---|---|---|
| Catálogo | Product | Variantes, atributos, SKU único, publicación y snapshots. |
| Inventario | InventoryBalance (por variante), StockReservation (por pedido) | Disponibilidad, reserva, consumo y movimientos; único escritor del stock. |
| POS | Sale | Cesta, cobro en efectivo, venta y anulación con evidencia. |
| Pedidos | Order | Checkout, snapshots, cancelación, cumplimiento y seguimiento. |
| Pagos | Payment, Refund | Intentos, confirmación y reconciliación; proveedor externo por puerto. |
| Logística | ShippingZone, ShippingSettings | País/zona, tramos de peso, cálculo de tarifa. |
| Devoluciones | Return, Exchange | Cantidades elegibles, recepción, inspección, sustitución y resolución. |
| Contenido | ContentEntry, Menu | Borrador, revisión publicada, bloques, rutas y previsualización. |
| Discografía | Release | Temas ordenados, extractos y enlaces por revisión. |
| Eventos | Event | Identidad, calendario y asociación opcional a POS. |
| SEO | SeoRedirect, SeoMigrationRecord | Conservación de paths, mapa y validación. |
| CRM | Contact, ContactList | Datos profesionales, etiquetas, preferencias e historial. |
| Mailing | EmailCampaign | Destinatarios, elegibilidad, plantillas y resultados. |
| Identidad | User, Role | Autenticación, permisos, sesiones/accesos temporales. |
| Auditoría | AuditLog | Evidencia transversal, sin secretos. Dashboard es un modelo de lectura, no una raíz de agregado. |

Un agregado protege sus invariantes locales; las operaciones que afectan a varios agregados (venta, reserva, pago, restitución de stock) usarán casos de uso y transacciones coordinadas. No se asume una clase por tabla ni un repositorio CRUD genérico por entidad.

### 2.1 Vista del dominio comercial (no de persistencia)

Las flechas discontinuas representan colaboración entre agregados a través de casos de uso; no dependencias de infraestructura. Se muestran comportamientos, no setters ni CRUD. Los nombres de métodos son orientativos.

```mermaid
classDiagram
    direction LR
    class Product {
        +publish()
        +changeVariant()
        +archive()
    }
    class ProductVariant {
        +changePrice()
        +changeWeight()
    }
    class InventoryBalance {
        +available()
        +reserve(quantity)
        +consumeReservation(quantity)
        +sellAvailable(quantity)
        +restock(quantity)
    }
    class StockReservation {
        +expiresAt
        +expire()
        +consume()
        +release()
    }
    class Order {
        +confirm()
        +prepare()
        +ship()
        +cancel()
    }
    class OrderItem {
        +quantity
        +priceSnapshot
        +weightSnapshot
    }
    class Sale {
        +complete()
        +voidImmediateError()
    }
    class SaleItem {
        +quantity
        +priceSnapshot
    }
    class Payment {
        +recordCapture()
        +markFailed()
    }
    class Return {
        +approve()
        +registerReceipt()
        +resolve()
    }
    class ReturnItem {
        +requestedQty
        +receivedQty
        +restockQty
    }
    class Exchange {
        +calculateDifference()
        +confirm()
    }
    class Refund {
        +request()
        +confirm()
    }
    Product "1" *-- "0..*" ProductVariant
    InventoryBalance ..> ProductVariant : identidad
    Order "1" *-- "1..*" OrderItem
    Sale "1" *-- "1..*" SaleItem
    Return "1" *-- "1..*" ReturnItem
    Order ..> StockReservation : checkout
    StockReservation ..> InventoryBalance : disponibilidad
    Sale ..> InventoryBalance : venta
    Order ..> Payment : cobro
    Sale ..> Payment : efectivo
    Return ..> Order : origen posible
    Return ..> Sale : origen posible
    Return ..> InventoryBalance : recepción apta
    Return ..> Exchange : sustitución
    Return ..> Refund : resolución monetaria
    Refund ..> Payment : captura
```

**Otros contextos del dominio:** ContentEntry controla revisiones y bloques; Release controla temas, extractos y enlaces; SeoRedirect valida rutas y equivalencias; Contact y ContactList gestionan relaciones profesionales; EmailCampaign crea destinatarios y coordina reglas de envío. Identidad y seguridad autorizan acciones desde Application; el núcleo de comercio no depende de la interfaz de usuario ni del SDK de correo.

### 2.2 Objetos de valor y servicios de dominio
| Objeto / servicio | Responsabilidad |
|---|---|
| Money | Importe exacto, EUR; decimal fijo o céntimos enteros internamente, nunca float. Redondeo explícito y uniforme. |
| Quantity / WeightGrams | Unidades enteras positivas para líneas; peso entero no negativo, positivo para artículos enviables. |
| SKU / PublicPath / EmailAddress / CountryCode | Normalización, formato, restricciones de unicidad en persistencia. |
| AddressSnapshot / OrderLineSnapshot / ShippingQuote | Copias inmutables de datos comerciales; el catálogo o tarifa futura no alteran un pedido. |
| InventoryAvailability | onHand − reserved; protege 0 ≤ reserved ≤ onHand. |
| ShippingCalculator | Suma de pesos por cantidad + embalaje una vez; elige tramo único o devuelve error. |
| ReturnEligibility / RefundCalculator | Cantidades pendientes, pagos, motivos/política versionada, importes acumulados. |
| ExchangeDifference | Coste nuevo + envío aplicable menos crédito original; diferencia con signo. |
| PublicationRules / UrlPolicy | Contenido válido, rutas únicas, borrador aislado, canonicals y redirecciones válidas. |
| CommunicationEligibility | Finalidad, estado, bajas y destinatario elegible antes del envío. |

### 2.3 Arquitectura obligatoria
- **Domain:** TypeScript puro, entidades, objetos de valor e invariantes. No importa Prisma, Express, SDK de pagos, React, Astro ni modelos generados de infraestructura.
- **Application:** casos de uso, puertos, DTO propios, coordinación de transacciones. Depende de dominio; no conoce HTTP, ORM o SDK.
- **Adapters / Infrastructure:** repositorios PostgreSQL/Prisma, adaptadores de pagos, email, almacenamiento y reloj; mapeo entre modelos persistentes y dominio.
- **Presentation:** controladores, rutas, autenticación/validación de entrada y respuestas. No ejecuta lógica de negocio.
- **Composition root:** ensambla implementaciones e inyecta dependencias.
- SOLID como criterio de revisión (SRP, OCP, LSP, ISP, DIP); interfaces estrechas por necesidad del consumidor. Evitar abstracciones artificiales.
- Propuesta de organización vertical por módulo: modules/inventory/{domain,application,infrastructure,presentation}, análoga para los demás; shared kernel pequeño (Money, Clock, errores/resultados, identificadores), no un cajón de lógica comercial.
- Verificación: tests de dominio sin base de datos, tests de casos de uso con puertos falsos, tests de contrato de adaptadores, integración con PostgreSQL real y reglas de dependencias en CI. ADR para decisiones importantes. La selección de librerías no es una garantía de arquitectura.

## 3. Procesos críticos e invariantes

### 3.1 Inventario y reserva
onHand representa existencias contables aún no asignadas definitivamente a una venta. No es un recuento literal de todas las unidades físicamente presentes: mercancía pagada y aún sin enviar ya se compromete y resta de onHand. El saldo es una proyección transaccional del libro de movimientos, y se puede auditar/reconciliar.

- onHand inicial 0; cada entrada/salida/ajuste registra un StockOperation y uno o varios StockMovement (delta firmado no cero).
- available = onHand − reserved. Invariante: 0 ≤ reserved ≤ onHand. Los ajustes por debajo de lo reservado se bloquean; discrepancia física se tramita como incidencia, no se oculta.
- Un carrito no reserva. Al confirmar el checkout se bloquean las variantes en orden estable, se verifican precios y tarifa, se crea Order y reserva de todas sus líneas en una única transacción. Caducidad: createdAt + 15 minutos (hora UTC de servidor).
- Reserva: ACTIVE → CONSUMED, EXPIRED o RELEASED. Solo una transición terminal puede ganar. Se libera por caducidad; el procesamiento de pago en curso no autoriza una prolongación silenciosa de los 15 minutos. Caducidad y webhook usan la misma coordinación transaccional. Un proceso periódico libera en plazo operativo; la comprobación de disponibilidad también excluye o resuelve expiradas en forma atómica.
- Confirmación con reserva activa: reduce onHand y reserved simultáneamente; registra salida. Venta POS: valida available y descuenta onHand, sin tocar reserved.
- Si llega pago legítimo tarde: intenta asignación atómica de unidades disponibles; si faltan, se registra INCIDENT y se reconcilia/reembolsa. No hay sobreventa ni confirmación de entrega.
- Reintentos de POS, ajustes, webhook y reembolso deben usar claves de idempotencia estables; la misma clave no permite cambiar el contenido de una petición.

Ejemplo: onHand=10, reserved=2, available=8. Una venta presencial de 3 deja 7/2/5. Si después se confirma el pedido reservado, queda 5/0/5. Si en lugar de pagar expira, queda 7/0/7.

### 3.2 Pedido, pago y expedición
Se propone separar tres dimensiones; los antiguos estados mezclados de entrega y reembolso en el documento v0.3 pasan a ser vistas derivadas, no estados mutuamente excluyentes.

| Dimensión | Estados de trabajo |
|---|---|
| Order.fulfillmentStatus | PENDING_PAYMENT, CONFIRMED, PREPARING, SHIPPED, DELIVERED, CANCELLED, INCIDENT |
| Payment.status | PENDING, PROCESSING, SUCCEEDED, FAILED, CANCELLED (resultado de cobro; los importes reembolsados se deducen de Refund) |
| Refund.status | PENDING, PROCESSING, SUCCEEDED, FAILED, CANCELLED |

- El pedido se confirma solo si el cobro verificado puede asociarse a unidades. Comprobar referencia, importe exacto, moneda EUR y autenticidad de evento; redirección del navegador no confirma nada.
- El estado monetario agregado del pedido distingue impagado, pagado, reembolso pendiente, parcialmente reembolsado y reembolsado según cobros y reembolsos. No sustituye a SHIPPED o DELIVERED.
- Payment representa una obligación de cobro; PaymentAttempt conserva cada intento online y el importe efectivamente capturado. Se espera un intento exitoso por obligación, pero si el proveedor cobra dos veces se registran ambas capturas y se abre incidencia/reembolso. El total realmente cobrado online es la suma de capturas verificadas; para efectivo es el Payment confirmado. Una restricción no debe hacer perder un hecho externo.
- Cancelación antes de envío: liberar reservas si no consumidas; si se descontaron unidades no expedidas, generar compensación solo una vez tras verificar que pueden reasignarse. Resolver pago/reembolso independientemente. Enviado: flujo de devolución, no cancelación ordinaria.
- Confirmación y correo son independientes: error de envío no desconfirma el pedido; se reintenta con identidad estable. Outbox/tarea de persistencia fiable será decisión del diseño físico.
- Compra invitada: acceso mediante enlace opaco de vida limitada enviado a email; guardar hash del secreto, caducidad, propósito y revocación. No basta con adivinar número de pedido o conocer email. Autorización del objeto para consulta/devolución; sin enumeración de pedidos.

### 3.3 Ventas presenciales
- Sale se confirma conjuntamente con sus líneas, Payment CASH y movimientos. Se guarda total cobrado, no importe entregado ni cambio. El evento es opcional; la operación no depende del módulo de conciertos.
- Error inmediato: SaleVoid con motivo, autor, compensaciones de stock cuando las unidades no han salido o se comprueba su vuelta, y devolución de efectivo cuando realmente se cobró. Nunca se borra la venta original.
- Venta completada real: Return. Evitar anulación si ya hubo devolución o si no se cumple la regla de error inmediato. Ventana/permiso exactos pendientes; por defecto no se presupone un número de minutos.
- La interfaz no dará por confirmada una venta con conexión perdida. Reintento consulta el resultado por clave idempotente; offline completo queda aplazado.

### 3.4 Envío
Peso = Σ (peso histórico de variante × cantidad) + embalaje global, una vez.
- Zona con países habilitados; país pertenece a una zona única activa. Por ahora ES y países UE seleccionados; posible tratamiento diferenciado de territorios pendiente. Tramos enteros inclusivos [min, max], min ≤ max; sin solapamiento. Si no hay peso/destino válido, bloquear checkout.
- Registrar dirección, importe, país, zona, límites del tramo y peso como snapshots. Transportista y seguimiento opcionales. No diseñar todavía cálculo de impuestos o aduanas avanzados; fórmula de importes/impuestos y obligaciones se validarán antes de activar comercio real.

### 3.5 Devoluciones, sustituciones y reembolsos
- Return tiene origen exclusivo Order o Sale. Cada ReturnItem referencia una línea de ese mismo origen; el máximo acumulado de solicitudes/resoluciones activas no puede superar lo adquirido. Rechazadas/canceladas sin efectos liberan el derecho operativo a solicitar; aprobadas y recibidas se controlan por separado.
- 0 ≤ restockQty ≤ receivedQty ≤ approvedQty ≤ requestedQty; recepciones parciales registradas, estado por recepción. No reincorporar daño o falta de recepción; movimiento de entrada idempotente por recepción/unidad.
- Return: REQUESTED, APPROVED, REJECTED, RECEIVED, INSPECTED, COMPLETED, CANCELLED; para parciales mostrar cantidades y progreso. No usar COMPLETED para asumir reembolso monetario exitoso.
- Refund se vincula al Payment y, si es online, al PaymentAttempt concreto que capturó los fondos; en efectivo ese FK es nulo. Se vincula además a un único expediente (Return, OrderCancellation o SaleVoid), salvo originType PAYMENT_CORRECTION, reservado a corregir capturas erróneas o duplicadas con motivo verificable, sin alterar el stock. En ese caso esos tres FK son nulos. Separar importe de artículos/envío; descontar reembolsado y comprometido en estados pendientes/procesando para evitar exceso concurrente. Un fallo libera comprometido solo tras confirmar ausencia de reembolso. Reintentar tras reconciliar referencia de proveedor, no a ciegas.
- Exchange relaciona ReturnItem con nuevas líneas/variantes. No es una venta nueva desconectada. Comprobar existencias, calcular crédito histórico, precio de sustituto y gastos aplicables. Diferencia cero: sin cobro ni reembolso. Diferencia positiva: cobro adicional relacionado con Exchange, no registrar como pagado hasta validación. Diferencia negativa: Refund sobre pago original si procede. La política exacta de precio y logística queda pendiente de decisión; registrar snapshot de cálculo.
- Sustituciones no heredan automáticamente reserva de 15 minutos (regla confirmada solo para checkout). Se propone asignar unidades al confirmar de forma atómica, y si hay un cobro adicional pendiente, no completar hasta resolverlo; si no hay stock entonces incidencia y alternativa/reembolso. Política alternativa de reserva para sustitución queda por validar.
- Salida de sustitución y entrada de devuelto son hechos separados y enlazados. Una unidad de reemplazo conserva relación con su origen; si también se devuelve, será necesario extender trazabilidad de la cadena y límites económicos antes de habilitar ese escenario; se marca como pendiente.
- El tratamiento de gastos de envío distingue motivo y política, devoluciones parciales/totales, ida y retorno. No automatizar porcentajes ni plazos aún no confirmados. Política versionada y revisada antes de uso real; conservar la versión aplicable al pedido y la resolución desglosada.

### 3.6 CMS, discografía y migración SEO
- ContentEntry controla identidad y ruta. Las ediciones generan ContentRevision en borrador, sin cambiar la revisión publicada hasta publicar. FK compuestas/validación garantizan que los punteros de borrador/publicación pertenecen a la misma entrada. Menús y enlaces deben referenciar el contenido publicado.
- Bloques estructurados JSON con schemaVersion; catálogo limitado de tipos en código. Validar enlaces, sanitizar texto enriquecido, evitar HTML/scripts arbitrarios. MediaReference mantiene referencias explícitas (no solo IDs enterrados en JSON).
- Release y Track son propios del dominio musical. ReleaseRevision y TrackRevision capturan lo publicado; lista ordenada de temas, portada, extracto opcional y enlaces Spotify/Apple Music por lanzamiento o tema. Sin autoplay; un extracto por vez como propuesta de diseño. Extractos del material propio/autorizado, no descargar o reconstruir catálogos externos. Duración, formatos, cola y alojamiento pendientes. Verificar coherencia pertenencia de tema a lanzamiento y revisión.
- Event tiene identidad estable y datos operativos; cambios de información pública se materializan en snapshot de la revisión JSON tipada (campos estructurados en ContentRevision, definidos en diseño físico). El POS no depende del estado público del evento.
- Los paths existentes se conservan cuando es viable; inventario SEO real, equivalencias y datos base aún no disponibles. SeoRedirect guarda 301 de origen único a destino final equivalente, sin cadenas/bucles; contenido retirado sin equivalente puede tener tratamiento 404/410 documentado en SeoMigrationRecord. Redirecciones técnicas ejecutadas en servidor/infraestructura. Sitemap solo publicado/canónico/indexable, staging protegido y validación previa/posterior. No se garantiza una posición concreta de búsqueda.
- El sistema permite editar toda la web desde el panel, pero no se pretende reproducir un CMS generalista.

### 3.7 CRM, mailing, identidad y PWA
- Contact y comprador de Order son conceptos distintos. Listas y etiquetas N:M. Preferencias por finalidad y exclusiones por email normalizado; importaciones no anulan bajas.
- Comunicaciones individuales y por listas: Campaign del tipo INDIVIDUAL/LIST crea destinatarios deduplicados, reevalúa elegibilidad antes de enviar, usa proveedor externo y registra entrega/rebote/baja; las notificaciones transaccionales de pedido/recuperación son un flujo separado.
- User, Role y Permission: servidor autoriza cada operación; revocar sesión o verificar cambios de permisos. Session y AccessToken almacenan solo hash de secreto. Auditoría mínima y seguro por defecto; no credenciales, tarjetas ni contenido personal innecesario.
- Todas las operaciones principales adaptadas a móvil; PWA instalable en primera versión completa. No cachear datos privados indiscriminadamente. Sincronización offline, cierres de caja y escaneo fuera del MVP.

## 4. Modelo relacional lógico y diccionario de datos

Convenciones: PK clave primaria; FK foránea; UQ única; XOR una y solo una referencia según origen; IDs UUID como propuesta. Fechas/horas en UTC; fechas de lanzamiento independientes de zona horaria. Cantidades y pesos enteros; importes exactos en EUR. Los nombres son lógicos (inglés técnico); los detalles de tipos, nulabilidad, tamaños, índices y constraints SQL corresponden al modelo físico. Las entidades de infraestructura (sesiones, eventos de proveedor, auditoría, snapshots) no tienen por qué ser entidades de dominio.

Los siete diagramas permiten navegar por zonas sin sacrificar legibilidad. Las relaciones de origen polimórfico StockOperation.sourceType/sourceId y AuditLog.entityType/entityId son referencias lógicas, no FK genéricas; deberán validarse con la aplicación o sustituirse por relaciones tipadas durante el modelo físico.

### 4.1 Identidad y seguridad

| Entidad | Claves lógicas | Atributos relevantes | Responsabilidad |
|---|---|---|---|
| `User` | PK id; UQ email | name, passwordHash, status, createdAt, updatedAt | Miembro del grupo; identidad de acceso. |
| `Role` | PK id; UQ code | name, description | Agrupa permisos. |
| `Permission` | PK id; UQ code | description | Capacidad concreta de ejecución/consulta. |
| `UserRole` | PK (userId, roleId); FK userId, roleId | assignedAt | Asignación de roles. |
| `RolePermission` | PK (roleId, permissionId); FK ambos | — | Asignación de permisos. |
| `Session` | PK id; FK userId; UQ tokenHash | expiresAt, revokedAt | Sesión revocable; solo hash del secreto. |
| `AccessToken` | PK id; FK userId opcional, orderId opcional; UQ tokenHash | purpose, expiresAt, usedAt, revokedAt | Invitación/recuperación o acceso temporal a pedido de invitado; exactamente un destinatario válido según propósito. |
| `AuditLog` | PK id; FK actorUserId opcional | actorType, actorRef, action, entityType, entityId, outcome, occurredAt, safeDetails | Auditoría de negocios; no secretos ni datos innecesarios. |

### 4.2 Catálogo e inventario

| Entidad | Claves lógicas | Atributos relevantes | Responsabilidad |
|---|---|---|---|
| `ProductCategory` | PK id; UQ slug | name, active | Clasificación del catálogo. |
| `Product` | PK id; FK categoryId opcional; UQ slug | name, description, status, publishedAt | Raíz del catálogo. Publicación/archivo. |
| `ProductVariant` | PK id; FK productId; UQ sku | attributes, priceEUR, weightGrams, lowStockThreshold, active | Unidad comercializable (también variante única para artículo sin opciones). |
| `ProductImage` | PK id; FK productId, mediaId, variantId opcional | position | Imagen ordenada; la variante, si existe, debe pertenecer al producto. |
| `InventoryBalance` | PK/FK variantId | onHand, reserved, version, updatedAt | Saldo transaccional por variante; disponible = onHand − reserved. |
| `StockOperation` | PK id; UQ operationKey | kind, sourceType, sourceId, actorUserId opcional, occurredAt, reason | Identidad idempotente del hecho de negocio que origina movimientos. |
| `StockMovement` | PK id; FK operationId, variantId; UQ (operationId, lineKey) | lineKey, deltaUnits, kind, occurredAt | Libro inmutable de cambios de existencias contables. |
| `StockReservation` | PK id; FK orderId; UQ orderId | createdAt, expiresAt, status | Reserva de checkout por pedido, exactamente 15 minutos. |
| `ReservationItem` | PK (reservationId, variantId); FK reservationId, variantId | quantity | Unidades reservadas de cada variante. |

### 4.3 Ventas, pedidos, pagos y envíos

| Entidad | Claves lógicas | Atributos relevantes | Responsabilidad |
|---|---|---|---|
| `Order` | PK id; UQ orderNumber; UQ checkoutKey; FK policyVersionId | guestName, guestEmail, addressSnapshot, policySnapshot, fulfillmentStatus, subtotalEUR, shippingEUR, totalEUR, createdAt | Compra invitada, recepción y cumplimiento del pedido. |
| `OrderItem` | PK id; FK orderId, variantId | productNameSnapshot, variantSnapshot, skuSnapshot, unitPriceEUR, quantity, unitWeightGrams, netLineEUR | Línea histórica e inmutable al aceptar compra. |
| `OrderStateHistory` | PK id; FK orderId | fromStatus, toStatus, actorRef, reason, occurredAt | Historial de transiciones de cumplimiento. |
| `Sale` | PK id; UQ saleNumber; UQ operationKey; FK actorUserId, eventId opcional, policyVersionId | status, policySnapshot, totalEUR, completedAt | Venta presencial en efectivo; solo total cobrado, evento opcional. |
| `SaleItem` | PK id; FK saleId, variantId | productNameSnapshot, variantSnapshot, skuSnapshot, unitPriceEUR, quantity, netLineEUR | Líneas históricas de una venta presencial. |
| `SaleVoid` | PK id; FK saleId; UQ saleId | reason, actorUserId, occurredAt | Corrección excepcional de error inmediato; registro original intacto. |
| `OrderCancellation` | PK id; FK orderId; UQ orderId | reason, actorRef, requestedAt, status | Cancelación antes de envío; coordina liberación/reversión y devolución de dinero. |
| `Payment` | PK id; FK orderId o saleId o exchangeId (XOR) | method, amountEUR, status, provider, createdAt | Importe de una obligación de cobro; un origen exclusivo. CASH local u ONLINE. |
| `PaymentAttempt` | PK id; FK paymentId; UQ attemptKey; UQ provider/externalRef si existe | providerAccount, status, externalRef, expectedAmountEUR, capturedAmountEUR, capturedAt, initiatedAt | Intento de pago en proveedor; se conserva el historial de reintentos. |
| `PaymentEvent` | PK id; UQ (provider, providerAccount, externalEventId); FK attemptId o refundId opcionales | type, receivedAt, processedAt, processingStatus, payloadRef | Buzón de notificaciones verificadas y deduplicación; no guardar datos de tarjeta. |
| `ShippingZone` | PK id; UQ name | active | Agrupa destinos con la misma tarifa. |
| `ShippingDestination` | PK id; FK zoneId; UQ countryCode | countryCode ISO-2, active | País habilitable en una sola zona; inicialmente ES y UE seleccionada. |
| `ShippingRate` | PK id; FK zoneId | minGrams, maxGrams, amountEUR, active | Tramo inclusivo; sin solapamientos de tramos vigentes por zona. |
| `ShippingSettings` | PK id (singleton) | packagingWeightGrams, updatedAt | Peso global de embalaje aplicable una vez por pedido. |
| `OrderShipping` | PK/FK orderId; FK shippingRateId opcional | zoneSnapshot, countryCode, rateBoundsSnapshot, itemsWeightGrams, packagingWeightGrams, totalWeightGrams, amountEUR, carrier, trackingRef, shippedAt, deliveredAt | Coste y condiciones históricas; datos de expedición posteriores. |

### 4.4 Devoluciones y sustituciones

| Entidad | Claves lógicas | Atributos relevantes | Responsabilidad |
|---|---|---|---|
| `ReturnPolicyVersion` | PK id; UQ version | effectiveAt, status, conditionsSummary, publishedAt | Versión inmutable tras publicar; condiciones comerciales pendientes de validación. |
| `ReturnPolicyRule` | PK id; FK policyVersionId; UQ (policyVersionId, reasonCode) | reasonCode, eligibilityRule, outboundShippingRule, returnShippingRule | Regla versionada por motivo, nunca sobrepasa derechos aplicables. |
| `Return` | PK id; FK orderId o saleId (XOR), policyVersionId; UQ returnNumber | initiatorType, initiatorUserId opcional, status, reasonCode, decisionReason, createdAt | Expediente de devolución parcial/total, solicitud pública o interna. |
| `ReturnItem` | PK id; FK returnId, orderItemId o saleItemId (XOR) | requestedQty, approvedQty, receivedQty, restockQty, condition, reasonCode | Cantidad y resolución por artículo original; límites acumulados. |
| `ReturnReceipt` | PK id; FK returnItemId; UQ operationKey | receivedQty, condition, restockQty, actorUserId, occurredAt | Recepción e inspección parcial trazable; evita duplicar entradas. |
| `Exchange` | PK id; FK returnId; UQ operationKey | status, creditEUR, replacementEUR, shippingEUR, differenceEUR | Sustitución vinculada a devolución; diferencia económica resuelta antes de confirmar. |
| `ExchangeItem` | PK id; FK exchangeId, returnItemId, replacementVariantId | quantity, replacementNameSnapshot, skuSnapshot, unitPriceEUR | Vincula artículo devuelto con nueva variante, con precio histórico. |
| `Refund` | PK id; FK paymentId, paymentAttemptId opcional, returnId/orderCancellationId/saleVoidId opcionales (XOR); UQ operationKey | originType, correctionReason opcional, amountEUR, itemAmountEUR, shippingAmountEUR, status, method, createdAt | Reembolso por dinero efectivamente cobrado; incluye desglose y estado. |
| `RefundTransaction` | PK id; FK refundId; UQ attemptKey; UQ provider/externalRef si existe | provider, externalRef, status, processedAt | Intentos y reconciliación externa; sin transacción de proveedor para efectivo. |

### 4.5 CMS, discografía y SEO

| Entidad | Claves lógicas | Atributos relevantes | Responsabilidad |
|---|---|---|---|
| `ContentEntry` | PK id; UQ publicPath | kind, status, draftRevisionId opcional, publishedRevisionId opcional, createdAt | Identidad de publicación; un path por contenido; indexa solo revisión publicada. |
| `ContentRevision` | PK id; FK entryId, authorUserId; UQ (entryId, revisionNo) | revisionNo, title, excerpt, seoTitle, seoDescription, canonicalOverride opcional, indexable, structuredDataJSON, createdAt, publishedAt | Versión editorial; edición separada del contenido publicado. |
| `ContentBlock` | PK id; FK revisionId; UQ (revisionId, position) | type, schemaVersion, position, dataJSON, settingsJSON | Instancia de bloque validada por tipo; catálogo de tipos en código. |
| `Media` | PK id; UQ storageKey | mimeType, sizeBytes, altText, visibility, rightsStatus, durationSeconds opcional | Recurso multimedia propio/autorizado. Borradores privados. |
| `MediaReference` | PK id; FK mediaId, revisionId; FK blockId opcional | usage, position | Relación explícita de archivos con revisión/bloque; bloque de la misma revisión. |
| `Event` | PK id; FK contentEntryId; UQ contentEntryId | startsAt, endsAt opcional, location, ticketUrl, status | Identidad de concierto; datos operativos; contenido mostrado se publica por revisión. |
| `Release` | PK id; FK contentEntryId; UQ contentEntryId | type, releaseDate | Identidad de álbum, EP o single; metadatos publicados en revisión musical. |
| `ReleaseRevision` | PK id; FK releaseId, contentRevisionId; UQ contentRevisionId | title, releaseDate, releaseType, coverMediaId opcional | Snapshot editorial de lanzamiento. |
| `Track` | PK id; FK releaseId | stableKey | Identidad de tema; no cambia si se reordena. |
| `TrackRevision` | PK id; FK releaseRevisionId, trackId, excerptMediaId opcional; UQ (releaseRevisionId, position); UQ (releaseRevisionId, trackId) | title, position, durationSeconds opcional | Título/orden y extracto autorizado opcional; snapshot del tema. |
| `MusicLink` | PK id; FK releaseRevisionId o trackRevisionId (XOR) | platform, url | Spotify/Apple Music; un enlace por plataforma y nivel. |
| `Menu` | PK id; UQ key | name | Menú de navegación configurable. |
| `MenuItem` | PK id; FK menuId, parentId opcional, contentEntryId opcional | label, externalUrl opcional, position | Enlace interno o externo; jerarquía sin ciclos. |
| `SeoRedirect` | PK id; UQ sourcePath | targetPath, active, statusCode=301, reason, createdAt | Mapa de redirección de URL antigua a equivalente público final. |
| `SeoMigrationRecord` | PK id; UQ legacyUrl | legacyUrl, targetPath opcional, disposition, baselineMeta, priority, validationStatus | Inventario y validación de migración (puede importarse del registro de trabajo). |

### 4.6 CRM y comunicaciones

| Entidad | Claves lógicas | Atributos relevantes | Responsabilidad |
|---|---|---|---|
| `Contact` | PK id | name, organization, emailNormalized, phone, website, category, notes, status | Contacto profesional; no se crea automáticamente con una compra. |
| `ContactTag` | PK id; UQ name | — | Etiqueta. |
| `ContactTagAssignment` | PK (contactId, tagId); FK ambos | — | Relación N:M de etiquetas. |
| `ContactList` | PK id; UQ name | description | Lista de distribución. |
| `ContactListMember` | PK (listId, contactId); FK ambos | addedAt | Relación N:M de listas. |
| `CommunicationPreference` | PK id; FK contactId; UQ (contactId, purpose) | purpose, status, basisRef, updatedAt | Evidencia/estado por finalidad; decisión de elegibilidad. |
| `EmailSuppression` | PK id; UQ (emailNormalized, scope) | scope, reason, createdAt | Exclusión por email normalizado, incluso si hay duplicados o se importa otro contacto. |
| `EmailTemplate` | PK id | name, subject, body, active | Plantilla reutilizable, no modifica envíos históricos. |
| `EmailCampaign` | PK id; FK createdByUserId, templateId opcional | kind, subjectSnapshot, bodySnapshot, status, createdAt, scheduledAt opcional | Comunicación individual o por listas; planificación y estado. |
| `EmailRecipient` | PK id; FK campaignId, contactId opcional; UQ (campaignId, emailSnapshot) | emailSnapshot, eligibilitySnapshot, status, providerMessageId opcional, sentAt | Destinatario histórico deduplicado y reevaluado antes de enviar. |
| `EmailDeliveryEvent` | PK id; FK recipientId; UQ (provider, externalEventId) | type, occurredAt, receivedAt | Historial de entrega, rebote o baja según proveedor. |
| `CommunicationLog` | PK id; FK contactId, recipientId opcional, actorUserId opcional | channel, summary, occurredAt | Historial de interacciones externas/manuales y envíos vinculados. |

### 4.7 Relaciones adicionales y consistencia
- Order debe conservar policyVersionId aplicable (FK ReturnPolicyVersion) y snapshot de condiciones; Sale correspondiente conserva la política de venta presencial. Return usa la versión del origen o una resolución justificada sin rebajar derechos. Los FK figuran en el diccionario y la vista de devoluciones.
- ActorUserId de StockOperation, ReturnReceipt, SaleVoid, registros de auditoría e historial referencia User cuando es humano; alternativas de proceso/guest se identifican explícitamente. No se borran usuarios con referencias históricas, se desactivan.
- Una variante puede cambiar datos comerciales pero las líneas históricas no. Un producto sin tallas utiliza una variante única; para venta necesita variantes activas publicadas.
- PaymentEvent puede llegar sin relación resuelta; se retiene como pendiente de conciliación. No se confía en un evento sin verificación. Una vez interpretado, el destino es intento de pago o reembolso, no ambos.
- MenuItem padre debe pertenecer a mismo menú. MusicLink tiene restricción de unicidad por plataforma y origen, y URL permitida. SeoRedirect no referencia necesariamente ContentEntry (puede apuntar a rutas públicas fijas de catálogo, etc.); validación contra inventario de rutas.
- OrderShipping es un snapshot obligatorio cuando se crea el pedido; ShippingSettings es configuración global no vinculada por FK a pedidos históricos.
- StockOperation.sourceId identifica pedido, venta, recepción, etc., y vincula el hecho contable. StockReservation y sus líneas no son movimientos físicos.
- En ReturnItem se verificará el origen XOR, pertenencia al mismo Order/Sale, y límites acumulados bajo concurrencia. ExchangeItem referencia ReturnItem del mismo Return. Las cantidades sustituibles no pueden superar las elegibles.
- ContentRevision contiene además datos estructurados del tipo de contenido (página/noticia/evento) para preservar los valores publicados; permisos autorUserId. La relación de punteros a revisiones (draftRevisionId/publishedRevisionId) es múltiple referencia a la misma tabla, no se dibuja como arista circular para legibilidad.
- EmailSuppression se consulta por email+finalidad y no requiere FK a un contacto, para no perder supresiones cuando se archiva/importa un contacto.

## 5. Diagramas ERD editables (Mermaid)
Cardinalidad 1, 0..1, 0..N y 1..N. XOR se valida como restricción adicional; dos aristas opcionales no expresan esa exclusión por sí solas. Para Refund se admite también una corrección monetaria justificada con los tres FK de expediente nulos. Los diagramas son vistas del mismo modelo; las entidades de referencia se repiten solo para mostrar relaciones. El PDF muestra claves principales y cardinalidades; las tablas anteriores son el diccionario.

### 5.1 Catálogo e inventario
Unidad comercializable, saldo, libro de movimientos y reserva de checkout.

```mermaid
erDiagram
    PRODUCT_CATEGORY o|--o{ PRODUCT : "relacion"
    PRODUCT ||--o{ PRODUCT_VARIANT : "relacion"
    PRODUCT ||--o{ PRODUCT_IMAGE : "relacion"
    PRODUCT_VARIANT o|--o{ PRODUCT_IMAGE : "relacion"
    MEDIA ||--o{ PRODUCT_IMAGE : "relacion"
    PRODUCT_VARIANT ||--|| INVENTORY_BALANCE : "relacion"
    STOCK_OPERATION ||--|{ STOCK_MOVEMENT : "relacion"
    PRODUCT_VARIANT ||--o{ STOCK_MOVEMENT : "relacion"
    ORDER ||--o| STOCK_RESERVATION : "relacion"
    STOCK_RESERVATION ||--|{ RESERVATION_ITEM : "relacion"
    PRODUCT_VARIANT ||--o{ RESERVATION_ITEM : "relacion"
```

### 5.2 Pedidos y ventas
Canales separados; mismas variantes. El pago nunca sustituye el estado de preparación/envío.

```mermaid
erDiagram
    PRODUCT_VARIANT ||--o{ ORDER_ITEM : "relacion"
    ORDER ||--|{ ORDER_ITEM : "relacion"
    ORDER ||--o{ ORDER_STATE_HISTORY : "relacion"
    PRODUCT_VARIANT ||--o{ SALE_ITEM : "relacion"
    SALE ||--|{ SALE_ITEM : "relacion"
    EVENT o|--o{ SALE : "relacion"
    USER ||--o{ SALE : "relacion"
    SALE ||--o| SALE_VOID : "relacion"
    ORDER ||--o| ORDER_CANCELLATION : "relacion"
    ORDER o|--o{ PAYMENT : "XOR"
    SALE o|--o{ PAYMENT : "XOR"
    EXCHANGE o|--o{ PAYMENT : "XOR"
    PAYMENT ||--o{ PAYMENT_ATTEMPT : "relacion"
    PAYMENT_ATTEMPT o|--o{ PAYMENT_EVENT : "relacion"
    REFUND o|--o{ PAYMENT_EVENT : "relacion"
    PAYMENT ||--o{ REFUND : "relacion"
    PAYMENT_ATTEMPT o|--o{ REFUND : "cobro online"
    ORDER_CANCELLATION o|--o{ REFUND : "XOR"
    SALE_VOID o|--o{ REFUND : "XOR"
```

### 5.3 Envíos por peso
Configuración de tarifas y snapshot logístico por pedido. ShippingSettings es global.

```mermaid
erDiagram
    ORDER ||--|{ ORDER_ITEM : "relacion"
    SHIPPING_ZONE ||--o{ SHIPPING_DESTINATION : "relacion"
    SHIPPING_ZONE ||--o{ SHIPPING_RATE : "relacion"
    SHIPPING_RATE o|--o{ ORDER_SHIPPING : "relacion"
    ORDER ||--|| ORDER_SHIPPING : "relacion"
    SHIPPING_SETTINGS {
        uuid id PK
    }
```

### 5.4 Devoluciones, sustituciones y reembolsos
Origen exclusivo, recepción trazable y resolución financiera independiente.

```mermaid
erDiagram
    PRODUCT_VARIANT ||--o{ ORDER_ITEM : "relacion"
    ORDER ||--|{ ORDER_ITEM : "relacion"
    PRODUCT_VARIANT ||--o{ SALE_ITEM : "relacion"
    SALE ||--|{ SALE_ITEM : "relacion"
    SALE ||--o| SALE_VOID : "relacion"
    ORDER ||--o| ORDER_CANCELLATION : "relacion"
    ORDER o|--o{ PAYMENT : "XOR"
    SALE o|--o{ PAYMENT : "XOR"
    EXCHANGE o|--o{ PAYMENT : "XOR"
    RETURN_POLICY_VERSION ||--o{ RETURN_POLICY_RULE : "relacion"
    RETURN_POLICY_VERSION ||--o{ RETURN : "relacion"
    RETURN_POLICY_VERSION ||--o{ ORDER : "relacion"
    RETURN_POLICY_VERSION ||--o{ SALE : "relacion"
    ORDER o|--o{ RETURN : "XOR"
    SALE o|--o{ RETURN : "XOR"
    RETURN ||--|{ RETURN_ITEM : "relacion"
    ORDER_ITEM o|--o{ RETURN_ITEM : "XOR"
    SALE_ITEM o|--o{ RETURN_ITEM : "XOR"
    RETURN_ITEM ||--o{ RETURN_RECEIPT : "relacion"
    RETURN ||--o{ EXCHANGE : "relacion"
    EXCHANGE ||--|{ EXCHANGE_ITEM : "relacion"
    RETURN_ITEM ||--o{ EXCHANGE_ITEM : "relacion"
    PRODUCT_VARIANT ||--o{ EXCHANGE_ITEM : "relacion"
    PAYMENT ||--o{ REFUND : "relacion"
    RETURN o|--o{ REFUND : "XOR"
    ORDER_CANCELLATION o|--o{ REFUND : "XOR"
    SALE_VOID o|--o{ REFUND : "XOR"
    REFUND ||--o{ REFUND_TRANSACTION : "relacion"
```

### 5.5 CMS, discografía y SEO
Revisiones editoriales y extractos opcionales; SEO conservado mediante mapa de migración.

```mermaid
erDiagram
    CONTENT_ENTRY ||--|{ CONTENT_REVISION : "relacion"
    CONTENT_REVISION ||--o{ CONTENT_BLOCK : "relacion"
    CONTENT_REVISION ||--o{ MEDIA_REFERENCE : "relacion"
    MEDIA ||--o{ MEDIA_REFERENCE : "relacion"
    CONTENT_BLOCK o|--o{ MEDIA_REFERENCE : "relacion"
    CONTENT_ENTRY ||--o| EVENT : "relacion"
    CONTENT_ENTRY ||--o| RELEASE : "relacion"
    RELEASE ||--o{ RELEASE_REVISION : "relacion"
    CONTENT_REVISION ||--o| RELEASE_REVISION : "relacion"
    MEDIA o|--o{ RELEASE_REVISION : "portada"
    RELEASE ||--o{ TRACK : "relacion"
    RELEASE_REVISION ||--o{ TRACK_REVISION : "relacion"
    TRACK ||--o{ TRACK_REVISION : "relacion"
    MEDIA o|--o{ TRACK_REVISION : "extracto"
    RELEASE_REVISION o|--o{ MUSIC_LINK : "XOR"
    TRACK_REVISION o|--o{ MUSIC_LINK : "XOR"
    MENU ||--o{ MENU_ITEM : "relacion"
    MENU_ITEM o|--o{ MENU_ITEM : "padre"
    CONTENT_ENTRY o|--o{ MENU_ITEM : "interno"
    SEO_MIGRATION_RECORD {
        uuid id PK
    }
    SEO_REDIRECT {
        uuid id PK
    }
```

### 5.6 CRM y comunicaciones
Contactos profesionales, listas, elegibilidad, envíos y registros históricos.

```mermaid
erDiagram
    CONTACT ||--o{ CONTACT_TAG_ASSIGNMENT : "relacion"
    CONTACT_TAG ||--o{ CONTACT_TAG_ASSIGNMENT : "relacion"
    CONTACT_LIST ||--o{ CONTACT_LIST_MEMBER : "relacion"
    CONTACT ||--o{ CONTACT_LIST_MEMBER : "relacion"
    CONTACT ||--o{ COMMUNICATION_PREFERENCE : "relacion"
    CONTACT ||--o{ COMMUNICATION_LOG : "relacion"
    EMAIL_TEMPLATE o|--o{ EMAIL_CAMPAIGN : "relacion"
    USER ||--o{ EMAIL_CAMPAIGN : "relacion"
    EMAIL_CAMPAIGN ||--o{ EMAIL_RECIPIENT : "relacion"
    CONTACT o|--o{ EMAIL_RECIPIENT : "relacion"
    EMAIL_RECIPIENT ||--o{ EMAIL_DELIVERY_EVENT : "relacion"
    EMAIL_RECIPIENT o|--o{ COMMUNICATION_LOG : "relacion"
    EMAIL_SUPPRESSION {
        uuid id PK
    }
```

### 5.7 Identidad y seguridad
Usuarios, roles, sesiones, acceso seguro de invitados y auditoría.

```mermaid
erDiagram
    USER ||--o{ USER_ROLE : "relacion"
    ROLE ||--o{ USER_ROLE : "relacion"
    ROLE ||--o{ ROLE_PERMISSION : "relacion"
    PERMISSION ||--o{ ROLE_PERMISSION : "relacion"
    USER ||--o{ SESSION : "relacion"
    USER o|--o{ ACCESS_TOKEN : "usuario"
    ORDER o|--o{ ACCESS_TOKEN : "invitado"
    USER o|--o{ AUDIT_LOG : "actor"
```

## 6. Puertos, casos de uso y puntos de consistencia

| Caso de uso | Puertos mínimos propuestos | Consistencia / prueba |
|---|---|---|
| Crear producto/variante | ProductRepository, UnitOfWork | SKU único, producto/variante y saldo inicial coherentes. |
| Ajustar stock | InventoryRepository, StockOperationRepository, UnitOfWork, Clock | Bloqueo, saldo y movimiento atómicos; sin afectar unidades reservadas. |
| Registrar venta POS | SaleRepository, InventoryPort, PaymentRepository, UnitOfWork | Venta, pago efectivo y movimientos o ninguno; clave idempotente. |
| Calcular envío | ShippingRateRepository | Función pura de pesos y zona; sin tarifa inválida. |
| Crear pedido / reserva | OrderRepository, InventoryPort, ShippingQuotePort, Clock, UnitOfWork | Todas las líneas reservadas o ninguna; 15 min. |
| Iniciar pago | PaymentGateway, PaymentRepository | Mandato externo desacoplado; registrar intento antes de invocar; reintentos seguros. |
| Confirmar pago / expirar | PaymentGateway, PaymentEventRepository, OrderRepository, InventoryPort, Clock, UnitOfWork | Carrera entre confirmación/caducidad; no duplicar salida. |
| Cancelar pedido | OrderRepository, InventoryPort, RefundPort | No restock múltiple; conciliar proveedor antes de repetir. |
| Anular venta inmediata | SaleRepository, InventoryPort, RefundPort | Historial original; dinero y stock compensados si procede. |
| Solicitar / aprobar / recibir devolución | ReturnRepository, EligibilityPolicy, Order/SaleReadPort, InventoryPort | Origen exclusivo, cantidades acumuladas; invitado verificado. |
| Resolver sustitución | ExchangeRepository, InventoryPort, Payment/RefundPort | Diferencia justificada; dos movimientos separados. |
| Enviar reembolso | RefundRepository, PaymentGateway, UnitOfWork | Límite acumulado, idempotencia, reconciliación. |
| Publicar página/álbum | ContentRepository, ReleaseRepository, MediaPort, UrlPolicy | Publicación atómica de revisión; borrador no visible. |
| Enviar comunicación | ContactReadPort, CampaignRepository, MailGateway, EligibilityPolicy | Revisar bajas y deduplicar antes de envío. |

Los puertos son contratos de aplicación/dominio según responsabilidad, nunca interfaces que devuelvan tipos Prisma. UnitOfWork permite compartir contexto transaccional sin exponer cliente SQL al dominio. Las llamadas externas no se mantienen dentro de bloqueos de DB: registrar intención, invocar adaptador, reconciliar resultado, confirmar transacción. Se recomienda inbox de eventos y outbox/tareas fiables (diseño físico pendiente), con consumidores idempotentes. Correo, pagos o almacenamiento fallidos no deben romper silenciosamente el estado local.

## 7. Restricciones e índices candidatos

| Invariante | Garantía prevista |
|---|---|
| SKU, paths, email de usuarios, claves de idempotencia | UNIQUE y normalización previa; índices para búsqueda y referencias. |
| onHand ≥ reserved ≥ 0 | CHECK local; actualización atómica con bloqueo o compare-and-swap por versión. |
| Libro de movimientos consistente con saldo | Escritura conjunta en transacción; reconciliación con suma de deltas; no editar/borrar movimientos. |
| Reserva no terminal dos veces | Transición condicionada al estado ACTIVE; índice (status, expiresAt); bloqueo de pedido/reserva y variantes en orden fijo. |
| Unicidad destinatario/respuesta externa | Índices compuestos por campaña/email y proveedor/cuenta/evento. |
| Origen exclusivo de pago, devolución, reembolso y enlace musical | CHECK XOR condicionado por originType para Refund (PAYMENT_CORRECTION exige todos los FK de expediente nulos); FK de origen y pertenencia; constraint/triggers o transacción de aplicación cuando proceda. |
| Cantidades retornadas y reembolsos acumulados | Bloqueo del origen y del cobro; suma de cantidades/importes procesados y comprometidos. CHECK local no basta para una suma de varias filas. |
| Zonas y tarifas | Tramos inclusivos; restricción de exclusión o validación transaccional por zona; sin intersección. |
| Revisiones publicadas y rutas | Punteros pertenecientes al contenido; publicar snapshot inmutable, validación de ruta global. |
| Menús / redirects | Impedir ciclos/auto-redirección; objetivo público/canónico; no colisiones con rutas activas. |
| Integridad histórica | RESTRICT o archivo lógico en vez de CASCADE sobre datos comerciales; retención/anonimización revisada. |
| Permisos | Backend por caso de uso y por objeto; roles no codificados en frontend como seguridad. |

Índices adicionales sujetos a consultas: product(categoryId,status), variant(productId,active), stock_movement(variantId,occurredAt), order(fulfillmentStatus,createdAt), sale(createdAt), return(status,createdAt), refund(paymentId,status), content_entry(kind,status), track_revision(releaseRevisionId,position), contact(emailNormalized), recipient(campaignId,status). No extrapolar índices al azar; verificar consultas y restricciones en PostgreSQL.

## 8. Trazabilidad y validación mínima

| Requisito / caso | Evidencia de aceptación |
|---|---|
| INV; UC-INV-03/04/05/06/07 | Movimientos iniciales y ajustes, saldo reconciliado, bloqueo de salida que compromete reservas. |
| POS; UC-POS-04/06 | Dos ventas de última unidad: solo una; retry sin duplicar; anulación con motivos y compensación. |
| SHOP; UC-SHOP-04/05/07/08 | Límites de peso, embalaje una vez, país no habilitado; dos checkouts simultáneos; expiración exacta; pago tardío y webhook repetido. |
| SHOP; UC-SHOP-11 | Cancelación no expedida con/sin cobro, no reentrada duplicada; enviado deriva a devolución. |
| RETURN; UC-RETURN-01 a 09 | Invitado sin cuenta mediante token seguro; acceso a pedido ajeno rechazado; devolución parcial/dañada, reembolsos concurrentes, sustituciones de precio igual/mayor/menor. |
| CMS/DISC | Editar borrador sin afectar publicación; cambio de orden de temas; extracto opcional y enlaces correctos. |
| SEO | Inventario y redirecciones reales; resolución de rutas, noindex staging, sitemap canónico; monitorización tras migración. |
| CRM/MAIL | Baja impide envíos; destinatario duplicado no provoca duplicación; compra no crea lista profesional. |
| NFR-ARCH-001 a 011 | Sin dependencias prohibidas, casos de uso aislables, contratos de adaptadores, ADR y revisión de SOLID. |

## 9. Decisiones y límites pendientes

| ID | Asunto | Impacto |
|---|---|---|
| MD-01 | Titular legal y proveedor de pago/correo | Bloquea producción comercial, no diseño/sandbox. |
| MD-02 | Condiciones de envío y devoluciones: plazos, territorios, tarifas, impuestos, ida/retorno | Configuración versionada/políticas y totales definitivos. |
| MD-03 | Qué es error inmediato para anulación y quién autoriza | Definir ventana/criterio y permisos auditables antes de habilitar SaleVoid. |
| MD-04 | Cobros adicionales, precio histórico o vigente, costes de cambios de talla y logística | Resolver Exchange, método de cobro y devolución en cadena. |
| MD-05 | Pago tardío y cierre de intento; proveedor elegido y mecanismo de reconciliación | Implementar confirmación, caducidad y compensaciones con garantías reales. |
| MD-06 | Duración/formatos de extractos, alojamiento, derechos y alcance reproductor | Validaciones de Media y TrackRevision. |
| MD-07 | Inventario SEO real y paths nuevos | Se levantará auditoría y mapa verificable antes de migrar; no se han inventado URLs. |
| MD-08 | Matriz de roles/permisos, caducidad de enlaces invitados, retención y datos personales | Resolver autorización y seguridad. |
| MD-09 | MVP y calendario real del máster | Niveles: núcleo comercial y CMS basic; CRM/mailing P1 en documentos anteriores aunque es valor importante; no confundir alcance total con primera entrega. |
| MD-10 | Diseño físico y servicios fiables: outbox, migraciones, restricciones SQL, almacenamiento y rendimiento | Elaborar tras validar modelo; no es un esquema ejecutable. |

### Ajustes de diseño introducidos en esta versión
1. Order y Sale siguen separados; Payment/Refund e inventario son comunes; los estados logístico y monetario se separan de forma estricta.
2. Balance transaccional + libro inmutable, reserva por pedido con líneas y claves idempotentes. Las reservas solo disminuyen disponibilidad.
3. Revisiones de CMS y discografía para impedir que editar un borrador altere contenido público.
4. Acceso temporal seguro para invitados; preferencias y exclusiones explícitas en mailing.
5. Se renuncia a modelar cada tabla como una clase. Los diagramas constituyen vistas lógicas, no garantizan la implementación de restricciones complejas. Las políticas no confirmadas siguen pendientes.
6. Los requisitos de SEO de la fase anterior forman parte del alcance, pero el inventario real se hará con datos de la web actual y Search Console.

## 10. Siguiente entregable

Validar este modelo lógico y decidir MD-03/04 (pueden refinarse sin bloquear todo el diseño). Después: ADR de límites y dependencias, modelo físico PostgreSQL/Prisma con restricciones y migraciones, diagrama C4 y contratos de API. Solo después de validar requisitos y pruebas de aceptación se iniciará la implementación por cortes verticales, empezando por catálogo e inventario y aplicando SOLID y Clean Architecture desde el primer caso de uso.
