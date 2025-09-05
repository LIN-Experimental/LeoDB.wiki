<html>
<body>
<!--StartFragment--><html><head></head><body>
Código | Nombre constante | Descripción | Causa común | Solución sugerida
-- | -- | -- | -- | --
101 | FILE_NOT_FOUND | Archivo de base de datos no encontrado. | Se pasó una ruta inexistente al abrir la BD. | Verificar la ruta/archivo. Crear la base si es necesario.
102 | DATABASE_SHUTDOWN | Motor fue apagado. | Se intentó operar después de cerrar/disponer el engine. | Reabrir el engine antes de usarlo.
103 | INVALID_DATABASE | Archivo de base de datos inválido/corrupto. | Archivo dañado o no corresponde a LeoDB. | Verificar integridad. Restaurar desde backup.
105 | FILE_SIZE_EXCEEDED | Tamaño de archivo excedió límite permitido. | Archivo demasiado grande según configuración. | Aumentar tamaño máximo en settings o reducir datos.
106 | COLLECTION_LIMIT_EXCEEDED | Límite de colecciones excedido. | Se intentó crear más colecciones que las soportadas. | Revisar modelo de datos, consolidar colecciones.
108 | INDEX_DROP_ID | No se puede eliminar índice primario _id. | Intento de DROP INDEX sobre _id. | _id es obligatorio. No eliminar.
110 | INDEX_DUPLICATE_KEY | Clave duplicada en índice único. | Inserción/Update con valor repetido en índice único. | Revisar datos antes de insertar o quitar restricción UNIQUE.
111 | INVALID_INDEX_KEY | Campo inválido como índice. | Índice creado sobre un tipo no indexable (ej. array complejo). | Asegurar que el campo es escalar/indexable.
112 | INDEX_NOT_FOUND | Índice solicitado no existe. | Se intentó usar/eliminar índice inexistente. | Crear el índice primero o revisar nombre.
113 | INVALID_DBREF | Referencia DBRef inválida. | Valor de $id o $ref mal formado. | Revisar formato de referencias.
120 | LOCK_TIMEOUT | Tiempo de espera de lock superado. | Contención alta en escritura. | Revisar concurrencia. Ajustar tiempo de lock o rediseñar acceso concurrente.
121 | INVALID_COMMAND | Comando SQL/engine inválido. | Sintaxis SQL incorrecta o comando no soportado. | Revisar comando. Verificar soporte en documentación.
122 | ALREADY_EXISTS_COLLECTION_NAME | Ya existe colección con ese nombre. | Intento de CREATE COLLECTION duplicado. | Usar nombre distinto o DROP previo.
124 | ALREADY_OPEN_DATAFILE | Archivo ya abierto. | Se abrió la misma BD en modo exclusivo en otro engine. | Cerrar instancias previas o usar SharedEngine.
126 | INVALID_TRANSACTION_STATE | Estado inválido de transacción. |   |  

</body></html><!--EndFragment-->
</body>
</html>