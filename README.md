Comunicación Basada en Eventos en la Aplicación Veterinaria

Resumen

Este patrón permite que los componentes del sistema se mantengan independientes, mejorando la flexibilidad y la capacidad de extensión.
1 Implementación en la Aplicación Veterinaria
 Definición del Evento
Se define la clase ClienteEventos, que extiende ApplicationEvent de Spring Framework:
public class ClienteEventos extends ApplicationEvent {
    private final ClienteResponseDto cliente;
    private final LocalDateTime fechaCreacion;

    public ClienteEventos(Object source, ClienteResponseDto responseDto) {
        super(source);
        this.cliente = responseDto;
        this.fechaCreacion = LocalDateTime.now();
    }

    public ClienteDto getCliente() { return cliente; }
    public LocalDateTime getFechaCreacion() { return fechaCreacion; }
}
- Propósito: Encapsula la información del cliente recién creado y la fecha de creación.
- Desacoplamiento: No requiere que el emisor conozca quién manejará el evento.
1.1 Publicación del Evento
Cuando un cliente se crea en el servicio de aplicación:

ClienteResponseDto responseDto = convertirAResponseDto(cliente);
ClienteEventos evento = new ClienteEventos(this, responseDto);
eventPublisher.publishEvent(evento);
- Se guarda el cliente en la base de datos.
- Se crea un objeto ClienteEventos.
- Se publica el evento mediante ApplicationEventPublisher.
- 
2.3 Manejo del Evento (Listener)
El componente HandlerEventos recibe el evento y actualiza estadísticas:
@Component
public class HandlerEventos {

    private long contadorClientes = 0;
    private LocalDateTime ultimaFechaCreacion;

    @EventListener
    public void onClienteCreado(ClienteEventos evento) {
        contadorClientes++;
        ultimaFechaCreacion = evento.getFechaCreacion();
        System.out.println("🐾 Cliente creado: " + evento.getCliente().getNombre() + " a las " + ultimaFechaCreacion);
    }

    public long getContadorClientes() { return contadorClientes; }
    public LocalDateTime getUltimaFechaCreacion() { return ultimaFechaCreacion; }

}
- @EventListener asegura que el método se ejecute automáticamente cuando se publique un ClienteEventos.
- Se actualizan estadísticas sin modificar la lógica del servicio que crea clientes.
2.4 Exposición de Estadísticas
Se utiliza un DTO (EventoDto) para comunicar información de eventos a otras capas del sistema:
@Data
public class EventoDto {
    private Long totalClientes;
    private LocalDateTime fechaCreacion;

    public EventoDto(long totalClientes, LocalDateTime fechaCreacion) {
        this.totalClientes = totalClientes;
        this.fechaCreacion = fechaCreacion;
    }
}
- Permite que la capa de presentación consulte el total de clientes y la fecha del último registro.
3. Flujo de Comunicación Basada en Eventos
1. El servicio crea un cliente en la base de datos.
2. Se dispara el evento ClienteEventos.
3. El HandlerEventos recibe el evento y actualiza estadísticas.
4. Las estadísticas actualizadas pueden ser consultadas por otros componentes mediante EventoDto.
4. Ventajas
- Desacoplamiento: Los componentes emisores y receptores no dependen entre sí.
- Extensibilidad: Se pueden agregar nuevos listeners sin modificar el código existente.
- Mantenibilidad: La lógica se separa claramente en emisores y receptores.
5. Conclusión
La implementación de comunicación basada en eventos en la aplicación veterinaria permite manejar la creación de clientes y estadísticas asociadas de manera eficiente, modular y escalable, facilitando la extensión futura del sistema con nuevas funcionalidades.

