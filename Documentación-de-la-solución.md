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