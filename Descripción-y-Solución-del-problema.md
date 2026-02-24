# Descripción
Hoy en día, aunque las transferencias entre personas y los pagos digitales son comunes, muchos procesos aún dependen de intermediarios, horarios operativos, conciliaciones entre sistemas y validaciones que pueden introducir demoras, costos y complejidad. Además, cuando el dinero se mueve entre diferentes plataformas o canales (en su mayoría centralizados), la caída de alguno de estos servicios puede impedir la realización de transacciones.

En este contexto, surge la necesidad de explorar una plataforma en la que los usuarios puedan interactuar de manera directa, permitiendo transacciones ágiles y garantizando disponibilidad e integridad. Bajo esta perspectiva, una red descentralizada como blockchain resulta una alternativa interesante, ya que facilita estos objetivos y, además, ofrece ventajas adicionales mediante la implementación de smart contracts.

# Alternativa Bre-B
Esta alternativa es ampliamente utilizada hoy en día, ya que permite el envío de dinero entre diferentes entidades bancarias, ayudando a reducir demoras, costos, problemas de interoperabilidad y complejidad operativa. En general, es una solución efectiva; sin embargo, su principal limitación es que se basa en una red centralizada, por lo que depende de una infraestructura y un operador central para su funcionamiento.

# Beneficios de una red descentralizada frente a una centralizada
* Disponibilidad: Al ser un servicio descentralizado, no depende de un servidor central. Esto reduce el riesgo de quedar fuera de servicio por causas como ataques DoS/DDoS, caída de la base de datos, fallos del proveedor o problemas de infraestructura. En un contexto bancario esto es especialmente importante, ya que una indisponibilidad puede afectar operaciones críticas y generar pérdidas económicas significativas.

* Seguridad: Un sistema centralizado concentra la información en un solo punto, lo que facilita el trabajo de atacantes internos o externos para acceder a datos valiosos. En contraste, en una red descentralizada la información se encuentra distribuida, lo que reduce el impacto de comprometer un único componente y dificulta el acceso no autorizado a toda la información.

* Escalabilidad horizontal: En un sistema descentralizado, la incorporación de nuevos nodos o participantes puede contribuir a aumentar la capacidad total del sistema, permitiendo escalar de forma horizontal al añadir más recursos (cómputo, almacenamiento o ancho de banda).

* Tolerancia a fallos: En un sistema centralizado, si falla el componente principal, el servicio puede caerse por completo. En cambio, un sistema descentralizado puede seguir funcionando incluso si fallan múltiples nodos o componentes, siempre que exista redundancia suficiente y mecanismos de recuperación adecuados.


## Clientes
### Personas naturales
Laura Martínez es una usuaria de banca digital que maneja sus finanzas personales desde el celular y usa WhatsApp como canal principal para comunicarse. Su prioridad es enviar y recibir dinero rápido, con confirmación inmediata y un comprobante claro (referencia e historial) que le dé tranquilidad y le permita verificar qué pasó si surge un problema. Le frustran las demoras, la falta de claridad del estado de la transacción y no saber si el dinero realmente llegó o cuándo se reflejará en su saldo.

### Empresas
Andrés Pérez es dueño o administrador de un pequeño negocio que recibe pagos frecuentes y necesita validar cada cobro en segundos para evitar discusiones en caja. Busca pagos instantáneos con confirmación verificable, trazabilidad por transacción y un historial que le facilite la conciliación diaria y el control de ingresos. Sus mayores dolores son la incertidumbre sobre si el pago quedó confirmado en el momento de la venta, las conciliaciones manuales entre canales y la falta de registros sólidos para responder a reclamos o auditorías internas.

## Oportunidad de la implementación del Blockchain
La oportunidad de implementar blockchain en este problema es usarlo como una capa de registro compartido para los “pesos tokenizados”, de modo que cada emisión, transferencia y redención quede trazada, auditable e inmutable. Esto ayuda a mantener consistencia entre canales y plataformas, reduciendo errores, duplicidades y la necesidad de conciliaciones manuales.

Para Laura, blockchain aporta confirmación rápida y un comprobante verificable (referencia e historial claro) que disminuye la incertidumbre sobre si el dinero llegó. Para Andrés, permite validar pagos en segundos en caja con trazabilidad por transacción y facilita la conciliación diaria, dando más control y soporte ante reclamos o auditorías.

## Solución propuesta
La solución propuesta es desarrollar un prototipo de “pesos tokenizados”: representar saldos en pesos de forma digital (tokens) para que puedan transferirse rápidamente entre usuarios y, al mismo tiempo, registrar cada operación de manera confiable, trazable y auditable.

El prototipo busca que exista siempre una relación clara y verificable entre el “dinero digital” (los tokens) y el saldo registrado en el sistema bancario, evitando inconsistencias cuando el dinero pasa por diferentes plataformas o canales. Para validar que esto funcione, se plantea evaluar el comportamiento y la consistencia de estas transferencias en un entorno simulado cercano a un escenario real, midiendo aspectos como confirmación, historial y control de errores/duplicidades