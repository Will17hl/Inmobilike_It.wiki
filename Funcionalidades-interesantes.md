<a name="funcionalidades"></a>
## Funcionalidades Interesantes

1. **Buscador y Filtrado de Catálogo Dinámico**
   * **Descripción:** Permite a los usuarios buscar inmuebles aplicando filtros cruzados (por operación, ciudad, barrio, precio mínimo y máximo).
   * **Archivo Implementado:** `apps/properties/views.py`
   * **Línea de Inicio:** `93` (`def catalog(request):`)

2. **Integración del Flow de Pagos/Reservas con Stripe**
   * **Descripción:** Conecta al usurario con la pasarela de pagos de Stripe para reservar una propiedad calculando el precio dinámicamente y redirigiendo hacia un link de cobro enlazado con la base de datos de transacciones.
   * **Archivo Implementado:** `apps/properties/views.py`
   * **Línea de Inicio:** `348` (`def create_checkout_session(request, pk: int):`)

3. **Webhooks de Pagos en Segundo Plano**
   * **Descripción:** Un endpoint que recibe las notificaciones automáticas y seguras desde el servidor de Stripe cuando un pago finaliza (ya sea aprobado o expirado), permitiendo actualizar el estado en el sistema sin intervención del usuario.
   * **Archivo Implementado:** `apps/properties/views.py`
   * **Línea de Inicio:** `461` (`def stripe_webhook(request):`)

4. **Sistema interno de Contacto (Chat P2P)**
   * **Descripción:** Inicializa un canal de comunicación directo entre un interesado y un asesor de forma aislada para cada propiedad, creando la primera interacción y enviando un saludo automático pre-programado.
   * **Archivo Implementado:** `apps/properties/views.py`
   * **Línea de Inicio:** `326` (`def contact_advisor(request, pk):`)