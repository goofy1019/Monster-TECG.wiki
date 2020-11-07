Bienvenido al wiki de Monster-TECG. Este es el primer proyecto programado del segundo semestre del 2020 del curso Algoritmos y Estructuras de Datos I. Los integrantes del grupo de trabajo son Abner Arroyo Quesada y Adolfo Amador Afonso.

##### Table of Contents  
- [Problema](#problema)
- [Diagrama de Clases](#diagrama-de-clases)
- [Estructuras de datos desarrolladas](#estructuras-de-datos-desarrolladas)
- [Algoritmos utilizados](#algoritmos-utilizados)
- [Bugs](#bugs)
- [Lecciones aprendidas](#lecciones-aprendidas)

# Problema 
Se debe de elaborar un juego de cartas llamado Monster TECG!. Consiste en un juego 1 v 1 donde cada jugador tendrá su propio deck de cartas y el que gana es el primero en bajar la vida del otro a cero. Para poder utilizar cartas y acciones se utiliza "maná", en donde si el maná no es suficiente para una carta, esta no se puede utilizar.

Hay 3 tipos de cartas:
* Cartas de Esbirros: Cartas con puntuación de ataque y coste de maná.
* Secretos: Cartas que se activan con cierto evento.
* Hechizos: Cartas con acciones como congelar, curar, poder supremo, robar carta y 3 acciones más definidas por el equipo de trabajo. 

Las aplicaciones de ambos jugadores se comunicarán por medio de sockets, implicando que los eventos son manejados como mensajes entre aplicaciones. Para ello, se debió diseñar un protocolo de comunicaión mediante JSON y luego se debió utilizar Jackson para serializar y deserializar los mensajes. Además, un jugador funciona como anfitrión y el otro como invitado. Luego, para el acceso de los jugadores se debe de manejar un historial de jugadas por medio de una lista doblemente enlazada.

# Diagrama de Clases
![](https://github.com/Abner2111/Images/blob/master/Diagrama%20de%20Clases_%20Monster%20TECG.png)

link de pdf: https://github.com/Abner2111/Images/blob/master/Diagrama%20de%20Clases_%20Monster%20TECG.pdf
# Estructuras de datos desarrolladas
### Lista Doblemente Enlazada
Con el fin de ofrecer una solución adecuada al problema planteado, se hizo uso de una lista doblemente enlazada. Para ello se definió una clase Nodo que también servirá para la otra estructura de datos, y una clase DLL (doubly linked list) en donde se definen todas las funciones propias de la lista. En esta clase de definieron las siguientes funciones:
* insertFirst(Object data): se inserta un nodo al comienzo de la lista.
* insertLast(Object data): se inserta nodo al final de la lista.
* insertAfter(Node prev_Node, Object data): se inserta un nodo después de otro nodo específicado com parámetro.
* delNode(Object searchValue): se elimina el nodo específicado en el parámetro de la función.
* delFirst(  ): se elimina el primer nodo de la lista.
* printList(Node node): se imprime la lista en consola en ambos recorridos a partir del nodo especificado.
* printList(  ): se imprime en consola la lista de head a último nodo.
* getNode(int pos): retorna el nodo en la posición especificada.

### Lista Circular Doblemente Enlazada
En el caso de la lista circular, se hizo uso de la misma clase nodo que la lista doblemente enlazada y además se creó su clase propia, CircularList. En esta clase se definieron las siguientes funciones para la lista circular:
* insertEnd(Object data): se inserta nodo al final de la lista.
* insertFirst(Object data): se inserta un nodo al comienzo de la lista.
* insertAfter(Node prev_Node, Object data): se inserta un nodo después de otro nodo específicado com parámetro.
* delNode(Object data): se elimina el nodo específicado en el parámetro de la función.
* getNode(int pos): retorna el nodo en la posición especificada.
* printList(  ): se imprime en consola la lista de start a último nodo.

### Pila
Siendo adecuada para el "deck", se creó también una pila. Hay varias formas de crear una pila en Java pero lo que se hizo fue interpretarlo como una lista y se utilizó la misma clase nodo que las otras dos estructuras anteriores. Por aparte, se realizó una clase para la pila llamada Stack. En ella se definieron las siguientes funciones:
* Push(Object data): se inserta nodo a la pila.
* Pop(  ): se elimina nodo de pila.
* Peek(  ): se obtiene valor del nodo de la pila.


# Algoritmos utilizados

* **Enviar cartas y actualizaciones al contrincante**: para enviar cualquier mensaje al contrincante se creó una clase que funciona como un abstract factory. Si se crea con solo un puerto como parametro, se crea un servidor y este crea un socket con una solicitud entrante. Si se crea con un puerto y un ip, se crea un socket. El envio de datos se da por medio de JsonNodes convertidos a String. Cuando se usa una carta, los objetos cartas se transforman a un jsonNode, que a su vez se transforma en un String que es enviado al contrincante. Para actualizar los stats del contrincante, el contrincante, despues de que recibe una carta, crea una objeto UpdatedStats que tiene como atributos los nuevos stats del jugador, este objeto es transformado en un JsonNode y este a su vez en un String que es enviado al contrincante. Cuando el contrincante recibe los datos actualizados, actualiza la pantalla con los nuevos stats. 

* **Efecto de cartas** 

  * Cuando se usa una carta, se baja el mana que indica la carta, se agrega al historial de jugadas, se revisa e tipo, se despliega el nombre,  y la descripcion. Si es de tipo Esbirro, se envía la carta. Si la carta es de tipo Hechizo, se verifica si el efecto aplica al jugador o al oponente, si aplica al jugador, se aplica el efecto, si no, simplemente se envía la carta. Si la carta es de tipo Secreto, se verifica si el efecto aplica al jugador o al contrincante. Si aplica al jugador, se abre un thread que espera al evento que indique la carta y se envía la carta al contrincante. Cuando pasa el evento, se activa el efecto.

  * Cuando se recibe una carta, se agrega al historial de jugadas, se revisa el tipo, se despliega el nombre, la descripción y que la usó el contrincante. Si es de tipo Esbirro, se baja la vida en el monto que indica la carta. Si es de tipo Hechizo, se verifica si el efecto aplica al jugador o al oponente, si aplica al jugador, se aplica el efecto. Si aplica al jugador, se abre un thread que espera al evento que indique la carta. Cuando pasa el evento, se activa el efecto. 
# Bugs

# Lecciones aprendidas

* El uso de archivos Json para envio de datos , e incluso clases de java es muy util y practico

* **Abner**: Aprendí a utilizar eclipse como IDE. Anteriormente solamente utilizaba IntelliJ. Utilicé el marketplace para descarga extensiones, y lo integré con git. A pesar de que aun me parece mas intuitivo IntelliJ, eclipse en una muy buena opción