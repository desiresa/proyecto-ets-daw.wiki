# Diagrama de Casos de Uso de Gestor DD
<div align='center'>
Este es el diagrama de casos de uso

![Diagrama caso de uso](https://github.com/desiresa/proyecto-ets-daw/blob/main/imagenes/diagrama-caso-gestordd-es.png)
</div>

# **Índice**

1. [Introducción](#id1)
2. [Descripción](#id2)
3. [Especificación de actores](#id3)
   - [Administrador](#id3.2)
4. [Especificación de casos de uso](#id4)
   - [Login](#id4.1)
   - [Gestion](#id4.0)
   - [Gestionar Productos](#id4.2)
      - [Modificar](#id4.3)
      - [Eliminar](#id4.4)
      - [Añadir](#id4.5)
      - [Consultar](#id4.6)
   - [Gestionar Proveedores](#id5)
      - [Añadir](#id5.1)
      - [Eliminar](#id5.2)
      - [Consultar](#id5.3)
      - [Estadísticas](#id5.4)
      - [Modificar](#id5.5)
   - [Gestionar Pedidos](#id6)
      - [Modificar](#id6.1)
      - [Eliminar](#id6.2)
      - [Añadir](#id6.3)
      - [Consultar](#id6.4)

<div align='justify'>

## Introducción<a name="id1"></a>
El presente documento especifica el diagrama de casos de uso de una aplicación que pasará a ser el gestor de almacén de la empresa. Su nombre será GESTOR DD y tendrá como objetivo registrar productos en el almacén, acceder a ellos y a su ubicación.

## Descripción<a name="id2"></a>
Se desea diseñar una aplicación para la gestión del almacén de un taller mecánico. En este programa, el dueño del taller (actuando con privilegios de administrador) registra una serie de productos, así como modificar su precio, consultar la cantidad disponible y eliminarlos. Previamente deberá identificarse con su cuenta.

El **taller** se identificará por un identificador (en este caso el CIF de la empresa), nombre, dirección y teléfono. 

Los **productos** se caracterizan por un código, nombre, descripción, cantidad disponible, precio de coste, precio de venta (con IGIC) e identificador del proveedor. Además del código del almacén, que nos indicará dónde encontrar el producto.

Con todo lo anteriormente nombrado, un **proveedor** proporciona repuestos para diferentes vehículos. La información que se desea almacenar por cada proveedor es el identificador (en este caso su CIF), nombre, dirección y teléfono.

En lo que respecta a los **pedidos**, estos tendrán un código de pedido, el identificador del proveedor, el identificador del producto, la fecha de la realización del pedido y cantidad. Un pedido puede tener uno o más productos diferentes.

A la hora de las entregas de las mercancías, los proveedores incluirán un **albarán** con todos los detalles del pedido. Este contará con una sección con el CIF, nombre y dirección del proveedor; número de albarán y fecha de emisión; el nombre del taller, su CIF, su dirección; el código del producto, nombre, cantidad del mismo, precio unitario, subtotal, precio total con IGIC y precio total del albarán.

## Especificación de actores<a name="id3"></a>

### Administrador<a name="id3.2"></a>

| Actor | Administrador |
| --- | --- |
| Descripción  | Podrá subir, registrar y consultar, productos, proveedores y pedidos |
| Características |  |
| Relaciones |  |
| Referencias | Login, Gestionar → Producto(modificar, eliminar, añadir, consultar), Pedidos(modificar, eliminar, añadir, consultar) Proveedores (añadir, eliminar, consultar, estadísticas) |
| Notas |  |
| Autor | Juan Diego Mesa Álvarez, Desiré Sánchez Álvarez |
| Fecha | 02/03/2022 |

| Atributo |  |  |
| --- | --- | --- |
| ID  | CIF de la empresa | String |
| Nombre | Nombre del administrador de la aplicacion | String |
| Dirección  | Dirección del administrador | String |
| Correo | Correo del administrador | String |

## Especificación de casos de uso<a name="id4"></a>

### Login <a name="id4.1"></a>

| Casos de Uso CU | Login |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Administrador |
| Descripción | El administrador deberá iniciar sesión |
| Flujo básico | El administrador deberá introducir sus datos |
| Pre-condiciones |  |
| Post-condiciones | Gestionar productos, Gestionar proveedores, Gestionar pedidos |
| Requerimientos |  |
| Notas |  |
| Autor | Juan Diego Mesa Álvarez, Desiré Sánchez Álvarez |
| Fecha | 24/04/2022 |

### Gestionar <a name="id4.0"></a>

| Casos de Uso CU | Login |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Administrador |
| Descripción | El administrador podrá gestionar los productos, proveedores y pedidos |
| Flujo básico | El administrador se hará cargo de gestionar productos, proveedores y pedidos |
| Pre-condiciones | Login |
| Post-condiciones | Productos (Modificar, Eliminar, Añadir, Consultar), Pedidos(Modificar, Eliminar, Añadir, Consultar), Proveedores(Añadir, Eliminar, Consultar, Estadísticas, Modificar)  |
| Requerimientos |  |
| Notas |  |
| Autor | Juan Diego Mesa Álvarez, Desiré Sánchez Álvarez |
| Fecha | 24/04/2022 |

### Gestionar Productos<a name="id4.2"></a>

| Casos de Uso CU | Gestionar Productos |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Administrador |
| Descripción | El administrador podrá gestionar los productos |
| Flujo básico | El administrador se hará cargo de gestionar los productos |
| Pre-condiciones |  |
| Post-condiciones | Productos (Añadir, Eliminar, Consultar, Modificar) |
| Requerimientos |  |
| Notas |  |
| Autor | Juan Diego Mesa Álvarez, Desiré Sánchez Álvarez |
| Fecha | 24/04/2022 |

### Modificar<a name="id4.3"></a>

| Casos de Uso CU | Modificar |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Administrador |
| Descripción | El administrador cambiará los productos |
| Flujo básico | El administrador podrá modificar los productos en cualquier momento |
| Pre-condiciones | Gestionar |
| Post-condiciones |  |
| Requerimientos |  |
| Notas |  |
| Autor | Juan Diego Mesa Álvarez, Desiré Sánchez Álvarez |
| Fecha | 24/04/2022 |

### Eliminar <a name="id4.4"></a>

| Casos de Uso CU | Eliminar |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Administrador |
| Descripción | El administrador eliminará los productos |
| Flujo básico | El administrador podrá eliminar los productos en cualquier momento |
| Pre-condiciones | Gestionar |
| Post-condiciones |  |
| Requerimientos |  |
| Notas |  |
| Autor | Juan Diego Mesa Álvarez, Desiré Sánchez Álvarez |
| Fecha | 24/04/2022 |

### Añadir<a name="id4.5"></a>

| Casos de Uso CU | Añadir |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Administrador |
| Descripción | El usuario añadirá los productos |
| Flujo básico | El administrador podrá añadir los productos en cualquier momento |
| Pre-condiciones | Gestionar |
| Post-condiciones |  |
| Requerimientos |  |
| Notas |  |
| Autor | Juan Diego Mesa Álvarez, Desiré Sánchez Álvarez |
| Fecha | 24/04/2022 |

### Consultar<a name="id4.6"></a>

| Casos de Uso CU | Consultar |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Administrador |
| Descripción | El administrador consultará los productos |
| Flujo básico | El administrador podrá consultar los productos en cualquier momento |
| Pre-condiciones | Gestionar |
| Post-condiciones |  |
| Requerimientos |  |
| Notas |  |
| Autor | Juan Diego Mesa Álvarez, Desiré Sánchez Álvarez |
| Fecha | 24/04/2022 |

### Gestor Proveedores<a name="id5"></a>

| Casos de Uso CU | Gestor proveedores |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Administrador |
| Descripción | El administrador podrá gestionar los proveedores |
| Flujo básico | El administrador se hará cargo de gestionar proveedores |
| Pre-condiciones | Gestionar |
| Post-condiciones | Proveedores (Añadir, eliminar, consultar, estadísticas) |
| Requerimientos |  |
| Notas |  |
| Autor | Juan Diego Mesa Álvarez, Desiré Sánchez Álvarez |
| Fecha | 24/04/2022 |

### Añadir<a name="id5.1"></a>

| Casos de Uso CU | Añadir |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Administrador |
| Descripción | El administrador añadirá a los proveedores |
| Flujo básico | El administrador podrá añadir un proveedor en cualquier momento |
| Pre-condiciones | Gestionar |
| Post-condiciones |  |
| Requerimientos |  |
| Notas |  |
| Autor | Juan Diego Mesa Álvarez, Desiré Sánchez Álvarez |
| Fecha | 24/04/2022 |

### Eliminar<a name="id5.2"></a>

| Casos de Uso CU | Eliminar |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Administrador |
| Descripción | El administrador eliminará los proveedores |
| Flujo básico | El administrador podrá eliminar los proveedores en cualquier momento |
| Pre-condiciones | Gestionar |
| Post-condiciones |  |
| Requerimientos |  |
| Notas |  |
| Autor | Juan Diego Mesa Álvarez, Desiré Sánchez Álvarez |
| Fecha | 24/04/2022 |

### Consultar<a name="id5.3"></a>

| Casos de Uso CU | Consultar |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Administrador |
| Descripción | El administrador consultará los proveedores |
| Flujo básico | El administrador podrá consultar los productos en cualquier momento |
| Pre-condiciones | Gestionar |
| Post-condiciones |  |
| Requerimientos |  |
| Notas |  |
| Autor | Juan Diego Mesa Álvarez, Desiré Sánchez Álvarez |
| Fecha | 24/04/2022 |

### Estadísticas<a name="id5.4"></a>

| Casos de Uso CU | Estadísticas |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Administrador |
| Descripción | El administrador podrá ver las estadísticas de los pedidos, y los productos |
| Flujo básico | El administrador tendrá acceso a unas estadísticas, de los pedidos y los productos, junto con su proveedor |
| Pre-condiciones | Gestionar |
| Post-condiciones |  |
| Requerimientos |  |
| Notas |  |
| Autor | Juan Diego Mesa Álvarez, Desiré Sánchez Álvarez |
| Fecha | 24/04/2022 |

### Modificar<a name="id5.5"></a>

| Casos de Uso CU | Modificar |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Administrador |
| Descripción | El administrador podrá cambiar los datos de sus proveedores |
| Flujo básico | El administrador podrá modificar los datos almacenados en la aplicación sobre sus proveedores |
| Pre-condiciones | Gestionar |
| Post-condiciones |  |
| Requerimientos |  |
| Notas |  |
| Autor | Juan Diego Mesa Álvarez, Desiré Sánchez Álvarez |
| Fecha | 24/04/2022 |

### Gestionar Pedidos<a name="id6"></a>

| Casos de Uso CU | Gestionar Pedidos |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Administrador |
| Descripción | El administrador podrá gestionar los pedidos |
| Flujo básico | El administrador se hará cargo de gestionar los pedidos |
| Pre-condiciones |  |
| Post-condiciones | Pedidos (Añadir, Eliminar, Consultar, Modificar) |
| Requerimientos |  |
| Notas |  |
| Autor | Juan Diego Mesa Álvarez, Desiré Sánchez Álvarez |
| Fecha | 24/04/2022 |

### Modificar<a name="id6.1"></a>

| Casos de Uso CU | Modificar |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Administrador |
| Descripción | El administrador cambiará los pedidos |
| Flujo básico | El administrador podrá modificar los pedidos en cualquier momento |
| Pre-condiciones | Gestionar |
| Post-condiciones |  |
| Requerimientos |  |
| Notas |  |
| Autor | Juan Diego Mesa Álvarez, Desiré Sánchez Álvarez |
| Fecha | 24/04/2022 |

### Eliminar<a name="id6.2"></a>

| Casos de Uso CU | Eliminar |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Administrador |
| Descripción | El administrador eliminará los pedidos |
| Flujo básico | El administrador podrá eliminar los pedidos en cualquier momento |
| Pre-condiciones | Gestionar |
| Post-condiciones |  |
| Requerimientos |  |
| Notas |  |
| Autor | Juan Diego Mesa Álvarez, Desiré Sánchez Álvarez |
| Fecha | 24/04/2022 |

### Añadir<a name="id6.3"></a>

| Casos de Uso CU | Añadir |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Administrador |
| Descripción | El administrador añadirá los pedidos |
| Flujo básico | El administrador podrá añadir los pedidos en cualquier momento |
| Pre-condiciones | Gestionar |
| Post-condiciones |  |
| Requerimientos |  |
| Notas |  |
| Autor | Juan Diego Mesa Álvarez, Desiré Sánchez Álvarez |
| Fecha | 24/04/2022 |

### Consultar<a name="id6.4"></a>

| Casos de Uso CU | Consultar |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Administrador |
| Descripción | El administrador consultará los pedidos |
| Flujo básico | El administrador podrá consultar los pedidos en cualquier momento |
| Pre-condiciones | Gestionar |
| Post-condiciones |  |
| Requerimientos |  |
| Notas |  |
| Autor | Juan Diego Mesa Álvarez, Desiré Sánchez Álvarez |
| Fecha | 24/04/2022 |




