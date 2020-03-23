## 2. Vistas Arquitectónicas

### 2.1. Vista de Descomposición

#### 2.1.1. Representación en Grafo

![Vistas-Vista Grafo ](https://user-images.githubusercontent.com/32028541/77270561-481ea800-6c7a-11ea-886d-de649596ee97.png)

#### 2.1.2. Representación en Cajas

#### 2.1.3. Representación en Sarch

#### 2.1.4. Descripción de la Vista:

Existen cuatro tipos de de componentes. A continuación, la descripción de cada uno de ellos.

- Frontend: Interfaces por las que el usuario podrá realizar uso de la aplicación.
- Backend: Lógica sobre la cual trabaja el sistema.
- Database: Base de datos (relacional o no) donde se almacenarán los datos de la aplicación.
- External: Se refiere a componentes de terceros que se utilizarán en el sistema. 



Se presentan cada uno de los componentes y sus conectores junto con una pequeña descripción.



- Component frontend perime_gui_movil: funciona para el uso del sistema desde un dispositivo móvil.
- Component frontend perime_gui_web: funciona para el uso del sistema desde un navegador.
- Component backend perime_cuenta: realiza las actividades requeridas en cuanto a la cuenta del usuario.
- Component backend perime_chat: realiza las actividades requeridas para la comunicación entre el oferente y el interesado (medio de comunicación).
- Component backend perime_publicacion: realiza las actividades requeridas para la presentación del oferente con su respectivo producto.
- Component backend perime_busqueda: realiza las búsquedas necesarias en la base de datos y en el componente de precios.
- Component database perime_cuenta_chat_db: base de datos encargada de almacenar los datos de las cuentas de los usuario, así como de los chats entre los usuarios.
- Component database perime_publicacion_db: base de datos encargada de almacenar los datos de las publicaciones y servir a búsquedas de los productos.
- Component external perime_map_sdk: componente del cual se consumirá con el fin de proporcionar una vista con mapa en las interfaces.
- Component external perime_losprecios_sdk: componente del cual se obtendrá información de los productos.
- Connector rest_connector: conexión rest hacia los componentes de frontend desde los componentes del backend.
- Connector database_connector: conexión a las bases de datos desde los componentes en el backend.
- Connector external_connector: conexión a los componentes externos para su uso.



Finalmente, se presentan las relaciones de la vista C&C



- Attachment (rest_connector: perime_gui_movil, perime_cuenta): relación que permite el intercambio de información entre la interfaz móvil y el componente de cuenta. Esto por medio de rest.
- Attachment (rest_connector: perime_gui_movil, perime_chat): relación que permite el intercambio de información entre la interfaz móvil y el componente de chat. Esto por medio de rest.
- Attachment (rest_connector: perime_gui_movil, perime_publicacion): relación que permite el intercambio de información entre la interfaz móvil y el componente de publicación. Esto por medio de rest.
- Attachment (rest_connector: perime_gui_movil, perime_busqueda): relación que permite el intercambio de información entre la interfaz móvil y el componente de búsqueda. Esto por medio de rest.
- Attachment (rest_connector: perime_gui_web, perime_cuenta): relación que permite el intercambio de información entre la interfaz web y el componente de cuenta. Esto por medio de rest.
- Attachment (rest_connector: perime_gui_web, perime_chat): relación que permite el intercambio de información entre la interfaz web y el componente de chat. Esto por medio de rest.
- Attachment (rest_connector: perime_gui_web, perime_publicacion): relación que permite el intercambio de información entre la interfaz web y el componente de publicación. Esto por medio de rest.
- Attachment (rest_connector: perime_gui_web, perime_busqueda): relación que permite el intercambio de información entre la interfaz webl y el componente de búsqueda. Esto por medio de rest.
- Attachment (database_connector: perime_cuenta, perime_cuenta_chat_db): relación que permite las operaciones CRUD referentes a la cuenta en la base de datos “cuenta_chat_db”.
- Attachment (database_connector: perime_chat, perime_cuenta_chat_db): relación que permite las operaciones CRUD referentes al chat en la base de datos “cuenta_chat_db”.
- Attachment (database_connector: perime_publicacion,perime_publicacion_db): relación que permite las operaciones CRUD referentes a la publicación en la base de datos “publicacion_db”.
- Attachment (database_connector: perime_busqueda, perime_publicacion_db): relación que permite las operaciones CRUD referentes a la búsqueda en la base de datos “publicacion_db”.
- Attachment (external_connector: perime_map_sdk, perime_gui_movil): relación que permite usar mapas en la interfaz móvil.
- Attachment (external_connector: perime_map_sdk, perime_gui_web): relación que permite usar mapas en la interfaz web.
- Attachment (external_connector: perime_map_sdk, perime_busqueda): relación que permite integrar las búsquedas en los mapas.
- Attachment (external_connector: perime_losprecios_sdk, perime_busqueda): relación que permite usar los datos de *precios.com* acerca de los productos.
### 2.2. Vista de Componentes y Conectores (C&C)

#### 2.2.1. Representación Gráfica
![[Vista de Componentes y Conectores (C&C)] 2.2.1. Representación Gráfica]![](https://trello-attachments.s3.amazonaws.com/5e76614ad41ae3431ef388c9/1051x734/35fe603fcf4c68080da3face9b7953db/Vistas-View_C%26C.png)
#### 2.2.2. Representación en Sarch

	:: 
 
	component_and_connector_view :: 
 
		elements { 
			component_types { 
				frontend; 
				backend; 
				database; 
				external; 
			} 
			component frontend perime_gui_movil; 
			component frontend perime_gui_web; 
			component backend perime_cuenta; 
			component backend perime_chat; 
			component backend perime_publicacion; 
			component backend perime_busqueda; 
			component database perime_cuenta_chat_db; 
			component database perime_publicacion_db; 
			component external perime_map_sdk; 
			component external perime_losprecios_sdk; 
			connector rest_connector; 
			connector database_connector; 
			connector external_connector; 
		} 
 
		relations { 
			attachment (rest_connector: perime_gui_movil, perime_cuenta); 
			attachment (rest_connector: perime_gui_movil, perime_chat); 
			attachment (rest_connector: perime_gui_movil, perime_publicacion); 
			attachment (rest_connector: perime_gui_movil, perime_busqueda); 
			attachment (rest_connector: perime_gui_web, perime_cuenta); 
			attachment (rest_connector: perime_gui_web, perime_chat); 
			attachment (rest_connector: perime_gui_web, perime_publicacion); 
			attachment (rest_connector: perime_gui_web, perime_busqueda); 
			attachment (database_connector: perime_cuenta, perime_cuenta_chat_db); 
			attachment (database_connector: perime_chat, perime_cuenta_chat_db); 
			attachment (database_connector: perime_publicacion, perime_publicacion_db); 
			attachment (database_connector: perime_busqueda, perime_publicacion_db); 
			attachment (external_connector: perime_map_sdk, perime_gui_movil); 
			attachment (external_connector: perime_map_sdk, perime_gui_web); 
			attachment (external_connector: perime_map_sdk, perime_busqueda); 
			attachment (external_connector: perime_losprecios_sdk, perime_busqueda); 
		} 
	:: 

#### 2.2.3. Descripción de la Vista (descripción de los elementos y las relaciones de la vista arquitectónica)

component_types {

​           frontend;

​           backend;

​           database;

​           external;

​         }



Existen cuatro tipos de de componentes. A continuación, la descripción de cada uno de ellos.

- Frontend: Interfaces por las que el usuario podrá realizar uso de la aplicación.
- Backend: Lógica sobre la cual trabaja el sistema.
- Database: Base de datos (relacional o no) donde se almacenarán los datos de la aplicación.
- External: Se refiere a componentes de terceros que se utilizarán en el sistema. 



Se presentan cada uno de los componentes y sus conectores junto con una pequeña descripción.



- Component frontend perime_gui_movil: funciona para el uso del sistema desde un dispositivo móvil.
- Component frontend perime_gui_web: funciona para el uso del sistema desde un navegador.
- Component backend perime_cuenta: realiza las actividades requeridas en cuanto a la cuenta del usuario.
- Component backend perime_chat: realiza las actividades requeridas para la comunicación entre el oferente y el interesado (medio de comunicación).
- Component backend perime_publicacion: realiza las actividades requeridas para la presentación del oferente con su respectivo producto.
- Component backend perime_busqueda: realiza las búsquedas necesarias en la base de datos y en el componente de precios.
- Component database perime_cuenta_chat_db: base de datos encargada de almacenar los datos de las cuentas de los usuario, así como de los chats entre los usuarios.
- Component database perime_publicacion_db: base de datos encargada de almacenar los datos de las publicaciones y servir a búsquedas de los productos.
- Component external perime_map_sdk: componente del cual se consumirá con el fin de proporcionar una vista con mapa en las interfaces.
- Component external perime_losprecios_sdk: componente del cual se obtendrá información de los productos.
- Connector rest_connector: conexión rest hacia los componentes de frontend desde los componentes del backend.
- Connector database_connector: conexión a las bases de datos desde los componentes en el backend.
- Connector external_connector: conexión a los componentes externos para su uso.



Finalmente, se presentan las relaciones de la vista C&C



- Attachment (rest_connector: perime_gui_movil, perime_cuenta): relación que permite el intercambio de información entre la interfaz móvil y el componente de cuenta. Esto por medio de rest.
- Attachment (rest_connector: perime_gui_movil, perime_chat): relación que permite el intercambio de información entre la interfaz móvil y el componente de chat. Esto por medio de rest.
- Attachment (rest_connector: perime_gui_movil, perime_publicacion): relación que permite el intercambio de información entre la interfaz móvil y el componente de publicación. Esto por medio de rest.
- Attachment (rest_connector: perime_gui_movil, perime_busqueda): relación que permite el intercambio de información entre la interfaz móvil y el componente de búsqueda. Esto por medio de rest.
- Attachment (rest_connector: perime_gui_web, perime_cuenta): relación que permite el intercambio de información entre la interfaz web y el componente de cuenta. Esto por medio de rest.
- Attachment (rest_connector: perime_gui_web, perime_chat): relación que permite el intercambio de información entre la interfaz web y el componente de chat. Esto por medio de rest.
- Attachment (rest_connector: perime_gui_web, perime_publicacion): relación que permite el intercambio de información entre la interfaz web y el componente de publicación. Esto por medio de rest.
- Attachment (rest_connector: perime_gui_web, perime_busqueda): relación que permite el intercambio de información entre la interfaz webl y el componente de búsqueda. Esto por medio de rest.
- Attachment (database_connector: perime_cuenta, perime_cuenta_chat_db): relación que permite las operaciones CRUD referentes a la cuenta en la base de datos “cuenta_chat_db”.
- Attachment (database_connector: perime_chat, perime_cuenta_chat_db): relación que permite las operaciones CRUD referentes al chat en la base de datos “cuenta_chat_db”.
- Attachment (database_connector: perime_publicacion,perime_publicacion_db): relación que permite las operaciones CRUD referentes a la publicación en la base de datos “publicacion_db”.
- Attachment (database_connector: perime_busqueda, perime_publicacion_db): relación que permite las operaciones CRUD referentes a la búsqueda en la base de datos “publicacion_db”.
- Attachment (external_connector: perime_map_sdk, perime_gui_movil): relación que permite usar mapas en la interfaz móvil.
- Attachment (external_connector: perime_map_sdk, perime_gui_web): relación que permite usar mapas en la interfaz web.
- Attachment (external_connector: perime_map_sdk, perime_busqueda): relación que permite integrar las búsquedas en los mapas.
- Attachment (external_connector: perime_losprecios_sdk, perime_busqueda): relación que permite usar los datos de *precios.com* acerca de los productos.