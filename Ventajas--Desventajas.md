# Ventajas

1. **Escalabilidad:** Los sistemas reactivos mantienen tiempos de respuesta estables bajo cargas variables. Se escalan replicando componentes en paralelo.

2. **Resiliencia a fallos:** El aislamiento, delegación y replicación de componentes permiten que los fallos se contengan.

3. **Flexibilidad y desacoplamiento:** El patrón Observer desacopla componentes permitiendo cambios y evolución independiente.

4. **Asincronía y no bloqueo:** La comunicación asíncrona mediante mensajes no bloqueantes aumenta la eficiencia y evita indisponibilidades.

# Desventajas

1. **Complejidad de desarrollo mayor:** Debido a la naturaleza asíncrona y los conceptos necesarios.

2. **Sobrecarga en la gestión:** De callbacks, hilos, errores, etc.

3. **Testing y debugging más complejos.**
