## 2. Vistas Arquitectónicas

### 2.1. Vista de Descomposición

#### 2.1.1. Representación en Grafo
![Vista grafo](https://trello.com/1/cards/5e76614998d5a0274153f158/attachments/5e953c9b77e96e673ef455ee/previews/download?backingUrl=https%3A%2F%2Ftrello-attachments.s3.amazonaws.com%2F5e72ba9a1407707c8c6498c5%2F5e76614998d5a0274153f158%2F88afa0e3beeabbdd290ce98e9df4411f%2FVistas-Vista_Grafo_.png)

#### 2.1.2. Representación en Cajas

![Vista Caja](https://trello.com/1/cards/5e766149d9dde77c4c40f3b0/attachments/5e953d5280c8aa680c502f10/previews/download?backingUrl=https%3A%2F%2Ftrello-attachments.s3.amazonaws.com%2F5e72ba9a1407707c8c6498c5%2F5e766149d9dde77c4c40f3b0%2F710b27ea78aeaf849a451a0727cdc352%2FVistas-Vista_Cajas.png)

#### 2.1.3. Representación en Sarch

```

decomposition_view ::  
		
	elements {  
		module mapa;  
		module cuenta; 
		module publicaciones; 
		submodule mostrarMapa;  
		submodule actualizarMapa;  
		submodule crearCuenta;  
		submodule leerCuenta; 
		submodule actualizarCuenta;  
		submodule crearPublicacion;  
		submodule leerPublicacion;  
		submodule actualizarPublicacion; 
		submodule eliminarPublicacion; 
		submodule busqueda; 
		submodule comentarios; 
                functionality mostrarMarcadores;  
		functionality mostrarMapaCalor;  
		functionality reubicarResultadoBusqueda;
		functionality registrarse;    
		functionality listarInformacion;  
		functionality autenticacion;  
		functionality modificarInformacion;  
		functionality subirFotoCuenta;
		functionality anadirDescripcion;  
		functionality anadirImagenPublicacion;  
		functionality anadirCaducidad;  
		functionality anadirUbicacion;  
		functionality anadirCategorias;
		functionality anadirPrecio;  
		functionality seleccionarProductoYaExistente;  
		functionality listarPublicacion;  
		functionality obtenerContenidoPublicacion;  
		functionality listarPublicacion;  
		functionality obtenerContenidoPublicacion;  
		functionality editarDescripcion;  
		functionality cambiarImagen; 
		functionality cambiarPrecio;  
		functionality editarFechaCaducidad; 
		functionality borradoManualPublicacion;  
		functionality borradoAutomaticoPublicacion;  
		functionality filtroUbicacion;  
		functionality filtroTienda;  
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
		 
	        f: mostrarMarcadores is_part_of sm: mostrarMapa;  
f: mostrarMapaCalor is_part_of sm: mostrarMapa;  
		f: reubicarResultadoBusqueda is_part_of sm: actualizarMapa;  
		f: registrarse is_part_of sm: crearCuenta;  
		f: listarInformacion is_part_of sm: leerCuenta;  
		f: autenticacion is_part_of sm: leerCuenta;  
		f: modificarInformacion is_part_of sm: actualizarCuenta; 
		f: subirFotoCuenta is_part_of sm: actualizarCuenta; 
		f: anadirDescripcion is_part_of sm: crearPublicacion; 
		f: anadirImagenPublicacion is_part_of sm: crearPublicacion; 
		f: anadirCaducidad is_part_of sm: crearPublicacion; 
		f: anadirUbicacion is_part_of sm: crearPublicacion; 
		f: anadirCategorias is_part_of sm: crearPublicacion; 
f: anadirPrecio is_part_of sm: crearPublicacion; 
		f: seleccionarProductoYaExistente is_part_of sm: crearPublicacion; 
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

###### Módulos

- **MAPA:** Servicio de geolocalización en el planeta a través de una interfaz que simula la tierra.
- **BUSCADOR:** Servicio de filtrado de contenido de publicaciones por N variables.
- **CUENTA:** Servicio de perfiles de usuario únicos para cada nuevo cliente.
- **PUBLICACIONES:** Servicio de plataforma pública de productos.
- **ARCHIVOS:** Servicio de gestión de archivos del sistema.

###### Submódulos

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


- **Es parte de (Is part of):** Relación de contenencia entre un elemento padre y un elemento hijo (módulo - submódulo, módulo - funcionalidad, submódulo - funcionalidad).

### 2.2. Vista de Modelo de Datos

#### 2.2.1. Representación Gráfica.
![Busqueda](https://trello-attachments.s3.amazonaws.com/5e8beb1714b4c36b07c59879/201x294/d5fb556d3e111a37684b8a1cf03ef3c0/Busqueda.png)
![Multimedia](https://trello-attachments.s3.amazonaws.com/5e8beb11601bf4534d013cec/201x186/1ba46445fbd8ee1b65a68ad5a698c796/archivos.png)
![Publicaciones](https://trello-attachments.s3.amazonaws.com/5e8beaf50f1fde15e6a19c17/161x290/d74e278d49f852c74cc17b7d1cb659cf/Publicaciones.png)
![usuario](https://trello-attachments.s3.amazonaws.com/5e8beb01e622db0d1b166054/261x186/f42e288890355790f2d9aea4e13362d3/Usuario.png)
![Comentarios](https://trello-attachments.s3.amazonaws.com/5e8beb194004c93ab04f9f61/201x160/0e076aabb43e1b0693945083dc144d8b/Comentarios.png)
#### 2.2.2. Representación en Sarch.

```

data_model_view :: 
			relational data_model perime_user_db { 
				elements { 
					data_entity user { 
						attributes { 
							int id; 
							string username; 
							string passhash; 
							string address; 
							string email; 
							int cellphone; 
								} 
							} 
							 
						} 
 
						relations { 
						} 
			} 
			 
			relational data_model ubicacion_microservice {  
  
				elements {  
					data_entity ubicacion {  
						attributes {  
							int id_user;   
							string nomb_user;  
							int dir_user;  
							int id_publicacion;  
							string nomb_publicacion;  
							date fecha;    
						}  
					}  
				}  
  
				relations {  
				}  
  
			}  
			 
			relational data_model busqueda_microservice { 
 
				elements { 
					data_entity categoria { 
						attributes { 
							int id; 
							string nombrecategoria; 
							string tipocategoria; 
						} 
					} 
					data_entity producto { 
						attributes { 
							int id; 
							int categoriaid; 
							string nombreproducto; 
							string descripcion;					 
						} 
					} 
				} 
 
				relations { 
					one_to_many (categoria, producto);					 
				} 
 
			} 
			 
			relational data_model multimedia_microservice { 
 
				elements { 
					data_entity multimedia { 
						attributes { 
							int id; 
							int multiable_id; 
							string multiable_type; 
							string multimedia_path; 
							datetime timestamps; 
						} 
					} 
				} 
 
				relations { 
					 
				} 
 
			} 
			 
			nosql data_model publication {  
  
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
        	 
        	nosql data_model publication {  
  
		        elements {  
		  
		            data_entity comments{  
		                attributes {  
		                        int id_comments;  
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
- **Publicación:** Es el Elemento ( _documento en MongoDB_ ) que almacenara las cualidades de un producto el cual el usuario desea vender ó intercambiar mediante nuestra plataforma, también se almacenan en este las indicaciones provistas para realizar la venta o intercambio del producto.
- **Producto:** La entidad productos esta encargada de representar el producto, tiene asociado un nombre de producto como tambien una descripción 
- **Categoria:** La entidad Categoria esta asociada a uno o mas productos. Cada categoria tiene un nombre y tipo. Esta entidad permite realizar filtrados de los productos.
- **Archivos:** La entidad permite trabajar con archivos, esta es consumida por Publicación y por Usuario.
- **Usuario:** La entidad User es la encargada de mantener la información de los usuarios y la permite realizar el login del mismo. Para ello, esta consta de atributos como nombre de usuario, celular, dirección, correo electrónico y contraseña.
- **Ubicacion:** El modelo ubicacion se encarga de llamar las direcciones del usuario, para luego desplegar esta informacion dentro de un mapa. Para ello consta de atributos como, id del usuario, nombre de usuario, direccion del usuario, nombre de la publicacion, id de la publicacion, direccion donde se recoge el producto y la fecha de la publicacion.


### 2.3. Vista de Componentes y Conectores (C&C)

#### 2.3.1. Representación Gráfica

![Vista de Componentes y Conectores (C&C)](https://trello-attachments.s3.amazonaws.com/5e840dde32e1a87fb7895d32/1051x735/c350cd89e69e8850ffbd261a3258698f/Vistas-View_C%26C.png)

#### 2.3.2. Representación en Sarch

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
		component backend perime_publicacion; 
		component backend perime_busqueda; 
		component database perime_publicacion_db; 
		component external perime_map_sdk; 
		component external perime_losprecios_sdk; 
		connector rest_connector; 
		connector database_connector; 
		connector external_connector; 
	} 

	relations { 
		attachment (rest_connector: perime_gui_movil, perime_cuenta); 
		attachment (rest_connector: perime_gui_movil, perime_publicacion); 
		attachment (rest_connector: perime_gui_movil, perime_busqueda); 
		attachment (rest_connector: perime_gui_web, perime_cuenta); 
		attachment (rest_connector: perime_gui_web, perime_publicacion); 
		attachment (rest_connector: perime_gui_web, perime_busqueda); 
		attachment (database_connector: perime_publicacion, perime_publicacion_db); 
		attachment (database_connector: perime_busqueda, perime_publicacion_db); 
		attachment (external_connector: perime_map_sdk, perime_gui_movil); 
		attachment (external_connector: perime_map_sdk, perime_gui_web); 
		attachment (external_connector: perime_map_sdk, perime_busqueda); 
		attachment (external_connector: perime_losprecios_sdk, perime_busqueda); 
	} 

```

#### 2.3.3. Descripción de la Vista (descripción de los elementos y las relaciones de la vista arquitectónica)

Existen cuatro tipos de de componentes. A continuación, la descripción de cada uno de ellos.

- **Frontend:** Interfaces por las que el usuario podrá realizar uso de la aplicación.
- **Backend:** Lógica sobre la cual trabaja el sistema.
- **Database:** Base de datos (relacional o no) donde se almacenarán los datos de la aplicación.
- **External:** Se refiere a componentes de terceros que se utilizarán en el sistema. 



Se presentan cada uno de los componentes y sus conectores junto con una pequeña descripción.



- **Component frontend perime_gui_movil:** funciona para el uso del sistema desde un dispositivo como celular o tablet.
- **Component frontend perime_gui_web:** funciona para el uso del sistema desde un navegador.
- **Component backend perime_cuenta:** realiza las actividades requeridas para administrar la información del usuario.
- **Component backend perime_publicacion:** realiza las actividades requeridas para la presentación del oferente con su respectivo producto.
- **Component backend perime_busqueda:** realiza las consultas necesarias en los datos existentes en la base de datos y en el componente externo losprecios, para alimentar la información que renderiza en la GUI.
- **Component database perime_publicacion_db:** base de datos encargada de almacenar los datos de las ofertas y servir a búsquedas de los productos.
- **Component external perime_map_sdk:** componente del cual se consumirá con el fin de proporcionar una vista con mapa en las interfaces.
- **Component external perime_losprecios_sdk:** componente del cual se obtendrá información de los productos.
- **Connector rest_connector:** conexión rest hacia los componentes de frontend desde los componentes del backend.
- **Connector database_connector:** conexión a las bases de datos desde los componentes en el backend.
- **Connector external_connector:** conexión a los componentes externos para su uso.



Finalmente, se presentan las relaciones de la vista C&C



- **Attachment (rest_connector: perime_gui_movil, perime_cuenta):** relación que permite el intercambio de información entre la interfaz móvil y el componente de cuenta. Esto por medio de rest.
- **Attachment (rest_connector: perime_gui_movil, perime_publicacion):** relación que permite el intercambio de información entre la interfaz móvil y el componente de publicación. Esto por medio de rest.
- **Attachment (rest_connector: perime_gui_movil, perime_busqueda):** relación que permite el intercambio de información entre la interfaz móvil y el componente de búsqueda. Esto por medio de rest.
- **Attachment (rest_connector: perime_gui_web, perime_cuenta):** relación que permite el intercambio de información entre la interfaz web y el componente de cuenta. Esto por medio de rest.
- **Attachment (rest_connector: perime_gui_web, perime_publicacion):** relación que permite el intercambio de información entre la interfaz web y el componente de publicación. Esto por medio de rest.
- **Attachment (rest_connector: perime_gui_web, perime_busqueda):** relación que permite el intercambio de información entre la interfaz webl y el componente de búsqueda. Esto por medio de rest.
- **Attachment (database_connector: perime_publicacion,perime_publicacion_db):** relación que permite las operaciones CRUD referentes a la publicación en la base de datos “publicacion_db”.
- **Attachment (database_connector: perime_busqueda, perime_publicacion_db):** relación que permite las operaciones CRUD referentes a la búsqueda en la base de datos “publicacion_db”.
- **Attachment (external_connector: perime_map_sdk, perime_gui_movil):** relación que permite usar mapas en la interfaz móvil.
- **Attachment (external_connector: perime_map_sdk, perime_gui_web):** relación que permite usar mapas en la interfaz web  de los clientes.
- **Attachment (external_connector: perime_map_sdk, perime_busqueda):** relación que permite integrar las búsquedas en los mapas.
- **Attachment (external_connector: perime_losprecios_sdk, perime_busqueda):** relación que permite usar la informacion de la pagina web *losprecios.co* acerca de los productos y sus caracteristicas.