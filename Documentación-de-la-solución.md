# Objetivos
Objetivo general

Integrar blockchain con un modelo de “pesos tokenizados” dentro de un core bancario simulado, para aproximarse al comportamiento de un banco real y permitir transacciones sencillas y rápidas, garantizando consistencia de saldos y trazabilidad; además, incorporar WhatsApp como canal para iniciar o facilitar transferencias desde una interfaz cercana al usuario.

Objetivos específicos

1. Construir el core bancario simulado para gestionar usuarios, cuentas, saldos y operaciones básicas.

2. Implementar el “peso tokenizado” con equivalencia 1:1 para habilitar transferencias entre usuarios.

3. Integrar el componente blockchain con el core bancario, asegurando que las transacciones queden registradas y se reflejen correctamente en saldos e historial.

4. Integrar WhatsApp como canal (vía su API) para que las transferencias se puedan ejecutar o gestionar desde ese medio.

5. Evaluar el prototipo mediante validaciones y métricas básicas de funcionamiento y desempeño.

6. Desarrollar la solución usando tecnologías definidas (p. ej., Ethereum, FastAPI y SQLAlchemy) junto con la API de WhatsApp para la integración.

# Casos de uso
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

# Planeador
<img width="621" height="341" alt="image" src="https://github.com/user-attachments/assets/69d8197e-0917-4d67-b3d4-e4edd3ab8b00" />

# Tecnologías 
