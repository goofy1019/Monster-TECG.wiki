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

# Estructuras de datos desarrolladas
## Lista Doblemente Enlazada
Con el fin de ofrecer una solución adecuada al problema planteado, se hizo uso de una lista doblemente enlazada. Para ello se definió una clase Nodo que también servirá para la otra estructura de datos, y una clase DLL (doubly linked list) en donde se definen todas las funciones propias de la lista.

# Algoritmos utilizados

# Bugs

# Lecciones aprendidas