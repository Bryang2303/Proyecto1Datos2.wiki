Las estructuras desarrolladas para este trabajo son las siguentes:

## * QStringList / QList
Esta estructura es una lista de la propia de la herramienta QCreator,donde se utiliza para realizar concatenar los mensajes que se envian a ambos sentido, ya que de esta forma los datos son más manipulables para ser obtenidos y utilizados en los distintos metodos que los requieren para completar su función. De hecho, todas las variables declaradas son almacenadas en una lista de QStrings, lo que precisamente permite "guardarlas" junto con sus datos importantes como el tipo, valor y scope separados por "|". Esto posteriormente permitirá cualquier busqueda de variable o de algun dato importante de una variable, cumpliendo una funcion similar a la de una supuesta base de datos y permitiendo todo el correcto funcionamiento del algoritmo principal.

## * Struct 
Se realiza un variable de tipo struct quien es un puntero, ya que se utiliza para poder realizar la unica asignación de memoria dinamica y poder agregar cualquier tipo de dato. Los datos que esta estructura contiene son int, char, double, float y long, los cuales tienen un diferente tamaño en bytes. Además, existe una estructura que guarda los datos del socket que funciona como servidor.

## * Condicionales
Se utilizan una serie de condicionales multiples para poder realizar las verificación adecuadas en las los datos que agrega el programador al IDE, estos condicional ayudan a encontrar el tipo y saber que hacer con ellos, para que sea interpretado por el algoritmo. Mediante las condicionales, es posible realizar multiples comparaciones al ejecutar el codigo, por ejemplo, al ir revisando cada linea de codigo escrita por el usuario, es necesario ir comparando si se refiere a una asignación, una reasignación, una impresión, de qué tipo es la variable, si esta ya existe o no, etc...De esta manera se van descartando opciones hasta llegar a una acción específica. 

## * Asignaciones 
Se cabe destacar que se desarrollan estructuras secuenciales cuando se asignan las variable ya sea de tipo string, int, QString. Por que para este programa son de gran importancia ya que como se manejan varios tipos de datos asignar ayuda a que existan menos confuciones y problemas en la ejecución. De esta manera, al intentar resolver una operación entre numeros de tipo float o double por ejemplo, es necesario crear variables locales del mismo tipo según corresponda, para que sea posible la correcta operacion de estos valores, así como su conversión a texto, cuando es necesario.

## * Ciclos
Se desarrollan estructuras ciclicas para poder recorrer los array o lista que se crearon para poder acceder a los datos de estas. Como este programa se basa en mucha lista que almacena datos esta estructura ciclica es de gran ayuda. De hecho, todas las busquedas posibles de variables, de la existencia de estas o para la obtención de un dato importante en relación a alguna, son realizadas mediante ciclos "for", de manera que se va avanzando por la lista de variables declaradas. Por otra parte, existe un ciclo principal el cual permite recorrer cada linea de codigo y ejecutarla, realizando una gran cantidad de acciones, operaciones, llamadas, comparaciones o asignaciones en el proceso.

 