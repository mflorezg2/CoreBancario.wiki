# Descripción
Hoy en día, aunque las transferencias entre personas y los pagos digitales son comunes, muchos procesos aún dependen de intermediarios, horarios operativos, conciliaciones entre sistemas y validaciones que pueden introducir demoras, costos y complejidad. Además, cuando el dinero se mueve entre diferentes plataformas o canales (en su mayoría centralizados), la caída de alguno de estos servicios puede impedir la realización de transacciones.

En este contexto, surge la necesidad de explorar una plataforma en la que los usuarios puedan interactuar de manera directa, permitiendo transacciones ágiles y garantizando disponibilidad e integridad. Bajo esta perspectiva, una red descentralizada como blockchain resulta una alternativa interesante, ya que facilita estos objetivos y, además, ofrece ventajas adicionales mediante la implementación de smart contracts.

## Solución propuesta
La solución propuesta es desarrollar un prototipo de “pesos tokenizados”: representar saldos en pesos de forma digital (tokens) para que puedan transferirse rápidamente entre usuarios y, al mismo tiempo, registrar cada operación de manera confiable, trazable y auditable.

El prototipo busca que exista siempre una relación clara y verificable entre el “dinero digital” (los tokens) y el saldo registrado en el sistema bancario, evitando inconsistencias cuando el dinero pasa por diferentes plataformas o canales. Para validar que esto funcione, se plantea evaluar el comportamiento y la consistencia de estas transferencias en un entorno simulado cercano a un escenario real, midiendo aspectos como confirmación, historial y control de errores/duplicidades

# Alternativa Bre-B
Esta alternativa es ampliamente utilizada hoy en día, ya que permite el envío de dinero entre diferentes entidades bancarias, ayudando a reducir demoras, costos, problemas de interoperabilidad y complejidad operativa. En general, es una solución efectiva; sin embargo, su principal limitación es que se basa en una red centralizada, por lo que depende de una infraestructura y un operador central para su funcionamiento, además de tener un límite diario dado por el banco de la republica por 11.552.000.

# Beneficios de una red descentralizada frente a una centralizada
* Disponibilidad: Al ser un servicio descentralizado, no depende de un servidor central. Esto reduce el riesgo de quedar fuera de servicio por causas como ataques DoS/DDoS, caída de la base de datos, fallos del proveedor o problemas de infraestructura. En un contexto bancario esto es especialmente importante, ya que una indisponibilidad puede afectar operaciones críticas y generar pérdidas económicas significativas.

* Seguridad: Un sistema centralizado concentra la información en un solo punto, lo que facilita el trabajo de atacantes internos o externos para acceder a datos valiosos. En contraste, en una red descentralizada la información se encuentra distribuida, lo que reduce el impacto de comprometer un único componente y dificulta el acceso no autorizado a toda la información.

* Escalabilidad horizontal: En un sistema descentralizado, la incorporación de nuevos nodos o participantes puede contribuir a aumentar la capacidad total del sistema, permitiendo escalar de forma horizontal al añadir más recursos (cómputo, almacenamiento o ancho de banda).

* Tolerancia a fallos: En un sistema centralizado, si falla el componente principal, el servicio puede caerse por completo. En cambio, un sistema descentralizado puede seguir funcionando incluso si fallan múltiples nodos o componentes, siempre que exista redundancia suficiente y mecanismos de recuperación adecuados.

# Caso típico
Laura Martínez es una usuaria de banca digital que maneja sus finanzas personales desde el celular. Su prioridad es enviar y recibir dinero rápidamente, con confirmación inmediata y un comprobante claro (referencia e historial). Un día, Laura debía pagar sus recibos y tenía plazo hasta el 21 de enero; sin embargo, ese día el banco donde tenía su dinero se cayó y no pudo realizar el pago de sus servicios. Como consecuencia, le tocó pagar una multa bastante grande.

##Caso de uso
####  "Clientes"
Andres tiene una puesto en la universidad donde vende galletas, él por lo general cuando vende u agalleta solo recibe dinero mediante transferencias, ya que dice que le han estafado varias veces con dinero falso.

Maria está interesada en comprar una galleta, por lo que le va a enviar dinero a andrés mediante

<img width="1455" height="573" alt="image" src="https://github.com/user-attachments/assets/2b3ccf4d-ecf7-45ac-851f-ab8f92462a41" />

# Requerimientos
1. El sistema debe permitir al cliente iniciar una transferencia por WhatsApp indicando destinatario y monto en COP.

2. El sistema debe validar la existencia del usuario remitente y destinatario antes de procesar la transferencia.

3. El sistema debe validar saldo suficiente antes de autorizar la transferencia.

4. El sistema debe rechazar la transacción cuando el monto supere el saldo disponible e informar la causa al usuario.

5. El sistema debe registrar la transacción en la blockchain con un identificador único (hash/ID) y marca de tiempo.

6. El sistema debe confirmar en el core que la transacción fue registrada/confirmada en blockchain consultando su estado.

7. El sistema debe actualizar el saldo del usuario en el core bancario tras una transferencia exitosa.

8. El sistema debe generar un comprobante con referencia única, monto, fecha/hora, origen, destino y estado.

9. El sistema debe permitir al usuario ver el comprobante desde WhatsApp usando la referencia o desde el historial.

10. El sistema debe permitir al usuario consultar el historial de transacciones (filtrable por fecha/estado).

11. El sistema debe notificar al remitente y al destinatario el resultado de la transferencia (éxito/fallo/en proceso).

12. El sistema debe permitir consultar el estado de una transacción por su referencia (pendiente/confirmada/fallida).

13. El sistema debe evitar el doble gasto, impidiendo que un mismo saldo/token se use en dos transacciones simultáneas.



