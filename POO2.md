# Programación Orientada a Objetos utilizando el lenguaje de programación Python
## **Clase**
Para crear una clase en Java (en caso de utilizar el IDE IntelliJ IDEA) en primer lugar es recomendable crear un paquete, dentro del paquete crearemos una clase, y el nombre que escojamos va a ser el nombre de la clase de Java, y automáticamente se escribira "public class Student", en este caso "Student" es el nombre de nuestra Clase.

Ejemplo:
<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/984865219333480498/imagen_2022-06-10_110446871.png" width="400px">
</p>
</div>
Para crear una clase en Python tenemos que (en caso de utilizar el IDE PyCharm) crear un nuevo “Python File”, en el escribimos la palabra reservada "class" seguido de un espacio y el nombre que le vayamos a poner a la clase seguido de dos puntos, el nombre de la clase debe empezar con mayúscula.

Por ejemplo:
<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/982901205607018496/imagen_2022-06-05_015603515.png" width="250px">
</p>
</div>

## **Atributos (clase e instancia)**
Para Java, debemos inicializar los atributos de instancia y clase por igual, justo luego de crear la clase, estos atributos deben de tener su tipo de modificador de acceso, el tipo de dato del atributo y el nombre de dicho atributo, como se ve a continuación:
<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/984865219127947294/imagen_2022-06-10_111627669.png" width="700px">
</p>
</div>

Mientras que en Java debíamos inicializar antes del constructor los atributos de instancia que vayamos a usar en nuestra clase, en Python no hace falta, ya que es un lenguaje de programación tipo dinámico, entonces se inicializan directamente en el constructor, sin necesidad de escribirlos antes.

En el caso de los atributos de clase, estos no van dentro del constructor como lo hacen los atributos de instancia, sino que se inicializan y se declaran fuera del mismo.

Ejemplo de atributos de clase e instancia:
<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/982904762917855252/imagen_2022-06-05_021202736.png" width="800px">
</p>
</div>

(Para el ejemplo en Python se han creado todos los atributos como públicos)     

Como se puede apreciar, no es necesario especificar el tipo de dato del atributo, esto debido a que Python es en lenguaje de programación tipo dinámico, esto quiere decir que se fija el tipo de dato que va a tener una variable al momento de asignarle un valor. Por ejemplo, mientras que en java al crear una variable escribíamos lo siguiente "int numero = 1", en Python no hace falta especificar que tipo de dato usará la variable, podemos asignarle el que queramos, de esta manera: "numero = 1". 
   
Además, también se pueden crear atributos de instancia desde la clase main, para hacerlo debemos escribir el nombre de un objeto que hayamos creado que pertenezca a nuestra clase, en este caso es la clase "Student", seguido de un punto (.) y escribimos el nombre de nuestro nuevo atributo de instancia.

Sin embargo, este atributo que hemos creado solo le pertenece al objeto desde el cual lo hemos creado, si intentamos acceder a ese atributo desde un objeto distinto el IDE nos da error.

Ejemplo de creación de un atributo fuera de nuestra clase:
<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/982907535612841984/imagen_2022-06-05_022255929.png" width="400px">
</p>
</div>


Donde "student1" es el nombre del objeto y "gender" el nuevo atributo de instancia.

## **Métodos get y set**
En Java, gracias al IDE IntelliJ IDEA podemos crear todos los getters y setters de nuestros atributos de instancia y clase, esto se logra yendo a "Refactor", y luego a "Encapsulate Fields", se nos abrirá una ventana en la cual podremos elegir de que atributos queremos crear los getters y setters, después hacemos click en el botón "Refactor" y automáticamente se crearán los getters y setters de los atributos seleccionados.

Ejemplo de getters y setters para atributo de instancia:
<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/984865217773195314/imagen_2022-06-10_110655127.png" width="500px">
</p>
</div>

<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/984865218062606336/imagen_2022-06-10_110736819.png" width="700px">
</p>
</div>

Ejemplo de getters y setters para atributo de clase:
<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/984865218331050064/imagen_2022-06-10_110805707.png" width="800px">
</p>
</div>

<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/984865218570108938/imagen_2022-06-10_110847866.png" width="800px">
</p>
</div>

La forma de implementar los getters y setters en Python es un tanto parecida a la de Java, como diferencias podemos encontrar que no hace falta especificar el tipo de acceso, ya que en Python todos son públicos por defecto, también, que en el getter no se especifica el tipo de dato del atributo (esto debido a lo explicado anteriormente en los atributos), y además, mientras que en java los parámetros van vacíos, en Python necesitamos escribir "self" dentro de ellos. En el caso de los setters, Omitimos el "public" (por la misma razón que los getters), y el "void" que usamos en Java, además, en los parámetros añadimos "self" junto a nuestro atributo de instancia.

Ejemplo de getters y setters en atributos de instancia:
<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/982920718679408680/imagen_2022-06-05_031532378.png" width="400px">
</p>
</div>

<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/982920737797062686/imagen_2022-06-05_031516389.png" width="400px">
</p>
</div>

Sin embargo, existe otra forma de implementar los setters y getters en Python. En el caso de los getters, para poder implementarlo escribiremos un ___decorator___ arriba de nuestro getter el cual es "@property", y borramos la palabra "get" del nombre, y para los setters, igualmente escribiremos un ___decorator___, en este caso es un @ junto con el nombre de nuestro atributo seguido de .setter, de esta forma: "@age.setter", y también borramos la palabra "set" del nombre.

Se vería de la siguiente forma: 
<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/982916438920683580/imagen_2022-06-05_025747446.png" width="400px">
</p>
</div>

<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/982916451046416444/imagen_2022-06-05_025731824.png" width="400px">
</p>
</div>

Como se puede apreciar, el mayor cambio entre las dos formas de implementarlos está al momento de usarlas en nuestra clase main, podemos usar la que queramos, sin embargo, es aconsejable usar la segunda opción, ya que facilita la escritura a la hora de usar los getters y setters.

En el caso de los atributos de clase, ya no podemos usar "self" ya que es específico para atributos de instancia, en este caso tenemos que usar "cls" para referirnos a atributos de clase, además, el ___decorator___ también cambia, viéndose de esta manera: "@classmethod".

Ejemplo de getters y setters en atributo de clase:
<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/984653571968602132/imagen_2022-06-09_215251142.png" width="600px">
</p>
</div>

<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/983121941189779546/imagen_2022-06-05_163421390.png" width="500px">
</p>
</div>

Como se puede observar, en este caso podemos hacer uso de los getters y setters desde la misma clase, ya que es un atributo de clase.

## **Modificadores de acceso (public, protected, private)**
En el caso de Java para modificar el tipo de acceso de un atributo ya sea de clase o instancia lo que tenemos que hacer es colocar las palabras "public", "protected" o "private" antes de escribir el tipo de dato de nuestro atributo, como se ve a continuación:
<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/984865218918248448/imagen_2022-06-10_111456599.png" width="800px">
</p>
</div>

En Python por defecto todos los objetos son públicos, sin embargo, podemos especificar su tipo de acceso añadiendo guiones bajos (_) antes del nombre de nuestro atributo, siendo un guion bajo para el tipo protegido y dos guiones bajos para el tipo privado. Por lo general, los atributos de instancia son privados, mientras que los atributos de clase son públicos.
Por ejemplo:
<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/982912995590033429/imagen_2022-06-05_024450386.png" width="800px">
</p>
</div>

## **Constructores**
Para Java, al igual que con los getters y setters, podemos crear el constructor de forma automática, para ello pulsamos la combinación de teclas "alt + insert" y elegiremos "Constructor", se nos abrirá una ventana en la cual podemos elegir los atributos que tendrá el constructor, luego damos click en "ok" y el constructor se creará automáticamente.

Ejemplo de un constructor:
<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/984865175930798130/imagen_2022-06-10_111710676.png" width="800px">
</p>
</div>

Mientras que en Java para crear un constructor necesitamos usar el nombre de nuestra clase, en Python usamos el método "init", además de añadir "self" dentro de los parámetros. El "self" le dice a Python que este es un método, y le da al resto del método acceso a los atributos de instancia y demás métodos de la clase, además de que Python automáticamente pasa el parámetro "self" primero cuando el método es llamado. Dentro del constructor tendremos que usar "self" para poder asignar y/o retornar valores de nuestros atributos de instancia.

Ejemplo de un constructor:
<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/982934528358248479/imagen_2022-06-05_034621225.png" width="800px">
</p>
</div>

## **Creación de objetos**
Para crear un objeto en Java desde la clase main primero escribimos el nombre de la clase de la cuál se creará el objeto, seguido del nombre que tendrá dicho objeto, luego colocamos un igual (=) seguido de la palabra "new", esta palabra se usa siempre para indicar que estamos creando un objeto de dicha clase, luego de esto colocaremos el nombre de la clase y escribiremos los parámetros que coincidan con nuestro constructor,  que en este caso son "name", "age", y "semester", se vería de la siguiente forma:

<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/984865176153100298/imagen_2022-06-10_111750854.png" width="1200px">
</p>
</div>

En el caso de Python, para crear un objeto de nuestra clase Student desde la clase main primero tenemos que importar dicha clase, para ello al principio de nuestra clase main escribiremos "from" seguido del nombre de nuestro "Python File" en donde hemos creado la clase, después escribimos "import" y por último el nombre que tiene nuestra clase.

Se ve de la siguiente forma: 
<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/983124472062173245/imagen_2022-06-05_164437079.png" width="450px">
</p>
</div>

En este caso el nombre que tiene el "Python File" y el nombre de nuestra clase es el mismo, y es lo recomendable a hacer.

Ahora, para crear un objeto es muy parecido a Java, la diferencia esta en que no especificamos el nombre de la clase antes del nombre de nuestro objeto ni tampoco usamos la palabra "new", sino que directamente escribimos el nombre que le vayamos a poner a nuestro objeto, seguido de un igual (=), el nombre de la clase, y en los parámetros escribiremos los mismos que están en nuestro constructor, que en este caso son: "name", "age", y "semester".

Ejemplo:
<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/983124459038842890/imagen_2022-06-05_164453886.png" width="500px">
</p>
</div>

## **Sobrecarga de constructores**
En Java hacer una sobrecarga de constructores es muy sencillo, creamos un constructor de la misma forma que lo hicimos anteriormente, pero en la ventana que nos aparecerá al hacer la combinación de teclas elegiremos tipos de datos que no coincidan con algún constructor que ya tengamos anteriormente, por ejemplo:

<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/984865173447798815/imagen_2022-06-10_111830580.png" width="1500px">
</p>
</div>

Se puede apreciar que los constructores no son iguales, ya que los parámetros de cada uno son diferentes. Ahora en la clase main podemos crear un objeto que tenga el atributo "career" y otro que no lo tenga, por ejemplo:

<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/984865173837864990/imagen_2022-06-10_111939297.png" width="1200px">
</p>
</div>
Si intentamos imprimir el atributo "career" de dos objetos distintos, uno el cual tenga dicho atributo y otro el cual no lo tenga, podemos apreciar que en uno de estos objetos el atributo se imprime como "null", ya que dicho objeto no fue creado con el atributo "career", como se ve a continuación:

<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/984865174173405194/imagen_2022-06-10_112010262.png" width="900px">
</p>
</div>

<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/984865174978707506/imagen_2022-06-10_112023953.png" width="200px">
</p>
</div>

Python no ofrece la posibilidad de hacer una sobrecarga de constructores de manera directa, sin embargo, podemos simularla de distintas formas. Para poder simular una sobrecarga de constructores, en primero lugar, en los parámetros de nuestro constructor añadiremos todos los atributos de instancia que vayamos a usar, sin importar si un objeto no hará uso de todos ellos, además de esto, debemos indicarles un valor por defecto a los atributos de instancia, tal como se muestra a continuación:
<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/983292149497999371/imagen_2022-06-06_034912805.png" width="1500px">
</p>
</div>

Entonces, si el objeto que hayamos creado no usa alguno de los atributos del constructor se le asignará un valor por defecto. Ahora, en la clase main podemos crear un objeto que tenga el atributo "career" y otro el cual no lo tenga, tal que así:
<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/983289125182537728/imagen_2022-06-06_033722696.png" width="800px">
</p>
</div>

Si accedemos al getter del atributo "career" en ambos objetos, podemos apreciar que en "student1" imprime el valor por defecto que hemos puesto, ya que ese objeto no fue creado con el atributo "career", mientras que en "student2" si imprime el valor que hemos asignado a la hora de crear el objeto.
<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/983295511576596490/imagen_2022-06-06_040359880.png" width="600px">
</p>
</div>

<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/983295460540309524/imagen_2022-06-06_040416819.png" width="200px">
</p>
</div>


## **Validación de datos**
En java, para poder hacer una validación de datos podemos crear un método dentro de la clase y modificar su tipo de acceso a privado para que no pueda ser usado fuera de esta, y dentro de los parámetros de dicho método colocamos el o los datos que vamos a validar, en este caso se colocará un dato, ya que validaremos si un número es menor o igual a 0. Dentro del método, crearemos una condición if que nos valide si el dato es menor o igual a esto, si la condición se cumple, lanzará una excepción del tipo "IllegalArgumentException" con un mensaje personalizado que nosotros podemos escribir, como se ve a continuación:

<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/984865175217790976/imagen_2022-06-10_112101749.png" width="1500px">
</p>
</div>
Para poder usar nuestro método, escribiremos el nombre que le hayamos puesto y como parámetros a mandar colocaremos el nombre del dato que queremos validar, en este caso es "age" y "semester", como se ve a continuación:
<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/984889100882563082/imagen_2022-06-10_133658374.png" width="800px">
</p>
</div>
Si la condición del método se cumple, el programa lanzará la excepción y se detendrá en la línea en la cual esta dicho método, y en consola se vería tal que así:
<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/984865175712714813/imagen_2022-06-10_112200470.png" width="1300px">
</p>
</div>


En el caso de Python, para este ejemplo, tenemos que validar que no se introduzcan valores menores o iguales a 0 para los atributos "age" y "semester", entonces tenemos que hacer uso de un "try except", que es muy parecido al "try catch" que se usa en Java. Para ello, dentro de nuestro try, mediante una condición if validamos si "age" o "semester" son menores o iguales a 0, si la condición es verdadera, lanzamos una excepción usando "raise Exception()", y dentro de los paréntesis escribimos el mensaje de error que queramos mostrar. Si la condición se llega a cumplir, lanza la excepción y se salta todo lo que vaya después del if, llegando al "except" con el tipo de error.

Por ejemplo:
<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/983133839067086908/imagen_2022-06-05_171955221.png" width="1200px">
</p>
</div>

En consola veríamos lo siguiente:

<div>
<p style = 'text-align:center;'>
<img src="https://cdn.discordapp.com/attachments/219593930495229952/983133809983774770/imagen_2022-06-05_172148692.png" width="1200px">
</p>
</div>
