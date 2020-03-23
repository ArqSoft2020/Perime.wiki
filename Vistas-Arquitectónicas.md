## 2. Vistas Arquitectónicas

### 2.1. Vista de Descomposición

#### 2.1.1. Representación en Grafo

![Vistas-Vista Grafo ](https://user-images.githubusercontent.com/32028541/77270561-481ea800-6c7a-11ea-886d-de649596ee97.png)

#### 2.1.2. Representación en Cajas

![Vista Caja](https://trello-attachments.s3.amazonaws.com/5e72ba9a1407707c8c6498c5/5e766149d9dde77c4c40f3b0/e7952c5bd41018b64f438d2c16d4bda7/Vistas-Vista_Cajas.jpg)

#### 2.1.3. Representación en Sarch

architecture {  
	  
	software_system: ProduitPerime;  
	author: Macorreag_Kavanegasm_Luaavilagu_Miagomez_Cfpinedao_Daandradec;
	  
	architectural_views {  
		  
		decomposition_view ::  
			  
			elements {  
				module chats;  
				module mapa;  
				module buscador; 
				module cuenta; 
				module publicaciones; 
				submodule crearChat;  
				submodule leerChat;  
				submodule actualizarChat;  
				submodule eliminarChat;  
				submodule mostrarMapa;  
				submodule actualizarMapa;  
				submodule crearCuenta;  
				submodule crearFiltro;  
				submodule leerCuenta; 
				submodule actualizarCuenta;  
				submodule crearPublicacion;  
				submodule leerPublicacion;  
				submodule actualizarPublicacion; 
				submodule eliminarPublicacion; 
				functionality eliminarTexto;  
				functionality enviarTexto;  
				functionality subirFoto;  
				functionality listarConversaciones;  
				functionality obtenerContenidoConversacion;  
				functionality notificarMensaje;  
				functionality borradoManualConversacion;  
				functionality borradoAutomaticoConversacion;  
				functionality mostrarMarcadores;  
				functionality mostrarMapaCalor;  
				functionality reubicarResultadoBusqueda;  
				functionality filtroUbicacion;  
				functionality filtroTienda;  
				functionality filtroTipoProducto;  
				functionality registrarse;  
				functionality listarConfiguraciones;  
				functionality listarInformacion;  
				functionality autenticacion;  
				functionality modificarInformacion;  
				functionality subirFotoCuenta;  
				functionality anadirDescripcion;  
				functionality anadirImagenPublicacion;  
				functionality anadirCaducidad;  
				functionality anadirUbicacion;  
				functionality anadirCategorias;  
				functionality seleccionarProductoYaExistente;  
				functionality listarPublicacion;  
				functionality obtenerContenidoPublicacion;  
				functionality editarDescripcion;  
				functionality cambiarImagen; 
				functionality cambiarPrecio;  
				functionality editarFechaCaducidad; 
				functionality borradoManualPublicacion;  
				functionality borradoAutomaticoPublicacion;  
 
			}  
			  
			relations {  
				sm: crearChat is_part_of m: chats;  
				sm: leerChat is_part_of m: chats;  
				sm: actualizarChat is_part_of m: chats;   
				sm: eliminarChat is_part_of m: chats;   
				sm: mostrarMapa is_part_of m: mapa;  
				sm: actualizarMapa is_part_of m: mapa;  
				sm: crearFiltro is_part_of m: buscador;  
				sm: crearCuenta is_part_of m: cuenta;  
				sm: leerCuenta is_part_of m: cuenta; 
				sm: actualizarCuenta is_part_of m: cuenta; 
				sm: crearPublicacion is_part_of m: publicaciones;  
				sm: leerPublicacion is_part_of m: publicaciones; 
				sm: actualizarPublicacion is_part_of m: publicaciones;  
				sm: eliminarPublicacion is_part_of m: publicaciones; 				 
				f: eliminarTexto is_part_of sm: crearChat;  
				f: enviarTexto is_part_of sm: crearChat;  
				f: subirFoto is_part_of sm: crearChat;  
				f: listarConversaciones is_part_of sm: leerChat;  
				f: obtenerContenidoConversacion is_part_of sm: leerChat; 
				f: notificarMensaje is_part_of sm: actualizarChat;  
				f: borradoManualConversacion is_part_of sm: eliminarChat;  
				f: borradoAutomaticoConversacion is_part_of sm: eliminarChat;  
				f: mostrarMarcadores is_part_of sm: mostrarMapa;  
				f: reubicarResultadoBusqueda is_part_of sm: actualizarMapa;  
				f: filtroUbicacion is_part_of sm: crearFiltro;  
				f: filtroTienda is_part_of sm: crearFiltro;  
				f: registrarse is_part_of sm: crearCuenta;  
				f: listarConfiguraciones is_part_of sm: leerCuenta;   
				f: listarInformacion is_part_of sm: leerCuenta;  
				f: autenticacion is_part_of sm: leerCuenta;  
				f: modificarInformacion is_part_of sm: actualizarCuenta; 
				f: subirFotoCuenta is_part_of sm: actualizarCuenta; 
				f: anadirDescripcion is_part_of sm: crearPublicacion; 
				f: anadirImagenPublicacion is_part_of sm: crearPublicacion; 
				f: anadirCaducidad is_part_of sm: crearPublicacion; 
				f: anadirUbicacion is_part_of sm: crearPublicacion; 
				f: anadirCategorias is_part_of sm: crearPublicacion; 
				f: seleccionarProductoYaExistente is_part_of sm: crearPublicacion; 
				f: listarPublicacion is_part_of sm: leerPublicacion; 
				f: obtenerContenidoPublicacion is_part_of sm: leerPublicacion; 
				f: editarDescripcion is_part_of sm: actualizarPublicacion; 
				f: cambiarImagen is_part_of sm: actualizarPublicacion; 
				f: cambiarPrecio is_part_of sm: actualizarPublicacion; 
				f: editarFechaCaducidad is_part_of sm: actualizarPublicacion; 
				f: borradoManualPublicacion is_part_of sm: eliminarPublicacion; 
				f: borradoAutomaticoPublicacion is_part_of sm: eliminarPublicacion; 
			}  
		::		  
	}  
}  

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
![Vista de Componentes y Conectores (C&C)](https://trello-attachments.s3.amazonaws.com/5e76614ad41ae3431ef388c9/1051x734/35fe603fcf4c68080da3face9b7953db/Vistas-View_C%26C.png)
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
             frontend;
             backend;
             database;
             external; 
                }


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
- Attachment (external_connector: perime_losprecios_sdk, perime_busqueda): relación que permite usar la informacion de la pagina web *losprecios.co* acerca de los productos.