NOVO DB REPOSITORY

*. 
	- Cuidar la redacción de la sintaxis de SQL. Cada palabra reservada implica un nuevo salto de línea.
	- Cuando se inserta o seleccionan campos, estos se declaran en nuevas líneas identadas.
	- no se usan abreviaciones. para los alias se usa un nombre completo predecido por un underscore.
	- la lógica de los WHERE o selects se debe desarrollar entre parentesis, y de preferencia cada sentencia lógica de un WHERE dentro de un único paréntesis.
	- cualquier conjunto de código SQL que realice una operación específica, o tenga lógica específica (como joins, wheres, etc) debe llevar algún comentario breve explicando su propósito. 

ej:



MANEJO DE ERRORES *.
	- todos los scripts que hagan DROP deben usar "IF EXISTS"
	- todos los SP's deben hacer su propio manejo de errores en los siguientes casos:
		SP'S DELETE
			- si no se encuentra el elemento a eliminar debe tirar un error de "no se encuentra".
		SP'S READ
			- No se debe poder hacer lectura sin las condiciones necesarias (como el id o nombre de un bote. si no existen los datos de selección debe retornar un error).
		SP'S UPDATE
			- no debe actualizar si los datos de selección no existen (como id o nombres).
		SP'S CREATE
			- no debe crear el row si no existen los elementos que lo relacionan al mismo (FK's).

	- todos los SP's que tengan dependencias y no se cumplan deben arrojar errores (por ejemplo, un bote no puede ser actualizado o eliminado si no se cumple que el cliente existe, que el bote existe y que ambos están relacionados).

 SNIPPET DE MANEJO DE ERROR
 	- Los mensajes se redactan en inglés por convención.
 	- deben encontrarse dentro de if's cerrados o en su defecto entrar al código SQL en su "THEN"
 	- tratar de hacer sentencias if secuenciales y simples, no anidadas.
 	- desconozco si al hacer throw de un error finaliza por completo el SP o si continua ejecutando el SP. Contemplar que siempre continua el código y mantener una estructura lógica entorno a ese comportamiento. 

 	/* verifica que exista el cliente. de lo contrario tira una excepción. */
    IF NOT EXISTS (SELECT 1 FROM Clients WHERE client_id = _client_id) THEN
        /* Arroja un error customizado */
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = "Client was not found. Can't read boats without a client_id.";
    END IF;


1. Marina\Scripts\Create_Foreign_Keys_Marina_Business_Model.sql
-
	- Modificar los alter tables de FK a constraints, y ponerles un comentario de la relación de la tabla (de que tabla hacia que tabla).

3. Scripts de CREATE TABLES
	- Separar cada script de Create Table en una archivo separado.
	- Cada nombre de tabla en la sentencia CREATE y en su comentario debe ir todo minúsculas.
	- Añadir NOT NULL a todos aquellos campos que se consideren obligatorios. Obliga desde la DB a solicitar esos campos.
	- Establecer con valores DEFAULT a los campos no obligatorios que puedan tener un valor default diferente de null (ejemplo, valores numéricos).

	- Todos los campos de tipo "creation_date" deben llevar DEFAULT NOW() y al momento de crearlos no es necesario insertar el valor de creación (implica eliminar de cada CREATE TABLE el insert del campo creation_date)
	- Usar nomenclatura PascalCase con underscore para nombrar los archivos (ejemplo: Boat_Electricity.sql)
	- Las tablas débiles (incluidas tablas de estatus) deben nombrarse con el sufijo "types" ej: socket_types. realizar los cambios pertinentes en los SP's y scripts respectivos. Contemplar afectación a la API al renombrar.

	- todas las tablas deben llevar borrado lógico para asegurar la calidad de la información. Eso implica que todos los updates, creates y deletes deben recibir validaciones adicionales para evitar datos duplicados cuando son únicos, evitar actualizar datos eliminados, evitar leer datos eliminados, etc.
	- todas las tablas deben tener dos campos para su borrado lógico:
		- logical_deleted BOOLEAN NOT NULL DEFAULT 0,
		- logical_deleted_date DATETIME DEFAULT NULL

4. SCRIPTS de Read Operation
	- Todos los SP's de tipo "READ" que realizan operaciones de select deben obligatoriamente devolver los campos de forma específicada (no con SELECT * FROM). Es importante retornar solo los campos que se desean consumir y no todos. Retornar siempre los ID's y FK's.
	- Al menos que por lógica de negocio se diga lo contrario, los SP's de Lectura siempre deben buscar todos aquellos rows excluyendo aquellos que estén borrados lógicamente.

5. Store Procedures
	- todas las palabras reservadas de SQL deben ir en mayúsculas
	- cualquier variable, nombre de tabla, alias, pseudónimo, nombre de campo y nombre de FK debe ir con la convención snake case (minúsculas y palabras separadas por underscore).
	- cada SP debe tener un comentario en la parte superior explicando brevemente la función del SP. (ej: "Trae los tipos de sockets.").



