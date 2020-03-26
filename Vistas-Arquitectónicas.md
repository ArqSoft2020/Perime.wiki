## 2. Vistas Arquitectónicas

### 2.1. Vista de Descomposición

#### 2.1.1. Representación en Grafo

![Vistas-Vista Grafo ](https://trello-attachments.s3.amazonaws.com/5e72ba9a1407707c8c6498c5/5e76614998d5a0274153f158/125169ffe738e386b148ab300a642b8e/Vistas-Vista_Grafo_.png)

#### 2.1.2. Representación en Cajas

![Vista Caja](https://trello-attachments.s3.amazonaws.com/5e72ba9a1407707c8c6498c5/5e766149d9dde77c4c40f3b0/e7952c5bd41018b64f438d2c16d4bda7/Vistas-Vista_Cajas.jpg)

#### 2.1.3. Representación en Sarch

```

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
                f: filtroTipoProducto is_part_of sm: crearFiltro;  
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
	
```



#### 2.1.4. Descripción de la Vista:
##### 1. Elementos

###### Módulos

- **CHATS:** Servicio de mensajería instantánea para permitir la comunicación entre compradores y vendedores.
- **MAPA:** Servicio de geolocalización en el planeta a través de una interfaz que simula la tierra.
- **BUSCADOR:** Servicio de filtrado de contenido de publicaciones por N variables.
- **CUENTA:** Servicio de perfiles de usuario únicos para cada nuevo cliente.
- **PUBLICACIONES:** Servicio de plataforma pública de productos

###### Submódulos

- **CREAR CHAT:** Se realizan las configuraciones necesarias entre 2 clientes y el servidor para abrir un canal de comunicación.
- **LEER CHAT:**  Se realiza una petición que permita obtener toda la información de un canal de comunicación entre 2 clientes.
- **ACTUALIZAR CHAT:** Se realiza un cambio de estado en uno de los canales de comunicación a uno de notificación.
- **ELIMINAR CHAT:** Acción de Borrar los datos completos de uno de los canales de comunicación.

- **MOSTRAR MAPA:** Se realiza una representación gráfica simplificada de un área geográfica sobre el cual se sitúan marcadores para representar la ubicación de los productos.
- **ACTUALIZAR MAPA:** Se realiza la reubicación de todos los marcadores, el coloreado de las zonas con alta incidencia de marcadores en la representación de el área geográfica que es visualizada el usuario.

- **CREAR FILTRO:** Selecciona un conjunto de publicaciones a partir del cumplimiento de N variables.

- **CREAR CUENTA:** Prepara un perfil de usuario para un cliente dentro del sistema.
- **LEER CUENTA:** Realiza una petición para obtener toda la información de un perfil de usuario específico.
- **ACTUALIZAR CUENTA:** Realiza una petición para modificar una variable de una cuenta de usuario específica.

- **CREAR PUBLICACIÓN:** Prepara un esquema para la creación de un producto dentro del sistema.
- **LEER PUBLICACIÓN:** Realiza una petición para obtener toda la información de un producto específico.
- **ACTUALIZAR PUBLICACIÓN:** Se realiza una petición para modificar un campo de información de un producto específico.
- **ELIMINAR PUBLICACIÓN:** Acción de Borrar los datos completos de un producto dentro del sistema.

###### Funcionalidades

- **Enviar Texto:** Mandar cadenas de texto por un canal de comunicación entre dos clientes.
- **Eliminar Texto:** Borrar una Cadena de caracteres enviada por un canal de comunicación entre dos clientes.
- **Subir Foto:** Enviar Archivo de tipo Imagen por un canal de comunicación entre dos clientes.

- **Listar Conversación:** Muestra todos los canales de comunicación creados por el cliente actual.
- **Obtener Contenido Conversación:** Realizar una petición para obtener toda la información de un canal de comunicación del cliente actual.

- **Notificar Mensaje:** Refrescar la interfaz gráfica para alertar de un nuevo mensaje entrante al canal de comunicación de un cliente.

- **Borrado Manual Conversación:** Eliminado de un canal de comunicación mediante un botón desde la interfaz gráfica.
- **Borrado Automático Conversación:** Eliminado de un canal de comunicación de manera inmediata disparado después de validarse una compra.

- **Mostrar Marcadores:** Ubicar figuras en el Mapa que representan la ubicación de un producto asociado a una publicación.
- **Mostrar Mapa de Calor:** Colorear en el mapa zonas de alta proliferación de marcadores con un color de una tonalidad mas alta y en zonas de baja proliferación con un color de una tonalidad baja.
- **Reubicar Resultado de Búsqueda:** Actualizar Marcadores o puntos de calor en tiempo Real.

- **Filtro Ubicacion:** Obtener publicaciones específicas mediante la variable ubicación a través de un formulario.
- **Filtro Tiendas:** Obtener publicaciones específicas asociadas directamente a una tienda.
- **Filtro Tipo de Productos:** Obtener publicaciones coincidentes respecto a la categoría de la publicación que se busca.

- **Registrarse:** Proceso de obtención de información, verificación y construcción de un perfil de usuario.

- **Listar Configuraciones:** Mostrar todos los ítems de configuración disponibles para un perfil de usuario.
- **Listar Información:** Mostrar todos los datos básicos de un perfil de usuario al publico.
- **Autenticarse:** Realizar una petición para obtener un token de autenticación el cual le permita acceder a su información mediante la validación de un correo electronico y una contraseña.

- **Modificar Información usuario:** Realizar una petición para modificar un campo específico del perfil de usuario de un cliente.
- **Subir Foto Cuenta:** Realizar el cambio de la Imagen de su perfil de usuario realizando la carga de dicha imagen mediante un formulario.

- **Añadir Descripción:** Introducir una descripción detallada de un producto que se va a publicar mediante un campo de texto espacioso.
- **Añadir Imagen Publicación:** Introducir una Imagen de un producto que se va a publicar mediante un campo de archivos.
- **Añadir Caducidad:** Introducir una fecha límite de consumo de un producto que se va a publicar mediante un campo de fecha.
- **Añadir Ubicación:** Introducir unas coordenadas de un producto que se va a publicar mediante el mapa.
- **Añadir Categorías:** Introducir una etiqueta para un producto que se va a publicar mediante un selector.
- **Seleccionar Producto Ya existente:** Campo donde se pueden seleccionar productos previos en el que ya está la descripción y detalle del producto a subir, con esto se puede evitar tener que buscar la especificación del producto que publique.

- **Listar Publicación:** Consultar las publicaciones creadas por el usuario, donde se muestra ubicación, imagen y descripción
- **Obtener Contenido Publicación:** Realizar una petición que obtenga toda la información de una publicación específica.



- **Editar Descripción:** Actualizar Campo Descripción de una publicación para cambiar la información de la publicidad, ya antes subida.
- **Cambiar Imagen:** Actualizar el archivo de imagen que representa el producto publicado.
- **Cambiar Precio:** Actualizar el valor numérico de costo del producto publicado
- **Editar Fecha Caducidad:** Actualizar campo para la fecha de vencimiento del producto.

- **Borrado Manual de publicación:** Eliminado completo de una publicación sobre un producto a través de un botón desde la interfaz gráfica.
- **Borrado Automático de publicación:** Eliminado completo de una publicación sobre un producto de inmediato disparado por haberse concretado una compra (si está habilitado en la configuración)

##### 2. Relaciones

- **Es parte de (Is part of):** Relación de contenencia entre un elemento padre y un elemento hijo (módulo - submódulo, módulo - funcionalidad, submódulo - funcionalidad).

### 2.2. Vista de Componentes y Conectores (C&C)

#### 2.2.1. Representación Gráfica

![Vista de Componentes y Conectores (C&C)](https://trello-attachments.s3.amazonaws.com/5e76614ad41ae3431ef388c9/1051x734/35fe603fcf4c68080da3face9b7953db/Vistas-View_C%26C.png)

#### 2.2.2. Representación en Sarch

```
	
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

```

#### 2.2.3. Descripción de la Vista (descripción de los elementos y las relaciones de la vista arquitectónica)

Existen cuatro tipos de de componentes. A continuación, la descripción de cada uno de ellos.

- **Frontend:** Interfaces por las que el usuario podrá realizar uso de la aplicación.
- **Backend:** Lógica sobre la cual trabaja el sistema.
- **Database:** Base de datos (relacional o no) donde se almacenarán los datos de la aplicación.
- **External:** Se refiere a componentes de terceros que se utilizarán en el sistema. 



Se presentan cada uno de los componentes y sus conectores junto con una pequeña descripción.



- **Component frontend perime_gui_movil:** funciona para el uso del sistema desde un dispositivo como celular o tablet.
- **Component frontend perime_gui_web:** funciona para el uso del sistema desde un navegador.
- **Component backend perime_cuenta:** realiza las actividades requeridas para administrar la información del usuario.
- **Component backend perime_chat:** realiza las actividades requeridas para la comunicación entre el oferente y el interesado (medio de comunicación).
- **Component backend perime_publicacion:** realiza las actividades requeridas para la presentación del oferente con su respectivo producto.
- **Component backend perime_busqueda:** realiza las consultas necesarias en los datos existentes en la base de datos y en el componente externo losprecios, para alimentar la información que renderiza en la GUI.
- **Component database perime_cuenta_chat_db:** base de datos encargada de almacenar los datos de las cuentas de los usuarios, así como de los chats entre los usuarios.
- **Component database perime_publicacion_db:** base de datos encargada de almacenar los datos de las ofertas y servir a búsquedas de los productos.
- **Component external perime_map_sdk:** componente del cual se consumirá con el fin de proporcionar una vista con mapa en las interfaces.
- **Component external perime_losprecios_sdk:** componente del cual se obtendrá información de los productos.
- **Connector rest_connector:** conexión rest hacia los componentes de frontend desde los componentes del backend.
- **Connector database_connector:** conexión a las bases de datos desde los componentes en el backend.
- **Connector external_connector:** conexión a los componentes externos para su uso.



Finalmente, se presentan las relaciones de la vista C&C



- **Attachment (rest_connector: perime_gui_movil, perime_cuenta):** relación que permite el intercambio de información entre la interfaz móvil y el componente de cuenta. Esto por medio de rest.
- **Attachment (rest_connector: perime_gui_movil, perime_chat):** relación que permite el intercambio de información entre la interfaz móvil y el componente de chat. Esto por medio de rest.
- **Attachment (rest_connector: perime_gui_movil, perime_publicacion):** relación que permite el intercambio de información entre la interfaz móvil y el componente de publicación. Esto por medio de rest.
- **Attachment (rest_connector: perime_gui_movil, perime_busqueda):** relación que permite el intercambio de información entre la interfaz móvil y el componente de búsqueda. Esto por medio de rest.
- **Attachment (rest_connector: perime_gui_web, perime_cuenta):** relación que permite el intercambio de información entre la interfaz web y el componente de cuenta. Esto por medio de rest.
- **Attachment (rest_connector: perime_gui_web, perime_chat):** relación que permite el intercambio de información entre la interfaz web y el componente de chat. Esto por medio de rest.
- **Attachment (rest_connector: perime_gui_web, perime_publicacion):** relación que permite el intercambio de información entre la interfaz web y el componente de publicación. Esto por medio de rest.
- **Attachment (rest_connector: perime_gui_web, perime_busqueda):** relación que permite el intercambio de información entre la interfaz webl y el componente de búsqueda. Esto por medio de rest.
- **Attachment (database_connector: perime_cuenta, perime_cuenta_chat_db):** relación que permite las operaciones CRUD referentes a la cuenta en la base de datos “cuenta_chat_db”.
- **Attachment (database_connector: perime_chat, perime_cuenta_chat_db):** relación que permite las operaciones CRUD referentes al chat en la base de datos “cuenta_chat_db”.
- **Attachment (database_connector: perime_publicacion,perime_publicacion_db):** relación que permite las operaciones CRUD referentes a la publicación en la base de datos “publicacion_db”.
- **Attachment (database_connector: perime_busqueda, perime_publicacion_db):** relación que permite las operaciones CRUD referentes a la búsqueda en la base de datos “publicacion_db”.
- **Attachment (external_connector: perime_map_sdk, perime_gui_movil):** relación que permite usar mapas en la interfaz móvil.
- **Attachment (external_connector: perime_map_sdk, perime_gui_web):** relación que permite usar mapas en la interfaz web.
- **Attachment (external_connector: perime_map_sdk, perime_busqueda):** relación que permite integrar las búsquedas en los mapas.
- **Attachment (external_connector: perime_losprecios_sdk, perime_busqueda):** relación que permite usar la informacion de la pagina web *losprecios.co* acerca de los productos y sus caracteristicas.