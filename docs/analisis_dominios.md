# Análisis de Dominios Funcionales del Modelo

## Dominios identificados en el archivo modelo_postgresql.sql

El modelo está organizado por comentarios claros que separan los dominios funcionales:

1. **Geografía y Datos de Referencia**
Tablas: time_zone, continent, country, state_province, city, district, address, currency.

2. **Aerolínea**
Tabla: airline.

3. **Identidad**
Tablas: person_type, document_type, contact_type, person, person_document, person_contact.

4. **Seguridad**
Tablas: user_status, security_role, security_permission, user_account, user_role, role_permission.

5. **Clientes y Fidelización**
Tablas: customer_category, benefit_type, loyalty_program, loyalty_tier, customer, loyalty_account, loyalty_account_tier, miles_transaction, customer_benefit.

6. **Aeropuerto**
Tablas: airport, terminal, boarding_gate, runway, airport_regulation.

7. **Aeronaves**
Tablas: aircraft_manufacturer, aircraft_model, cabin_class, aircraft, aircraft_cabin, aircraft_seat, maintenance_provider, maintenance_type, maintenance_event.

8. **Operaciones de Vuelo**
Tablas: flight_status, delay_reason_type, flight, flight_segment, flight_delay.

9. **Ventas, Reservas y Tiquetes**
Tablas: reservation_status, sale_channel, fare_class, fare, ticket_status, reservation, reservation_passenger, sale, ticket, ticket_segment, seat_assignment, baggage.

10. **Abordaje**
Tablas: boarding_group, check_in_status, check_in, boarding_pass, boarding_validation.

11. **Pagos**
Tablas: payment_status, payment_method, payment, payment_transaction, refund.

12. **Facturación**
Tablas: tax, exchange_rate, invoice_status, invoice, invoice_line.

**Relaciones más relevantes entre dominios:**
- Geografía -> Aeropuerto, Aerolínea y Mantenimiento.
- Identidad -> Cliente, Pasajero y Usuario.
- Seguridad -> Todo el sistema (roles y permisos).
- Fidelización <-> Cliente y Operaciones de Vuelo.
- Aeropuerto + Aeronaves + Operaciones de Vuelo -> Ventas y Abordaje.
- Ventas -> Pagos y Facturación.

Este análisis respeta la separación lógica ya existente en el modelo entregado.