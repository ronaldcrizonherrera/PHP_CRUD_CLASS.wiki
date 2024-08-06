**# INGRCH_PHP_CRUD_CLASS**
La clase INGRCH_PHP_CRUD_CLASS es una herramienta fundamental para cualquier desarrollador PHP, especialmente para aquellos que están comenzando. Esta clase proporciona un conjunto completo de funciones para realizar operaciones CRUD (Crear, Leer, Actualizar y Eliminar) en una base de datos. A continuación, se ofrece una breve descripción de cada función y su utilidad.

## **1. Crear (PHP_CRUD_CLASS_Create)**
Esta función permite insertar nuevos registros en una tabla de la base de datos. Los parámetros necesarios son el nombre de la tabla, un array con los nombres de los campos y un array con los valores correspondientes. Esta función es ideal para aprender a interactuar con bases de datos utilizando PHP.
public function PHP_CRUD_CLASS_Create($table_name, $campos, $valores)
$table_name: nombre de la tabla en la que se desea hacer la inserción
Ejemplo: 'usuarios'

$campos: array con los nombres de los campos en los que se desea insertar los valores
Ejemplo: ['nombre', 'apellido', 'edad']

$valores: array con los valores a insertar en los campos correspondientes
Ejemplo: ['Juan', 'Pérez', 30]



## **2. Leer (PHP_CRUD_CLASS_Read)**
Permite obtener un registro específico de una tabla utilizando un campo identificador. Esta función es útil para comprender cómo realizar consultas específicas y obtener resultados en forma de array asociativo.
public function PHP_CRUD_CLASS_Read($table_name, $id_field_name, $id_value)
$table_name: nombre de la tabla en la que se desea hacer la actualización
Ejemplo: 'usuarios'

$id_field_name: nombre del campo por el cual se busca el registro para actualizar
Ejemplo: 'usuarios.idusuario'

$id_value: valor del campo $id_field_name para la busqueda
$id_value = 1234



**## 3. Actualizar (PHP_CRUD_CLASS_Update)**
Actualiza un registro existente en la base de datos. Requiere el nombre de la tabla, un array con los campos a actualizar, un array con los nuevos valores y un array asociativo para identificar el registro a modificar. Esta función enseña a manejar consultas más complejas y dinámicas.
public function PHP_CRUD_CLASS_Update($table_name, $campos, $valores, $ids)
$table_name: nombre de la tabla en la que se desea hacer la actualización
Ejemplo: 'usuarios'

$campos: array con los nombres de los campos que se desean actualizar
Ejemplo: ['nombre', 'apellido', 'edad']

$valores: array con los nuevos valores de los campos correspondientes
Ejemplo: ['Pedro', 'Gómez', 35]

$ids: array asociativo con los valores de los campos que se utilizarán para identificar el registro que se desea actualizar
Ejemplo: ['id' => 1]



## **4. Eliminar (PHP_CRUD_CLASS_Delete)**
Elimina un registro de la base de datos utilizando un campo identificador. Es esencial para aprender cómo manejar la eliminación segura de datos en una base de datos.
public function PHP_CRUD_CLASS_Delete($table_name, $id_field_name, $id_value)

$table_name: nombre de la tabla en la que se desea hacer la eliminacion
Ejemplo: 'usuarios'

$id_field_name: nombre del campo por el cual se busca el registro para actualizar
Ejemplo: 'usuarios.idusuario'

$id_value: valor del campo $id_field_name para la busqueda y eliminacion del registro
$id_value = 1234



**## 5. Listar (PHP_CRUD_CLASS_List)**
Recupera todos los registros de una tabla. Esta función es básica pero poderosa, ya que permite listar todos los datos almacenados en una tabla, facilitando la visualización y el análisis de datos.
public function PHP_CRUD_CLASS_List($table_name)

$table_name: nombre de la tabla en la que se desea listar
Ejemplo: 'usuarios'


La clase INGRCH_PHP_CRUD_CLASS es una excelente herramienta educativa para jóvenes programadores que deseen aprender sobre las operaciones básicas de manipulación de datos en PHP. Cada función está diseñada para ser clara y directa, proporcionando una base sólida sobre la cual construir habilidades más avanzadas en desarrollo de bases de datos y PHP.