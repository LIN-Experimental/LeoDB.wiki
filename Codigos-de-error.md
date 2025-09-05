# 📖 Códigos de error en LeoDB

Los errores en LeoDB están clasificados en dos grandes grupos:

### Errores del motor (100–199)

### Errores de documento y mapeo (200–299)

Cada error tiene un código numérico, un nombre constante y una descripción de la causa y posible solución.

## ⚙️ Errores del motor (100–199)

### 101 – FILE_NOT_FOUND
Archivo de base de datos no encontrado.
Causa: Ruta inválida o archivo inexistente.
Solución: Verificar la ruta o crear la base de datos.

### 102 – DATABASE_SHUTDOWN
Motor fue apagado.
Causa: Se intenta operar después de cerrar/disponer el engine.
Solución: Reabrir el engine.

### 103 – INVALID_DATABASE
Archivo de base de datos inválido o corrupto.
Causa: Archivo dañado o no corresponde a LeoDB.
Solución: Verificar integridad o restaurar backup.

### 105 – FILE_SIZE_EXCEEDED
Tamaño de archivo excedido.
Causa: El archivo superó el límite configurado.
Solución: Aumentar límite o reducir datos.

### 106 – COLLECTION_LIMIT_EXCEEDED
Número máximo de colecciones alcanzado.
Causa: Se intentó crear más colecciones de las permitidas.
Solución: Consolidar colecciones o ajustar configuración.

### 108 – INDEX_DROP_ID
No se puede eliminar índice primario _id.
Causa: Intento de DROP INDEX en _id.
Solución: _id es obligatorio, no se puede eliminar.

### 110 – INDEX_DUPLICATE_KEY
Clave duplicada en índice único.
Causa: Inserción o actualización con valores repetidos.
Solución: Validar datos o quitar restricción UNIQUE.

### 111 – INVALID_INDEX_KEY
Campo inválido como índice.
Causa: Campo no indexable (ej. array complejo).
Solución: Asegurar campo escalar/indexable.

### 112 – INDEX_NOT_FOUND
Índice no existe.
Causa: Se intenta usar/eliminar un índice inexistente.
Solución: Crear índice o corregir nombre.

### 113 – INVALID_DBREF
Referencia DBRef inválida.
Causa: $id o $ref mal formados.
Solución: Revisar formato de referencias.

### 120 – LOCK_TIMEOUT
Tiempo de espera de lock superado.
Causa: Contención alta en escrituras.
Solución: Revisar concurrencia o aumentar tiempo de lock.

### 121 – INVALID_COMMAND
Comando inválido.
Causa: Sintaxis SQL/engine incorrecta.
Solución: Corregir comando.

### 122 – ALREADY_EXISTS_COLLECTION_NAME
Colección ya existe.
Causa: CREATE COLLECTION duplicado.
Solución: Usar otro nombre o eliminar antes.

### 124 – ALREADY_OPEN_DATAFILE
Archivo ya abierto.
Causa: BD abierta en modo exclusivo en otra instancia.
Solución: Cerrar instancias previas o usar SharedEngine.

### 126 – INVALID_TRANSACTION_STATE
Estado de transacción inválido.
Causa: Commit/Rollback sin BeginTrans.
Solución: Encapsular operaciones en transacción válida.

### 128 – INDEX_NAME_LIMIT_EXCEEDED
Nombre de índice demasiado largo.
Causa: Longitud supera límite interno.
Solución: Usar nombres cortos.

### 129 – INVALID_INDEX_NAME
Nombre de índice inválido.
Causa: Caracteres no permitidos.
Solución: Ajustar nombre.

### 130 – INVALID_COLLECTION_NAME
Nombre de colección inválido.
Causa: Vacío o con caracteres prohibidos.
Solución: Usar nombres válidos (letras, números, _).

### 131 – TEMP_ENGINE_ALREADY_DEFINED
Engine temporal ya definido.
Causa: Intento de iniciar otro motor temporal.
Solución: Reutilizar o cerrar el existente.

### 132 – INVALID_EXPRESSION_TYPE
Tipo de expresión inválido.
Causa: Expresión BSON no soportada.
Solución: Revisar expresión.

### 133 – COLLECTION_NOT_FOUND
Colección no encontrada.
Causa: SELECT/UPDATE/DELETE sobre colección inexistente.
Solución: Crear colección o corregir nombre.

### 134 – COLLECTION_ALREADY_EXIST
Colección ya existe.
Causa: Intento duplicado.
Solución: Usar otro nombre.

### 135 – INDEX_ALREADY_EXIST
Índice ya existe.
Causa: Índice duplicado.
Solución: Revisar antes de crear.

### 136 – INVALID_UPDATE_FIELD
Campo inválido en UPDATE.
Causa: Modificación de campos protegidos (ej. _id).
Solución: Actualizar solo campos permitidos.

### 137 – ENGINE_DISPOSED
Engine ya fue liberado.
Causa: Uso después de Dispose().
Solución: Crear nueva instancia.

## 📄 Errores de documento y mapeo (200–299)

### 200 – INVALID_FORMAT
Formato inválido.
Causa: BSON/JSON mal formado.
Solución: Revisar documento.

### 201 – DOCUMENT_MAX_DEPTH
Profundidad máxima excedida.
Causa: Documento anidado demasiado.
Solución: Simplificar estructura.

### 202 – INVALID_CTOR
Constructor inválido.
Causa: No se puede instanciar el objeto destino.
Solución: Proveer constructor público sin parámetros.

### 203 – UNEXPECTED_TOKEN
Token inesperado en parser.
Causa: Error de sintaxis.
Solución: Revisar la query.

### 204 – INVALID_DATA_TYPE
Tipo de dato inválido.
Causa: Asignación incompatible.
Solución: Revisar conversión de tipos.

### 206 – PROPERTY_NOT_MAPPED
Propiedad no mapeada.
Causa: Propiedad ignorada por el mapper.
Solución: Configurar mapeo adecuado.

### 207 – INVALID_TYPED_NAME
Nombre tipado inválido.
Causa: Identificador inválido.
Solución: Ajustar nombre.

### 209 – PROPERTY_READ_WRITE
Propiedad no es de lectura/escritura.
Causa: Solo getter o setter.
Solución: Usar propiedades completas.

### 210 – INITIALSIZE_CRYPTO_NOT_SUPPORTED
Tamaño inicial no soportado con cifrado.
Causa: Configuración inválida.
Solución: Usar valores soportados.

### 211 – INVALID_INITIALSIZE
Tamaño inicial inválido.
Causa: Parámetro fuera de rango.
Solución: Ajustar configuración.

### 212 – INVALID_NULL_CHAR_STRING
Cadena contiene carácter nulo \0.
Causa: Texto inválido en documento.
Solución: Limpiar datos.

### 213 – INVALID_FREE_SPACE_PAGE
Página de espacio libre inválida.
Causa: Estructura interna dañada.
Solución: Reconstruir base de datos.

### 214 – DATA_TYPE_NOT_ASSIGNABLE
Tipo no asignable.
Causa: Incompatibilidad en mapeo.
Solución: Ajustar tipos de destino.

### 215 – AVOID_USE_OF_PROCESS
Restricción de seguridad.
Causa: Uso de procesos externos no permitido.
Solución: Evitar dependencias externas.

### 216 – NOT_ENCRYPTED
Archivo no encriptado.
Causa: Se abrió un archivo plano como encriptado.
Solución: Usar archivo correcto.

### 217 – INVALID_PASSWORD
Contraseña inválida.
Causa: Clave incorrecta para BD cifrada.
Solución: Verificar contraseña.

### 218 – ILLEGAL_DESERIALIZATION_TYPE
# Tipo no permitido en deserialización.
Causa: Riesgo de seguridad al convertir.
Solución: Asegurar tipos válidos.

### 219 – ENTITY_INITIALIZATION_FAILED
Error al inicializar entidad.
Causa: Fallo en constructor o mapeo.
Solución: Revisar clase destino.

### 220 – MAPPER_NOT_FOUND
Mapper no encontrado.
Causa: Tipo no registrado.
Solución: Registrar mapper manual.

### 221 – MAPPING_ERROR
Error genérico de mapeo.
Causa: Problema en la conversión objeto-documento.
Solución: Revisar configuración de mapeo.