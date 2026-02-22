# Descripción del problema
Hoy en día, aunque las transferencias entre personas y pagos digitales son comunes, muchos procesos siguen dependiendo de intermediarios, horarios operativos, conciliaciones entre sistemas y validaciones que pueden introducir demoras, costos y complejidad. Además, cuando el dinero se mueve entre diferentes plataformas o canales, se vuelve necesario asegurar que los saldos y registros se mantengan consistentes, trazables y auditables para evitar errores, duplicidades o inconsistencias.
En este contexto, surge la necesidad de explorar un modelo en el que los saldos en pesos puedan representarse digitalmente y transferirse de forma ágil entre usuarios, manteniendo siempre una relación clara y verificable entre el “dinero digital” y el saldo registrado en el sistema bancario. Por ello, este proyecto propone desarrollar un prototipo de “pesos tokenizados” que permita realizar transferencias rápidas y registrar de manera confiable cada operación, evaluando su comportamiento y consistencia en un entorno simulado cercano a un escenario real.

## Clientes
### Personas naturales
Laura Martínez es una usuaria de banca digital que maneja sus finanzas personales desde el celular y usa WhatsApp como canal principal para comunicarse. Su prioridad es enviar y recibir dinero rápido, con confirmación inmediata y un comprobante claro (referencia e historial) que le dé tranquilidad y le permita verificar qué pasó si surge un problema. Le frustran las demoras, la falta de claridad del estado de la transacción y no saber si el dinero realmente llegó o cuándo se reflejará en su saldo.

### Empresas
Andrés Pérez es dueño o administrador de un pequeño negocio que recibe pagos frecuentes y necesita validar cada cobro en segundos para evitar discusiones en caja. Busca pagos instantáneos con confirmación verificable, trazabilidad por transacción y un historial que le facilite la conciliación diaria y el control de ingresos. Sus mayores dolores son la incertidumbre sobre si el pago quedó confirmado en el momento de la venta, las conciliaciones manuales entre canales y la falta de registros sólidos para responder a reclamos o auditorías internas.

## Oportunidad de la mimplementación del Blockchain
La oportunidad de implementar blockchain en este problema es usarlo como una capa de registro compartido para los “pesos tokenizados”, de modo que cada emisión, transferencia y redención quede trazada, auditable e inmutable. Esto ayuda a mantener consistencia entre canales y plataformas, reduciendo errores, duplicidades y la necesidad de conciliaciones manuales.

Para Laura, blockchain aporta confirmación rápida y un comprobante verificable (referencia e historial claro) que disminuye la incertidumbre sobre si el dinero llegó. Para Andrés, permite validar pagos en segundos en caja con trazabilidad por transacción y facilita la conciliación diaria, dando más control y soporte ante reclamos o auditorías.

## Solución propuesta
La solución propuesta es desarrollar un prototipo de “pesos tokenizados”: representar saldos en pesos de forma digital (tokens) para que puedan transferirse rápidamente entre usuarios y, al mismo tiempo, registrar cada operación de manera confiable, trazable y auditable.

El prototipo busca que exista siempre una relación clara y verificable entre el “dinero digital” (los tokens) y el saldo registrado en el sistema bancario, evitando inconsistencias cuando el dinero pasa por diferentes plataformas o canales. Para validar que esto funcione, se plantea evaluar el comportamiento y la consistencia de estas transferencias en un entorno simulado cercano a un escenario real, midiendo aspectos como confirmación, historial y control de errores/duplicidades