26/2/2020 , 28/2/2020 , 4/3/2020

(La semana pasada repasamos los conceptos de POO formando legos y un poema 21/2/2020)
Actividades: Hicimos Quiz 

UML(Unified Modeling Language): Adstraccon de ideas conceptuales de la solucion de mi codigo, estandar  se implementa en el SDLC(sofware developmnet life languaje).

#Procesos de modelado
-Proceso Análisis: Se trata de entender el problema y encontrar posibles soluciones.

-Proceso Modelaje: Se modela la forma, el método y los medios que se utilizaran para la solución del problema.

-Proceso Implementación: Se ejecuta el modelo y se corrige y modifica el proyecto según se vaya presentando.

# ¿Porque modelar Software?
“Modelo: Representación de algo.”

Comunicar la estructura y el comportamiento deseado del sistema que vamos a construir.

 Visualizar y controlar la estructura del sistema una vez se esté ejecutando.

Entender el sistema que vamos a desarrollar y entender el problema al que le queremos dar solución.

Gestionar riesgos para generar medidas de prevención o de eliminación de riesgos, también se pueden delegar riesgos.

# Tipos de Diagramas

Modelo Dominio: No contiene métodos, No contiene clases partes de la solución.

Diagrama de Clases: (vista estática) Todas las estructuras relacionadas con las clases,
los objetos y métodos (No se ve el proceso de ejecución). |Nombre|Atributos|Métodos|

![](C:\Users\user\Desktop)

(Asociación _________),(Dependencia: ------------->),
(Generalización(herencia) ___________►),(Realización(sobreescritura)-----------------►),(Uso---<>---->).

Asociación:

Composición:Dependencia total. Si el padre deja de existir el hijo también.
Agregación: Dependencia Parcial. Si el padre se destruye ellos pueden seguir existiendo.

Generalización: Relación “Herencia”.

Realización: Terea.

“(Herramientas de diagrama de clases , forward inginer,reverse engineer, Microsoft visub,Lucid Chart, IBM Rational Sofware Arquitect,DIA)”

Multiplicidad: 1..*
________________________________________________________________________________________________________
#PATRONES DE DISEÑO

Patron:Regularidad discernible en distintos datos asociados.
POO: Solución general re-utilizable a un problema común.

Historia: Primeros creadores de Patrones de diseño 1994 (Erich Gamma,Richard helm,Ralph Johnson,John Vissides).

Categorías:
Alcance: Lo que quiere hacer el patrón.
	-Clases
	-Objetos

Propósito: A que va dirigido, si a clases (proceso de creación) o a objetos (Trabajar en objetos ya creados.
	-Creacionales: Como se crea un objeto(abstraer el proceso de instanciación).
	-Estructurales: Modularidad de los objetos (Forma y composición).
	-Comportamiento: Comunicación de los objetos.

Actividad:Tabla con clasificación de los patrones de diseño.

#Patrones de diseño

##Patrones creacionales:

-Singleton:
-Abstract Factory (Concrete factory): Familia de objetos dependientes o relacionados mediante la especificación de clases concretas(líneas de ensamblaje).

##Patrones estructurales:
-Facade: Única interfaz para un conjunto de interfaces en un sistema complejo.

-Adapter: Crear una comunicación entre objetos que de otra manera  fuera posible.

##Patrón de comportamiento:

-Observer (concrete observer): El objeto si sufre un cambio lo reporta a los demás observador(no da detalles),Objeto que dependa de otro objeto.

##Patrones de Arquitectura
	“”Tecnología que vamos a implementar para solucionar un problema”

MVC (Modem view controller): Modelo:Almacenamiento, base de datos.
Vista: Envía las órdenes al controller
Controller: decide que es lo que va a hacer con los datos


