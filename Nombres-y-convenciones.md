## General

### Obligatoria (No se deben romper a menos que haya una razón muy importante)

1. **Constantes en MAYÚSCULAS**: Las constantes deben estar en mayúsculas separadas por guiones bajos. Ejemplo: `MAX_CONNECTIONS`, `DEFAULT_TIMEOUT`.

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
4. **Evitar nombres de variables de un solo carácter**: Excepto en bucles pequeños, evita usar nombres de variables como `i`, `j`, `k`. Usa nombres más descriptivos.

### Guía (Se deben aplicar por defecto y romper cuando sea necesario)

1. **Uso de nombres plurales para colecciones**: Para variables que almacenan colecciones de elementos, es recomendable usar nombres en plural. Ejemplo: `clientes`, `ordenes`.
2. **Longitud de nombres**: Usar nombres lo suficientemente descriptivos sin ser demasiado largos.

### Flexible (Se recomienda su uso mayormente a criterio propio)

1. **Nombres de variables, métodos y clases**: Para términos técnicos usar inglés, para términos de negocio y nombres que sean específicos del contexto de la empresa o del dominio usar el español (o el idioma que aplique).

## Java/Spring

### Obligatoria (No se deben romper a menos que haya una razón muy importante)

1. **Nombres de Clases en PascalCase**: Las clases deben nombrarse usando PascalCase, iniciando cada palabra con mayúscula. Ejemplo: `ClienteService`, `OrdenRepository`.
2. **Nombres de Paquetes en minúsculas**: Los nombres de los paquetes deben estar en minúsculas y no deben contener guiones bajos. Ejemplo: `com.enel.project`.
3. **Nombres de métodos en camelCase**: Los nombres de los métodos deben usar camelCase, comenzando con una letra minúscula. Ejemplo: `calcularTotal`, `obtenerOrdenes`.
4. **Sufijo `Service` para clases de servicio**: Las clases que proporcionan lógica de negocio deben tener el sufijo `Service`. Ejemplo: `UsuarioService`, `OrdenService`.
5. **Sufijo `Repository` para clases de persistencia**: Las clases que manejan la persistencia de datos deben tener el sufijo `Repository`. Ejemplo: `UsuarioRepository`, `OrdenRepository`.
6. **Sufijo DTO para clases de transferencia de datos**: Las interfaces que se usan para almacenar los resultados de consultas a la base de datos deben tener el sufijo DTO. Ejemplo: UsuarioDTO, OrdenDTO.
7. **Nombres de clases de entidad en Singular**: Las clases que representan entidades deben tener nombres en singular. Ejemplo: Cliente, Orden.
8. **Nombres de variables de estado en contexto de Spring**: Al inyectar dependencias, usar nombres de variables que indiquen claramente su propósito. Ejemplo: `clienteService`, `ordenRepository`.
9. **Packages para entidades que almacenan datos**: Las entidades que almacenan datos deben ubicarse en el package apropiado:
> * model: Usa este paquete para clases que representan objetos de dominio o lógica de negocio que no están directamente vinculadas a la base de datos ni a la transferencia de datos.
> * entity: Usa este paquete para clases que se mapean a tablas de una base de datos y están asociadas con la persistencia de datos.
> * dto: Usa este paquete para interfaces que se utilizan para transferir datos entre capas de la aplicación (e.g., almacenar los resultados de una consulta).
10. **No usar prefijos de tipo**: En Java, no es necesario ni recomendado usar prefijos que indiquen el tipo de la variable (como "str" para String o "int" para integer). Java es un lenguaje fuertemente tipado y orientado a objetos. No necesita prefijos de tipo como en C.
> **Incorrecto:**
> int iCount = 0;
> String strName = "Juan";
> boolean bIsActive = true;
> **Correcto:**
> int count = 0;
> String name = "Juan";
> boolean isActive = true;

### Estricto (Se deben seguir en la mayoría de los casos y romper con mucha precaución)

### Guía (Se deben aplicar por defecto y romper cuando sea necesario)

### Flexible (Se recomienda su uso mayormente a criterio propio)