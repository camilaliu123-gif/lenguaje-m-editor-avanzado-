# lenguaje-m-editor-avanzado-
¿Qué hace exactamente el bloque let...in?
El bloque let...in define una secuencia de transformaciones en lenguaje M. Dentro de let se crean pasos con nombre, donde cada uno puede utilizar el resultado del paso anterior. La palabra in indica cuál de esos pasos será el resultado final de la consulta. Esta estructura facilita organizar, leer y modificar las transformaciones de manera ordenada.

¿Por qué M es Case Sensitive?
El lenguaje M diferencia mayúsculas y minúsculas tanto en funciones como en nombres de pasos. Por ejemplo, Table.TransformColumns es válido, mientras que table.transformcolumns genera un error porque el nombre de la función no coincide exactamente. Del mismo modo, si un paso se llama LimpiarEspacios y luego se escribe limpiarespacios, Power Query no podrá encontrarlo.

¿Cuál es la diferencia entre Text.Trim y Text.Clean?
Text.Trim elimina los espacios en blanco al principio y al final de un texto, pero mantiene los caracteres internos. En cambio, Text.Clean elimina caracteres de control no imprimibles, como saltos de línea o tabulaciones ocultas. Ambas funciones sirven para limpiar texto, pero resuelven problemas diferentes y pueden utilizarse de forma complementaria.

¿Por qué filtraste los registros "PRUEBA" después de estandarizar la categoría?
Primero se estandarizó la columna con Text.Proper para que todos los valores tuvieran el mismo formato. De esta forma, cualquier variante como PRUEBA, prueba o Prueba se convierte en Prueba, permitiendo aplicar un único filtro. Si se filtrara antes, podrían quedar registros sin eliminar debido a que el lenguaje M distingue entre mayúsculas y minúsculas.
