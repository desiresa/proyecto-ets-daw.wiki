# Diagrama de Casos de Uso de Gestor DD
<div align='center'>
Este es el diagrama de casos de uso

![Diagrama caso de uso](https://github.com/desiresa/proyecto-ets-daw/blob/main/imagenes/caso-uso-almacen.png)
</div>

# **Índice**

1. [Introducción](#id1)
2. [Descripción](#id2)
3. [Especificación de actores](#id3)
   - [Usuario](#id3.1)
   - [Administrador](#id3.2)
4. [Especificación de casos de uso](#id4)
   - [Login](#id4.1)
   - [Gestionar productos](#id4.2)
      - [Modificar](#id4.3)
      - [Eliminar](#id4.4)
      - [Añadir](#id4.5)
      - [Consultar](#id4.6)
   - [Gestionar proveedores](#id5)
      - [Añadir](#id5.1)
      - [Eliminar](#id5.2)
      - [Consultar](#id5.3)
      - [Estadísticas](#id5.4)
      - [Modificar](#id5.5)
   - [Gestionar Usuarios](#id6)
      - [Añadir](#id6.1)
      - [Eliminar](#id6.2)
      - [Consultar](#id6.3)
      - [Modificar](#id6.4)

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

### Usuario<a name="id3.1"></a>

| Actor | Usuario |
| --- | --- |
| Descripción  | Podrá subir, registrar, modificar y consultar, productos y proveedores |
| Características |  |
| Relaciones |  |
| Referencias | Login, Gestionar Productos(modificar, eliminar, añadir, consultar), Gestionar Proveedores(añadir, eliminar, consultar, estadísticas |
| Notas |  |
| Autor | Desiré Sánchez Álvarez y Juan Diego Mesa Álvarez |
| Fecha | 02/03/2022 |

### Administrador<a name="id3.2"></a>

| Actor | Administrador |
| --- | --- |
| Descripción  | Podrá subir, registrar y consultar, productor y proveedores |
| Características |  |
| Relaciones |  |
| Referencias | Gestionar Usuarios (añadir, eliminar, consultar, estadísticas) |
| Notas |  |
| Autor | Desiré Sánchez Álvarez y Juan Diego Mesa Álvarez |
| Fecha | 02/03/2022 |

| Atributo |  |  |
| --- | --- | --- |
| ID  | CIF de la empresa | String |
| Nombre | Nombre del usuario | String |
| Dirección  | Dirección del usuario | String |
| Correo | Correo del Usuario | String |

## Especificación de casos de uso<a name="id4"></a>

### Login <a name="id4.1"></a>

| Casos de Uso CU | Login |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Usuario |
| Descripción | El usuario deberá iniciar sesión |
| Flujo básico | El usuario deberá introducir sus datos |
| Pre-condiciones |  |
| Post-condiciones | Gestionar productos, Gestionar proveedores |
| Requerimientos |  |
| Notas |  |
| Autor | Desiré Sánchez Álvarez y Juan Diego Mesa Álvarez |
| Fecha | 02/03/2022 |

### Gestionar productos<a name="id4.2"></a>

| Casos de Uso CU | Login |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Usuario |
| Descripción | El usuario podrá gestionar los productos |
| Flujo básico | El usuario se hará cargo de gestionar productos |
| Pre-condiciones | Login |
| Post-condiciones | Modificar, Eliminar, Añadir, Consultar |
| Requerimientos |  |
| Notas |  |
| Autor | Desiré Sánchez Álvarez y Juan Diego Mesa Álvarez |
| Fecha | 02/03/2022 |

### Modificar<a name="id4.3"></a>

| Casos de Uso CU | Modificar |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Usuario |
| Descripción | El usuario cambiará los productos |
| Flujo básico | El usuario podrá modificar los productos en cualquier momento |
| Pre-condiciones |  |
| Post-condiciones | Gestionar productos |
| Requerimientos |  |
| Notas |  |
| Autor | Desiré Sánchez Álvarez y Juan Diego Mesa Álvarez |
| Fecha | 02/03/2022 |

### Eliminar <a name="id4.4"></a>

| Casos de Uso CU | Eliminar |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Usuario |
| Descripción | El usuario eliminará los productos |
| Flujo básico | El usuario podrá eliminar los productos en cualquier momento |
| Pre-condiciones | Gestionar productos |
| Post-condiciones |  |
| Requerimientos |  |
| Notas |  |
| Autor | Desiré Sánchez Álvarez y Juan Diego Mesa Álvarez |
| Fecha | 02/03/2022 |

### Añadir<a name="id4.5"></a>

| Casos de Uso CU | Añadir |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Usuario |
| Descripción | El usuario añadirá los productos |
| Flujo básico | El usuario podrá añadir los productos en cualquier momento |
| Pre-condiciones | Gestionar productos |
| Post-condiciones |  |
| Requerimientos |  |
| Notas |  |
| Autor | Desiré Sánchez Álvarez y Juan Diego Mesa Álvarez |
| Fecha | 02/03/2022 |

### Consultar<a name="id4.6"></a>

| Casos de Uso CU | Consultar |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Usuario |
| Descripción | El usuario consultará los productos |
| Flujo básico | El usuario podrá consultar los productos en cualquier momento |
| Pre-condiciones | Gestionar productos |
| Post-condiciones |  |
| Requerimientos |  |
| Notas |  |
| Autor | Desiré Sánchez Álvarez y Juan Diego Mesa Álvarez |
| Fecha | 02/03/2022 |

### Gestor proveedores<a name="id5"></a>

| Casos de Uso CU | Gestor proveedores |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Usuario |
| Descripción | El usuario podrá gestionar los proveedores |
| Flujo básico | El usuario se hará cargo de gestionar proveedores |
| Pre-condiciones | Login |
| Post-condiciones | Añadir, eliminar, consultar, estadísticas |
| Requerimientos |  |
| Notas |  |
| Autor | Desiré Sánchez Álvarez y Juan Diego Mesa Álvarez |
| Fecha | 02/03/2022 |

### Añadir<a name="id5.1"></a>

| Casos de Uso CU | Añadir |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Usuario |
| Descripción | El usuario añadirá a los proveedores |
| Flujo básico | El usuario podrá añadir un proveedor en cualquier momento |
| Pre-condiciones | Gestionar proveedores |
| Post-condiciones |  |
| Requerimientos |  |
| Notas |  |
| Autor | Desiré Sánchez Álvarez y Juan Diego Mesa Álvarez |
| Fecha | 02/03/2022 |

### Eliminar<a name="id5.2"></a>

| Casos de Uso CU | Eliminar |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Usuario |
| Descripción | El usuario eliminará los proveedores |
| Flujo básico | El usuario podrá eliminar los proveedores en cualquier momento |
| Pre-condiciones | Gestionar proveedores |
| Post-condiciones |  |
| Requerimientos |  |
| Notas |  |
| Autor | Desiré Sánchez Álvarez y Juan Diego Mesa Álvarez |
| Fecha | 02/03/2022 |

### Consultar<a name="id5.3"></a>

| Casos de Uso CU | Consultar |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Usuario |
| Descripción | El usuario consultará los proveedores |
| Flujo básico | El usuario podrá consultar los productos en cualquier momento |
| Pre-condiciones | Gestionar proveedores |
| Post-condiciones |  |
| Requerimientos |  |
| Notas |  |
| Autor | Desiré Sánchez Álvarez y Juan Diego Mesa Álvarez |
| Fecha | 02/03/2022 |

### Estadísticas<a name="id5.4"></a>

| Casos de Uso CU | Estadísticas |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Usuario |
| Descripción | El usuario podrá ver las estadísticas de los pedidos, y los productos |
| Flujo básico | El usuario tendrá acceso a unas estadísticas, de los pedidos y los productos, junto con su proveedor |
| Pre-condiciones | Gestionar proveedores |
| Post-condiciones |  |
| Requerimientos |  |
| Notas |  |
| Autor | Desiré Sánchez Álvarez y Juan Diego Mesa Álvarez |
| Fecha | 02/03/2022 |

### Modificar<a name="id5.5"></a>

| Casos de Uso CU | Modificar |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Usuario |
| Descripción | El usuario podrá cambiar los datos de sus proveedores |
| Flujo básico | El usuario podrá modificar los datos almacenados en la aplicación sobre sus proveedores |
| Pre-condiciones | Gestionar proveedores |
| Post-condiciones |  |
| Requerimientos |  |
| Notas |  |
| Autor | Desiré Sánchez Álvarez y Juan Diego Mesa Álvarez |
| Fecha | 02/03/2022 |

### Gestionar Usuarios<a name="id6"></a>

| Casos de Uso CU | Gestionar Usuarios |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Administrador |
| Descripción | El administrador podrá gestionar los usuarios |
| Flujo básico | El administrador se hará cargo de gestionar los usuarios |
| Pre-condiciones |  |
| Post-condiciones | Añadir, Eliminar, Consultar, Modificar |
| Requerimientos |  |
| Notas |  |
| Autor | Desiré Sánchez Álvarez y Juan Diego Mesa Álvarez |
| Fecha | 02/03/2022 |

### Añadir<a name="id6.1"></a>

| Casos de Uso CU | Añadir |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Administrador |
| Descripción | El administrador añadirá a los usuarios |
| Flujo básico | El administrador podrá añadir un usuario en cualquier momento |
| Pre-condiciones | Gestionar Usuarios |
| Post-condiciones |  |
| Requerimientos |  |
| Notas |  |
| Autor | Desiré Sánchez Álvarez y Juan Diego Mesa Álvarez |
| Fecha | 02/03/2022 |

### Eliminar<a name="id6.2"></a>

| Casos de Uso CU | Eliminar |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Administrador |
| Descripción | El administrador eliminará a los usuarios |
| Flujo básico | El administrador podrá eliminar un usuario en cualquier momento |
| Pre-condiciones | Gestionar Usuarios |
| Post-condiciones |  |
| Requerimientos |  |
| Notas |  |
| Autor | Desiré Sánchez Álvarez y Juan Diego Mesa Álvarez |
| Fecha | 02/03/2022 |

### Consultar<a name="id6.3"></a>

| Casos de Uso CU | Consultar |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Administrador |
| Descripción | El administrador consultará los usuarios |
| Flujo básico | El administrador podrá consultar los usuarios en cualquier momento |
| Pre-condiciones | Gestionar Usuarios |
| Post-condiciones |  |
| Requerimientos |  |
| Notas |  |
| Autor | Desiré Sánchez Álvarez y Juan Diego Mesa Álvarez |
| Fecha | 02/03/2022 |

### Modificar<a name="id6.4"></a>

| Casos de Uso CU | Modificar |
| --- | --- |
| Fuentes | Gestor DD |
| Actor | Administrador |
| Descripción | El administrador cambiará los usuarios |
| Flujo básico | El administrador podrá modificar los usuarios en cualquier momento |
| Pre-condiciones | Gestionar Usuarios |
| Post-condiciones |  |
| Requerimientos |  |
| Notas |  |
| Autor | Desiré Sánchez Álvarez y Juan Diego Mesa Álvarez |
| Fecha | 02/03/2022 |




