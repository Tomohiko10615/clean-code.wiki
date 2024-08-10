## General

### 1. Obligatoria (No se deben romper a menos que haya una razón muy importante)

- **Constantes en MAYÚSCULAS**: Las constantes deben estar en mayúsculas separadas por guiones bajos. Ejemplo: `MAX_CONNECTIONS`, `DEFAULT_TIMEOUT`.
- **Evitar nombres de variables de un solo carácter**: Excepto en bucles pequeños, evita usar nombres de variables como `i`, `j`, `k`. Usa nombres más descriptivos.
- **No usar palabras reservadas como identificadores**: Evitar utilizar palabras reservadas del lenguaje como nombres de variables, métodos o clases.

### 2. Estricto (Se deben seguir en la mayoría de los casos y romper con mucha precaución)

- **Evitar abreviaturas y siglas**: A menos que la abreviatura o sigla sea ampliamente conocida (como `URL`, `HTML`), evita usarlas para nombres de variables, métodos o clases.
- **Nombres de métodos que indican acción**: Los nombres de métodos deben ser verbos que describan la acción que realizan. Ejemplo: `saveCustomer`, `calculateDiscount`.

### 3. Guía (Se deben aplicar por defecto y romper cuando sea necesario)

- **Evitar nombres redundantes**: No repetir información en el nombre de la clase o variable. Por ejemplo, si la clase está en un paquete `order`, evita nombrar la clase `OrderManager`, ya que es redundante.

### 4. Flexible (Se recomienda su uso mayormente a criterio propio)

- **Uso de nombres plurales para colecciones**: Para variables que almacenan colecciones de elementos, es recomendable usar nombres en plural. Ejemplo: `customers`, `orders`.
- **Longitud de nombres**: No hay una longitud específica recomendada, pero se sugiere que los nombres sean lo suficientemente descriptivos sin ser demasiado largos.

## Java/Spring

### 1. Obligatoria (No se deben romper a menos que haya una razón muy importante)

- **Nombres de Clases en PascalCase**: Las clases deben nombrarse usando PascalCase, iniciando cada palabra con mayúscula. Ejemplo: `CustomerService`, `OrderRepository`.
- **Nombres de Paquetes en minúsculas**: Los nombres de los paquetes deben estar en minúsculas y no deben contener guiones bajos. Ejemplo: `com.company.project`.

### 2. Estricto (Se deben seguir en la mayoría de los casos y romper con mucha precaución)

- **Nombres de métodos en camelCase**: Los nombres de los métodos deben usar camelCase, comenzando con una letra minúscula. Ejemplo: `calculateTotal`, `findById`.
- **Prefijo `is` para métodos booleanos**: Los métodos que devuelven un valor booleano deben comenzar con `is`, `has` o `can`. Ejemplo: `isActive`, `hasChildren`.
- **Prefijo `get` y `set` en JavaBeans**: Los métodos de acceso (getters) y modificación (setters) deben comenzar con `get` y `set` respectivamente. Ejemplo: `getName`, `setName`.

### 3. Guía (Se deben aplicar por defecto y romper cuando sea necesario)

- **Sufijo `Service` para clases de servicio**: Las clases que proporcionan lógica de negocio deben tener el sufijo `Service`. Ejemplo: `UserService`, `PaymentService`.
- **Sufijo `Repository` para clases de persistencia**: Las clases que manejan la persistencia de datos deben tener el sufijo `Repository`. Ejemplo: `UserRepository`, `OrderRepository`.
- **Nombres de variables de estado en contexto de Spring**: Al inyectar dependencias, prefiera nombres de variables que indiquen claramente su propósito. Ejemplo: `customerService`, `orderRepository`.

### 4. Flexible (Se recomienda su uso mayormente a criterio propio)

- **Uso de sufijos y prefijos adicionales**: En algunos casos, el uso de sufijos o prefijos adicionales puede ayudar a la claridad del código, como `DTO`, `VO`, `Helper`, etc. Ejemplo: `CustomerDTO`, `DateHelper`.