## 2. Vistas Arquitectónicas

### 2.1. Vista de Descomposición

#### 2.1.1. Representación en Grafo
![Vista grafo](https://trello-attachments.s3.amazonaws.com/5e72ba9a1407707c8c6498c5/5e76614998d5a0274153f158/0014d98edb6af22599e9de2e5b5f572e/NUEVAS_VISTAS-Vista_Grafo_.png)

#### 2.1.2. Representación en Cajas

![Vista Caja](https://trello-attachments.s3.amazonaws.com/5e72ba9a1407707c8c6498c5/5e766149d9dde77c4c40f3b0/ed3832c1c8f7f5a52d1641fc92d861dd/NUEVAS_VISTAS-Vista_Cajas.png)


#### 2.1.3. Representación en Sarch

```

decomposition_view ::  
   	 
	elements {  
    	module mapa;  
    	module cuenta;
    	module publicacion;

            	# MAPA
    	submodule mostrarMapa;  
    	submodule actualizarMapa;
           	 
            	# CUENTA
    	submodule crearCuenta;  
    	submodule leerCuenta;
    	submodule actualizarCuenta;  

            	# PUBLICACIONES
    	submodule crearPublicacion;  
    	submodule leerPublicacion;  
    	submodule actualizarPublicacion;
    	submodule eliminarPublicacion;
    	submodule busqueda;
    	submodule comentario;

           	 
            	# MAPA
            	functionality mostrarMarcadores;  
    	functionality mostrarMapaCalor;  
    	functionality reubicarResultadoBusqueda;

            	# CUENTA
    	functionality registrarse;
    	functionality datosDeContacto;    
    	functionality listarInformacion;  
    	functionality autenticacion;  
    	functionality modificarInformacion;  
    	functionality subirFotoCuenta;

            	# PUBLICACIONES
    	functionality anadirDescripcion;  
    	functionality anadirImagenPublicacion;  
    	functionality anadirCaducidad;  
    	functionality anadirUbicacion;  
    	functionality anadirCategorias;
    	functionality anadirPrecio;
    	functionality seleccionarProductoYaExistente;  
    	functionality anadirDatoscontacto;

    	functionality listarPublicacion;  
    	functionality obtenerContenidoPublicacion;
 
    	functionality editarDescripcion;  
    	functionality cambiarImagen;
    	functionality cambiarPrecio;  
    	functionality editarFechaCaducidad;

    	functionality borradoManualPublicacion;  
    	functionality borradoAutomaticoPublicacion;  

    	functionality filtroUbicacion;  
    	functionality filtroTiendas;  
    	functionality filtroTipoProducto;  

    	functionality crearComentario;  
    	functionality eliminarComentario;  
    	functionality visualizarComentarios;  
    	functionality modificarComentario;   	 
	}  
   	 
	relations {  
    	sm: mostrarMapa is_part_of m: mapa;  
    	sm: actualizarMapa is_part_of m: mapa;   
    	sm: crearCuenta is_part_of m: cuenta;  
    	sm: leerCuenta is_part_of m: cuenta;
    	sm: actualizarCuenta is_part_of m: cuenta;
    	sm: crearPublicacion is_part_of m: publicaciones;  
    	sm: leerPublicacion is_part_of m: publicaciones;
    	sm: actualizarPublicacion is_part_of m: publicaciones;  
    	sm: eliminarPublicacion is_part_of m: publicaciones;    	 
            	sm: busqueda is_part_of m: publicaciones;
            	sm: comentarios is_part_of m: publicaciones;


            	# MAPA
        	f: mostrarMarcadores is_part_of sm: mostrarMapa;  
            	f: mostrarMapaCalor is_part_of sm: mostrarMapa;  
    	f: reubicarResultadoBusqueda is_part_of sm: actualizarMapa;  


            	# CUENTA
    	f: registrarse is_part_of sm: crearCuenta;
    	f: datosDeContacto is_part_of sm: crearCuenta;
    	f: listarConfiguracion is_part_of sm: leerCuenta;
    	f: listarInformacion is_part_of sm: leerCuenta;  
    	f: autenticacion is_part_of sm: leerCuenta;  
    	f: modificarInformacion is_part_of sm: actualizarCuenta;
    	f: subirFotoCuenta is_part_of sm: actualizarCuenta;


            	# PUBLICACIONES
    	f: anadirDescripcion is_part_of sm: crearPublicacion;
    	f: anadirImagenPublicacion is_part_of sm: crearPublicacion;
    	f: anadirCaducidad is_part_of sm: crearPublicacion;
    	f: anadirUbicacion is_part_of sm: crearPublicacion;
    	f: anadirCategorias is_part_of sm: crearPublicacion;
            	f: anadirPrecio is_part_of sm: crearPublicacion;
    	f: seleccionarProductoYaExistente is_part_of sm: crearPublicacion;
            	f: anadirDatosContacto is_part_of sm: crearPublicacion;

    	f: listarPublicacion is_part_of sm: leerPublicacion;
    	f: obtenerContenidoPublicacion is_part_of sm: leerPublicacion;
    	f: editarDescripcion is_part_of sm: actualizarPublicacion;
    	f: cambiarImagen is_part_of sm: actualizarPublicacion;
    	f: cambiarPrecio is_part_of sm: actualizarPublicacion;
    	f: editarFechaCaducidad is_part_of sm: actualizarPublicacion;
    	f: borradoManualPublicacion is_part_of sm: eliminarPublicacion;
    	f: borradoAutomaticoPublicacion is_part_of sm: eliminarPublicacion;

    	f: filtroUbicacion is_part_of sm: busqueda;
    	f: filtroTiendas is_part_of sm: busqueda;
    	f: filtroTipoProducto is_part_of sm: busqueda;
    	f: crearComentario is_part_of sm: comentarios;
    	f: eliminarComentario is_part_of sm: comentarios;
    	f: visualizarComentario is_part_of sm: comentarios;
    	f: modificarComentario is_part_of sm: comentarios;

	}  
    
```



#### 2.1.4. Descripción de la Vista:
##### 1. Elementos

- **MAPA:** Servicio de geolocalización en el planeta a través de una interfaz que simula la tierra.
   
  - **Mostrar Mapa:** Se realiza una representación gráfica simplificada de un área geográfica sobre el cual se sitúan marcadores para representar la ubicación de los productos.

	- **Mostrar Marcadores:** Ubicar figuras en el Mapa que representan la ubicación de un producto asociado a una publicación.
	- **Mostrar Mapa de Calor:** Colorear en el mapa zonas de alta proliferación de marcadores con un color de una tonalidad mas alta y en zonas de baja proliferación con un color de una tonalidad baja.

  - **Actualizar Mapa:** Se realiza la reubicación de todos los marcadores, el coloreado de las zonas con alta incidencia de marcadores en la representación de el área geográfica que es visualizada el usuario.

	- **Reubicar Resultado Búsqueda:** Actualizar Marcadores o puntos de calor en tiempo Real.


- **CUENTA:** Servicio de perfiles de usuario únicos para cada nuevo cliente.

  - **Crear Cuenta:** Prepara un perfil de usuario para un cliente dentro del sistema.

	- **Registrarse:** Proceso de obtención de información, verificación y construcción de un perfil de usuario.
	- **Datos de Contacto:** Proceso de obtención de información del usuario que servirá para ser contactado.


  - **Leer Cuenta:** Realiza una petición para obtener toda la información de un perfil de usuario específico.

	- **Listar Información:** Mostrar todos los datos básicos de un perfil de usuario al publico.
	- **Autenticación** Realizar una petición para obtener un token de autenticación el cual le permita acceder a su información mediante la validación de un correo electrónico y una contraseña.


  - **Actualizar cuenta:** Realiza una petición para modificar una variable de una cuenta de usuario específica.

	- **Modificar Información:** Realizar una petición para modificar un campo específico del perfil de usuario de un cliente.
	- **Subir Foto Cuenta:** Realizar el cambio de la Imagen de su perfil de usuario realizando la carga de dicha imagen mediante un formulario.


- **PUBLICACIÓN:** Servicio de plataforma pública de productos.

  - **Crear Publicación:** Prepara un esquema para la creación de un producto dentro del sistema.

	- **Añadir descripción:** Introducir una descripción detallada de un producto que se va a publicar mediante un campo de texto espacioso.
	- **Añadir Imagen Publicación:** Introducir una Imagen de un producto que se va a publicar mediante un campo de archivos.
	- **Añadir Caducidad:** Introducir una fecha límite de consumo de un producto que se va a publicar mediante un campo de fecha.
	- **Añadir Ubicación:** Introducir unas coordenadas de un producto que se va a publicar mediante el mapa.
	- **Añadir Categorías:** Introducir una etiqueta para un producto que se va a publicar mediante un selector.
	- **Añadir Precio:** Permite añadir el precio de un producto para la publicación.
	- **Seleccionar producto ya existente:** Campo donde se pueden seleccionar productos previos en el que ya está la descripción y detalle del producto a subir, con esto se puede evitar tener que buscar la especificación del producto que publique.
	- **Añadir datos de contacto:** Permite agregar los datos de contacto en la publicación; por default se colocan los almacenado en el usuario.

  - **Leer Publicación:** Realiza una petición para obtener toda la información de un producto específico.

	- **Listar Publicación:** Consultar las publicaciones creadas por el usuario, donde se muestra ubicación, imagen y descripción
	- **Obtener Contenido Publicación:** Realizar una petición que obtenga toda la información de una publicación específica.

  - **Actualizar Publicación:** Se realiza una petición para modificar un campo de información de un producto específico.

	- **Editar Descripción:** Actualizar Campo Descripción de una publicación para cambiar la información de la publicidad, ya antes subida.
	- **Cambiar Imagen:** Actualizar el archivo de imagen que representa el producto publicado.
	- **Cambiar Precio:** Actualizar el valor numérico de costo del producto publicado
	- **Editar fecha de Caducidad:** Actualizar campo para la fecha de vencimiento del producto.

  - **Eliminar Publicación:** Acción de Borrar los datos completos de un producto dentro del sistema.

	- **Borrado Manual Publicación:** Eliminado completo de una publicación sobre un producto a través de un botón desde la interfaz gráfica.
	- **Borrado Automático publicación:** Eliminado completo de una publicación sobre un producto de inmediato disparado por haberse concretado una compra.

  - **Búsqueda:** Prepara los parámetros para realizar consultas sobre las publicaciones.

	- **Filtro Ubicación:** Obtener publicaciones específicas mediante la variable ubicación a través de un formulario.
	- **Filtro Tiendas:** Obtener publicaciones específicas asociadas directamente a una tienda.
	- **Filtro Tipo Producto:** Obtener publicaciones coincidentes respecto a la categoría de la publicación que se busca.

  - **Comentario:** Texto escrito por el usuario cliente sobre la publicación de algún producto de interés.

	- **Crear Comentario:** Agregar a la base de datos la relación del texto con la publicación donde se crea el comentario.
	- **Eliminar Comentario:** Proceso de buscar el comentario y eliminarlo de la publicación en la que se encuentra.
	- **Visualizar Comentarios:** Mostrar todos los comentarios que tengan relacionada la publicación que se está visualizando .
	- **Modificar Comentario:** Realizar cambios en el texto del comentario de la publicación en la que se encuentra .

### 2.2. Vista de Modelo de Datos

#### 2.2.1. Representación Gráfica.
![MODELO DE DATOS - BUSQUEDA - MULTIMEDIA - COMENTARIOS - PUBLICACIONES - USUARIO - PRODUCTOS](https://trello-attachments.s3.amazonaws.com/5e840c348a6f0a67597f80a2/5ea09e1a0322833951b61e7a/e685670a818545aa9be5ee04d541a785/VISTAS_MODELO_DE_DATOS_ACTUALIZADAS-Todos.png)


#### 2.2.2. Representación en Sarch.

```

data_model_view ::


	relational data_model data_model_user {
    	elements {
        	data_entity user {
            	attributes {
                	int id;
                	string username_user;
                	string passhash_user;
                	string address_user;
                	string email_user;
                	string cellphone_user;
            	}
        	}
                       	 
    	}
 
    	relations { }
	}

    

relational data_model data_model_ubication {  
    	elements {  
        	data_entity ubication {  
            	attributes {  
                	int id;   
                	string name_user;  
                	string address_user;
                	int id_publication;
                	string contact_publication;
                	string name_publication;  
                	datetime expiration_date;    
            	}  
        	}  
    	}  

    	relations {  }  
	}  

 
	relational data_model data_model_busqueda {
    	elements {
        	data_entity category {
            	attributes {
                	int id_category;
                	string name_category;
                	string type_category;
            	}
        	}
        	data_entity product {
            	attributes {
                	int id_product;
                	int id_cateogry;
                	string name_product;
                	string description_product;
            	}
        	}
    	}
 
    	relations {
        	one_to_many (category, product);
    	}
	}


	relational data_model data_model_multimedia {
    	elements {
        	data_entity multimedia {
            	attributes {
                	int id;
                	int id_model_media;
                	string type_model_media;
                	string path_media;
                	datetime timestamps;
            	}
        	}
    	}

    	relations { }
	}
       	 

	nosql data_model data_model_publication {  
    	elements {  
        	data_entity publication {  
            	attributes {  
                	int id_publication;  
                	string title;  
                	string description;  
                	bool state_publication;  
                	string contact_information;  
                	int id_image;  
                	int stock;  
                	datetime expiration_date;                         	 
                	int price;  
                	string categories ;  
            	}  
        	}            	 
    	}
    	}
   	 
    
	nosql data_model data_model_comment {  
    	elements {   	 
        	data_entity comments{  
            	attributes {  
                	int id;  
                	int id_publication;  
                	string text_comment;  
                	datetime date_comment;  
                	int id_user;  
            	}  
        	}  
    	}  
	}  
       	 
	::

```

#### 2.2.3. Descripción de la Vista de datos
- **data_model_publication:** Es el Elemento ( _documento en MongoDB_ ) que almacenara las cualidades de un producto el cual el usuario desea vender ó intercambiar mediante nuestra plataforma, también se almacenan en este las indicaciones provistas para realizar la venta o intercambio del producto.
- **data_model_product:** La entidad productos esta encargada de representar el producto, tiene asociado un nombre de producto como tambien una descripción
- **data_model_category:** La entidad Categoria esta asociada a uno o mas productos. Cada categoria tiene un nombre y tipo. Esta entidad permite realizar filtrados de los productos.
- **data_model_media:** La entidad Multimedia permite el almacenamiento de imagenes, esta es consumida por Publicación y por Usuario.
- **data_model_user:** Este modelo se encarga de mantener la información de los usuarios y permite realizar el login del mismo. Para ello, esta consta de atributos como nombre de usuario, celular, dirección, correo electrónico y contraseña.
- **data_model_ubication:** El modelo ubicacion se encarga de llamar las direcciones del usuario, para luego desplegar esta informacion dentro de un mapa. Para ello consta de atributos como, id del usuario, nombre de usuario, direccion del usuario, nombre de la publicacion, id de la publicacion, direccion donde se recoge el producto y la fecha de vencimiento del producto.
- **data_model_comment:** Este modelo se encarga de mantener la información de los comentarios, como son, identficación de la publicación, identificación del usuario, texto del comentario, fecha en la que se realizó y un identificador propio del comentario.


### 2.3. Vista de Componentes y Conectores (C&C)

#### 2.3.1. Representación Gráfica

![Vista de Componentes y Conectores (C&C)](https://trello-attachments.s3.amazonaws.com/5e72ba9a1407707c8c6498c5/5e76614ad41ae3431ef388c9/db68e0437bc0af032671d64361fb5164/NUEVAS_VISTAS-View_C%26C.png)

#### 2.3.2. Representación en Sarch

```
    
component_and_connector_view ::

	elements {
    	component_types {
        	microservice;
        	database;
        	apiGateway;
        	graphqlClient;
    	}
    	component microservice perime_user_ms;
    	component microservice perime_publication_ms;
    	component microservice perime_search_ms;
    	component microservice perime_media_ms;
    	component microservice perime_comment_ms;
    	component microservice perime_ubication_ms;

    	component database perime_publication_db;
    	component database perime_user_db;
    	component database perime_search_db;
    	component database perime_multimedia_db;
    	component database perime_comment_db;
    	component database perime_ubication_db;

    	component apiGateway perime_api;
    	component graphqlClient graphql_client;

    	connector rest_connector;
    	connector database_connector;
    	connector graphql_connector;
	}

	relations {
    	attachment (database_connector: perime_publication_ms, perime_publication_db);
    	attachment (database_connector: perime_user_ms, perime_user_db);
    	attachment (database_connector: perime_search_ms, perime_search_db);
    	attachment (database_connector: perime_comment_ms, perime_comment_db);
    	attachment (database_connector: perime_ubication_ms, perime_ubication_db);  
    	attachment (database_connector: perime_media_ms, perime_multimedia_db);  

    	attachment (rest_connector: perime_user_ms, perime_api);
    	attachment (rest_connector: perime_search_ms, perime_api);
    	attachment (rest_connector: perime_comment_ms, perime_api);
    	attachment (rest_connector: perime_pubication_ms, perime_api);
    	attachment (rest_connector: perime_ubication_ms, perime_api);
    	attachment (rest_connector: perime_media_ms, perime_api);

    	attachment (graphql_connector: perime_api, graphql_client);

   	 
	}

```

#### 2.3.3. Descripción de la Vista (descripción de los elementos y las relaciones de la vista arquitectónica)

Existen cuatro tipos de de componentes. A continuación, la descripción de cada uno de ellos.

- **GraphQLClient:** Interfaz específica para el uso de un API Gateway realizado con GraphQL y por el cual el usuario podrá realizar uso de los servicios ofrecidos en la aplicación.
- **Microservice:** Estructura lógica que contiene parte de las  funcionalidades del sistema.
- **Database:** Estructura que almacena los  diferentes tipos de datos relacionados con la aplicación.
- **API Gateway:** Permite la unificación de los servicios ofrecidos por los microservicios en un sólo componente el cual servirá como frontera para las peticiones desde el cliente.



Se presentan cada uno de los componentes y sus conectores junto con una pequeña descripción.



- **Component graphqlCliente graphql_client:** funciona para el uso de las funcionalidades del sistema consultando el resto de componentes lógicos. 

- **Component apiGateway perime_api:** funciona para el uso del sistema desde un navegador, utilizando node como base.

- **Component microservice perime_user_ms:** realiza las actividades requeridas para administrar la información del usuario.
- **Component microservice perime_publication_ms:** realiza las actividades requeridas para la presentación del oferente con su respectivo producto.
- **Component microservice perime_comment_ms:**  realiza las consultas de los comentarios que hacen los usuarios en las publicaciones disponibles. Puede consultar, eliminar, actualizar y obtener registros de comentarios en la base de datos perime_comment_db. Se usa Python con el Framework Flask y extensiones Flask_restful y Flask_pymongo, el cual corre en el puerto 5000
- **Component microservice perime_ubication_ms:** realiza las actividades requeridas para la administración de los datos de ubicación.
- **Component microservice perime_media_ms:** Este componente se encarga de la multimedia y storage para las funcionalidades de usuario y publicación.
- **Component microservice perime_search_ms:** Realiza consultas basado en las publicaciones existentes y parámetros nuevos o existentes, teniendo en cuenta por ejemplo el tipo de producto o categoría. Este componente esta escrito en Golang

- **Component database perime_user_db:** Este componente se encarga de el manejo de los datos del componente de usuario de la aplicación.
- **Component database perime_search_db:** : Este componente se encarga de almacenar los parámetros del componente búsqueda. 
- **Component database perime_comment_db:** Almacena toda la información referente a los comentarios que están en las publicaciones, guarda la fecha, id del usuario, id de la publicacion y el texto del comentario. Por lo tanto su objetivo es mantener los registros de todos los comentarios hechos por los usuarios en las diferentes publicaciones. Se usó la tecnologia NoSQL MongoDB
- **Component microservice perime_ubication_db:**Almacena la información suministrada acerca de las ubicaciones tanto de las publicaciones como de los usuarios 
- **Component database perime_publication_db:** base de datos encargada de almacenar los datos de las ofertas y servir a búsquedas de los productos.
- **Component database perime_ubication_db:**Componente encargado de almacenar las ubicaciones.
- **Component database perime_multimedia_db:** -Base de datos donde se almacenan los contenidos multimedia.

- **Connector rest_connector:** permite la comunicación entre los microservicios y el api gateway de GrapQL por medio de REST.
- **Connector database_connector:** permite la comunicación entre las bases de datos y los microservicios.
- **Connector grapql_connector:** enlace de comunicación requerida para el uso del API Gateway GraphQL.



Finalmente, se presentan las relaciones de la vista C&C

**attachment** (database_connector: perime_publication_ms, perime_publication_db): Se encarga de conectar el componente lógico con la base de datos, puerto: 3000

**attachment** (database_connector: perime_user_ms, perime_user_db): Se encarga de conectar el componente lógico con la base de datos, puerto: 5432

**attachment** (database_connector: perime_search_ms, perime_search_db): Se encarga de conectar el componente lógico con la base de datos, puerto: 60001

**attachment** (database_connector: perime_media_ms, perime_multimedia_db):  Se encarga de conectar el componente lógico con la base de datos, puerto:  3306

**attachment** (database_connector: perime_comment_ms, perime_comment_db): Se encarga de conectar el componente lógico con la base de datos, puerto: 3000

**attachment** (database_connector: perime_ubication_ms, perime_ubication_db): Se encarga de conectar el componente lógico con la base de datos, puerto:  3306


**attachment** (rest_connector: perime_user_ms, perime_api): Se encarga de conectar el componente lógico con graphql, puerto: 5010

**attachment** (rest_connector: perime_search_ms, perime_api): Se encarga de conectar el componente lógico con graphql, puerto: 1859

**attachment** (rest_connector: perime_comment_ms, perime_api): Se encarga de conectar el componente lógico con graphql, puerto: 5000

 **attachment** (rest_connector: perime_media_ms, perime_api): Se encarga de conectar el componente lógico con graphql, puerto: 3306

**attachment** (rest_connector: perime_pubication_ms, perime_api): Se encarga de conectar el componente lógico con graphql, puerto: 27017

**attachment** (rest_connector: perime_ubication_ms, perime_api): Se encarga de conectar el componente lógico con graphql, puerto: 3306


 **attachment** (graphql_connector: perime_api, graphqlClient): este conector se enlaza con el cliente desde el puerto 3000.


