# Base de datos mysql

Para el almacenamiento de los datos que el cliente desee almacenar, se hizo uso de una base de datos en mysql, en el cual se almacena de forma dinámica las tablas para los repositorios y los documentos correspondientes.

Para la creación de la base de datos se usó la aplicacion xampp ya que provee una interfaz para visualizar la estructura de la base de datos.

![Captura de pantalla_2020-08-04_18-34-05](https://user-images.githubusercontent.com/48070900/89358849-a5dbeb80-d681-11ea-8f6a-a2a4934505c2.png)

![Captura de pantalla_2020-08-04_18-35-10](https://user-images.githubusercontent.com/48070900/89358888-b9875200-d681-11ea-91fc-7022eee3c43a.png)

La rest api que se comunica con la base de datos fue creada en el lenguaje de JavaScript, el cual va creando una tabla para cada documento si no existiera.

![Captura de pantalla_2020-08-04_18-41-26](https://user-images.githubusercontent.com/48070900/89359044-213d9d00-d682-11ea-9aeb-45e0d86c6604.png)

Si no hay ningún problema con las peticiones envía una  notificación de confirmación o de error al cliente y si es necesario envía los datos pedidos al cliente. 

![Captura de pantalla_2020-08-04_18-45-00](https://user-images.githubusercontent.com/48070900/89359426-0ae41100-d683-11ea-9f55-b20689010498.png)

![Captura de pantalla de 2020-08-11 00-14-24](https://user-images.githubusercontent.com/48890546/89863830-2742ea80-db68-11ea-91b2-1fccbff656c4.png)

![Captura de pantalla de 2020-08-11 00-15-20](https://user-images.githubusercontent.com/48890546/89864043-7e48bf80-db68-11ea-8f51-e2ec9521eb80.png)
