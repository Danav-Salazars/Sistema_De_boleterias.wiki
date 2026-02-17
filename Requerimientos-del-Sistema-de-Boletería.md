
## 1. Requerimientos Funcionales

### RF1 – Crear Evento
Como usuario quiero crear un evento con la siguiente información:

- Nombre del evento
- Fecha
- Hora
- Lugar
- Patrocinador
- Número total de boletas
- Número de boletas por ubicación

Distribución de localidades:

- Zona A: 200 boletas
- Zona B: 100 boletas
- Zona C: 50 boletas

---

### RF2 – Comprar Boletas

Como usuario quiero comprar boletas para un evento, ingresando los siguientes datos:

- Nombre del evento
- Identificación de la zona
- Número de boletas
- Método de pago:
  - Tarjeta de crédito
  - Tarjeta débito
  - PSE

Restricciones:

- El usuario puede comprar boletas de diferentes zonas.
- El usuario puede comprar máximo 10 boletas por compra.
- Debe registrar:
  - Nombre del comprador
  - Identificación (cédula)

Regla de reserva:

- Las boletas se mantendrán reservadas durante 24 horas.
- Si no se realiza el pago en ese tiempo, las boletas quedarán nuevamente disponibles.
- Para el control del tiempo se utilizará un archivo de propiedades.

---

### RF3 – Reportar Pago de Boletas

Como usuario quiero reportar el pago de las boletas reservadas.

El sistema deberá:

- Solicitar número de identificación del comprador.
- Verificar si existe una reserva en el sistema.
- Solicitar número de comprobante de pago.
- Validar que el valor pagado coincida con el valor de las boletas.

Si el pago es correcto:

- Las boletas se registrarán como pagadas.
- Se asignarán al comprador.

---

### RF4 – Ver Compras Realizadas

Como usuario quiero ver el listado de las compras de boletas que he realizado y su estado.

La información mostrada debe incluir:

- Nombre del evento
- Número de boletas compradas
- Ubicaciones (Ejemplo: K11)
- Valor a pagar
- Estado:
  - Reservada
  - Pagada
  - Cancelada por no pago
- Fecha del evento

Orden:

- Las compras deben mostrarse ordenadas por fecha, desde la más reciente.

---

### RF5 – Ver Eventos Disponibles

Como usuario quiero ver la lista de los eventos disponibles.

La información debe incluir:

- Nombre del evento
- Fecha del evento
- Boletas disponibles por zona (localidad)

Desde esta pantalla el sistema debe permitir redirigir al proceso de reserva de boletas.

---

## 2. Reglas de Negocio

- No se pueden vender más boletas de las disponibles.
- Máximo 10 boletas por usuario en una compra.
- Las reservas vencen en 24 horas si no se reporta el pago.
- Las boletas canceladas por no pago vuelven a estar disponibles.
