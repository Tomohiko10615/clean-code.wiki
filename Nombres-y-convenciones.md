## General

### Obligatoria (No se deben romper a menos que haya una razón muy importante)

1. **Constantes en MAYÚSCULAS**: Las constantes deben estar en mayúsculas separadas por guiones bajos. Ejemplo: `MAX_CONNECTIONS`, `DEFAULT_TIMEOUT`.
2. **Evitar nombres de variables de un solo carácter**: Excepto en bucles pequeños, evita usar nombres de variables como `i`, `j`, `k`. Usa nombres más descriptivos.

### Estricto (Se deben seguir en la mayoría de los casos y romper con mucha precaución)

1. **Evitar abreviaturas y siglas**: A menos que la abreviatura o sigla sea ampliamente conocida (como `URL`, `HTML`), evita usarlas para nombres de variables, métodos o clases.
2. **Nombres de métodos que indican acción**: Los nombres de métodos deben ser verbos que describan la acción que realizan. Ejemplo: `obtenerCliente`, `calcularFechaVencimiento`.
3. **Nombres de métodos para operaciones de base de datos**: Usar nombres estandarizados y descriptivos para métodos que realizan operaciones comunes en la base de datos. Ejemplo:
> * Obtener (SELECT): obtener[Entidad] (e.g., obtenerCliente) o obtener[Entidad]PorCondicion (e.g., obtenerClientePorId)
> * Crear (INSERT): crear[Entidad] (e.g., crearCliente)
> * Actualizar (UPDATE): actualizar[Entidad] (e.g., actualizarCliente)
> * Contar (COUNT para obtener la cantidad): contar[Entidad] (e.g., contarClientes) o contar[Entidad]PorCondicion (e.g., contarClientesPorEstado)
> * Validar (COUNT para validar si existe): validar[Entidad] (e.g., validarCliente)
> * Calcular (Valores calculados): calcular[Valor] (e.g., calcularFechaVencimiento)

### Guía (Se deben aplicar por defecto y romper cuando sea necesario)

1. **Uso de nombres plurales para colecciones**: Para variables que almacenan colecciones de elementos, es recomendable usar nombres en plural. Ejemplo: `customers`, `orders`.

### Flexible (Se recomienda su uso mayormente a criterio propio)

1. **Longitud de nombres**: No hay una longitud específica recomendada, pero se sugiere que los nombres sean lo suficientemente descriptivos sin ser demasiado largos.

## Java/Spring

### Obligatoria (No se deben romper a menos que haya una razón muy importante)

1. **Nombres de Clases en PascalCase**: Las clases deben nombrarse usando PascalCase, iniciando cada palabra con mayúscula. Ejemplo: `CustomerService`, `OrderRepository`.
2. **Nombres de Paquetes en minúsculas**: Los nombres de los paquetes deben estar en minúsculas y no deben contener guiones bajos. Ejemplo: `com.company.project`.
3. **Nombres de métodos en camelCase**: Los nombres de los métodos deben usar camelCase, comenzando con una letra minúscula. Ejemplo: `calculateTotal`, `findById`.
4. **Sufijo `Service` para clases de servicio**: Las clases que proporcionan lógica de negocio deben tener el sufijo `Service`. Ejemplo: `UserService`, `PaymentService`.
5. **Sufijo `Repository` para clases de persistencia**: Las clases que manejan la persistencia de datos deben tener el sufijo `Repository`. Ejemplo: `UserRepository`, `OrderRepository`.
6. **Nombres de variables de estado en contexto de Spring**: Al inyectar dependencias, prefiera nombres de variables que indiquen claramente su propósito. Ejemplo: `customerService`, `orderRepository`.

### Estricto (Se deben seguir en la mayoría de los casos y romper con mucha precaución)

1. **Prefijo `is` para métodos booleanos**: Los métodos que devuelven un valor booleano deben comenzar con `is`, `has` o `can`. Ejemplo: `isActive`, `hasChildren`.

### Guía (Se deben aplicar por defecto y romper cuando sea necesario)

1. **Uso de sufijos y prefijos adicionales**: En algunos casos, el uso de sufijos o prefijos adicionales puede ayudar a la claridad del código, como `DTO`, `VO`, `Helper`, etc. Ejemplo: `CustomerDTO`, `DateHelper`.

### Flexible (Se recomienda su uso mayormente a criterio propio)