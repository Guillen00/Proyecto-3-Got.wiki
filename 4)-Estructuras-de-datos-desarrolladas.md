# Base de datos mysql

Para el almacenamiento de los datos que el cliente desee almacenar, se hizo uso de una base de datos en mysql, en el cual se almacena de forma dinámica las tablas para los repositorios y los documentos correspondientes.

Para la creación de la base de datos se usó la aplicacion xampp ya que provee una interfaz para visualizar la estructura de la base de datos.

![Captura de pantalla_2020-08-04_18-34-05](https://user-images.githubusercontent.com/48070900/89358849-a5dbeb80-d681-11ea-8f6a-a2a4934505c2.png)

![Captura de pantalla_2020-08-04_18-35-10](https://user-images.githubusercontent.com/48070900/89358888-b9875200-d681-11ea-91fc-7022eee3c43a.png)

La rest api que se comunica con la base de datos fue creada en el lenguaje de JavaScript, el cual va creando una tabla para cada documento si no existiera.

![Captura de pantalla_2020-08-04_18-41-26](https://user-images.githubusercontent.com/48070900/89359044-213d9d00-d682-11ea-9aeb-45e0d86c6604.png)

Si no hay ningún problema con las peticiones envía una  notificación de confirmación o de error al cliente y si es necesario envía los datos pedidos al cliente. 

![Captura de pantalla_2020-08-04_18-45-00](https://user-images.githubusercontent.com/48070900/89359426-0ae41100-d683-11ea-9f55-b20689010498.png)

## Arbol Binario:

![images](https://user-images.githubusercontent.com/48890546/89864452-34aca480-db69-11ea-9883-5d6ad03e85a5.jpeg)

Se utiliza un árbol binario , en el cual vamos guardar información para la aplicacion del algoritmo de compresion hoffman.

La clase HuffNode guarda la siguiente información:  
   * character: informacion o caracter que gurada
   * value : Cantindad de repetciones del caracter dentro del texto
   * left : direccion del hijo izquierdo
   * right : direccion del hijo derecho

![Captura de pantalla de 2020-08-11 00-14-24](https://user-images.githubusercontent.com/48890546/89863830-2742ea80-db68-11ea-91b2-1fccbff656c4.png)

La clase HuffmanTree se crea un arbol a partir de de los nodos, este arbol se va creando apartir de
de la tabla de frecuncnias que va llamando a los nodos para la creacion de este.

![Captura de pantalla de 2020-08-11 00-15-20](https://user-images.githubusercontent.com/48890546/89864043-7e48bf80-db68-11ea-8f51-e2ec9521eb80.png)

Ambas clases se utilizan para la creacion del arbol binario en el cual se maneja el algoritmo Hoffman
