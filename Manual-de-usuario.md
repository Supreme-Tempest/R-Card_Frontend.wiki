# Contenido
<li><a href="#item1">1.Introducción</a>
   <ul>
       <li><a href="#item2">1.1 Objetivo</a></li>
       <li><a href="#item3">1.2 Requerimientos</a></li>
   </ul>
</li> ​
<li><a href="#item4">2. Opciones del sistema</a>
   <ul>
       <li><a href="#item5">2.1 Ingreso al sistema</a></li>
       <li><a href="#item7">2.2 Menú principal.</a>
            <ul>
               <li><a href="#item8">2.2.1 Estadísticas</a></li>
               <li><a href="#item9">2.2.2 Clientes</a></li> 
               <li><a href="#item10">2.2.3 Compras</a></li>
               <li><a href="#item11">2.2.4 Ventas</a></li>
               <li><a href="#item12">2.2.5 Empleados</a></li>
            </ul>​
   </ul>
</li>

<a name="item1"></a>

# Introducción
El siguiente manual está diseñado para ser una guía a los nuevos usuarios del sistema. Se describe a detalle las partes que lo conforman y la acción que realizan al presionar o introducir información sobre los botones o campos.

<a name="item2"></a>

## Objetivo
Desarrollar un sistema que permita facilitar el manejo, obtención y actualización de la información de compras y ventas de cada sucursal, guardando a su vez el historial de las compras realizadas con las tarjetas de afiliados para proporcionar ofertas especiales a los clientes frecuentes en las áreas en las que registran mayor consumo.

<a name="item3"></a>

## Requerimiento
* Computadora con sistemas operativos Linux/GNU, Windows o iOS.
* 2GB de RAM como mínimo.
* Navegador de internet(Google Chrome, Microsoft Edge, Safari, Mozilla Firefox).
* Conexión a internet.

<a name="item4"></a>

# Opciones del sistema

<a name="item5"></a>

## Ingreso al sistema
Al iniciar se mostrará en pantalla la siguiente vista: 
<br>
![login](https://github.com/Supreme-Tempest/R-Card_Frontend/blob/master/public/images/SystemImg/login.png)
<br>
En el área derecha de la pantalla se encontrarán dos campos a ser rellenados antes de poder ingresar el sistema:
* **Usuario:** Se rellena el campo con el nombre de usuario asignado.
* **Contraseña:** Se rellena el campo con la contraseña adecuada según el nombre de usuario.
Si uno de los dos campos mencionados anteriormente contiene datos erróneos, se mostrará un mensaje indicando el error y se tendrá que ingresar los datos de manera correcta para ingresar al sistema. 
<br>
Si el ingreso de sesión ocurre de manera exitosa tendrá acceso a la siguiente vista: 

![inicio](https://github.com/Supreme-Tempest/R-Card_Frontend/blob/master/public/images/SystemImg/inicio.png)
<br>

<a name="item7"></a>

## Menú principal
Según el rol de usuario que haya sido ingresado, podrá acceder a las opciones del siguiente menú:

![principal](https://github.com/Supreme-Tempest/R-Card_Frontend/blob/master/public/images/SystemImg/principal.png)
<br>

Las opciones del menú a las que se puede tener acceso son:
* Estadísticas
* Clientes
* Compras
* Ventas
* Empleados

<a name="item8"></a>

### Estadísticas
La primera opción que se muestra en el menú es la de estadística. Aquí podrá conocer el total de clientes, compras totales, ventas totales y total de productos vendidos. Además, se podrá filtrar los datos en ventas por mes o ventas por año, según la información que se desee conocer. 
<br>
Al lado izquierdo se encuentran dos tablas, las cuales dan la información de un "Top 3" de productos más y menos vendidos. Al lado derecho se encuentra un botón color naranja llamado "graficar". Al presionar sobre él, se generaran los gráficos de acuerdo a los filtros previamente seleccionados.

![estadisticas](https://github.com/Supreme-Tempest/R-Card_Frontend/blob/master/public/images/SystemImg/estadistica.png)

<a name="item9"></a>

### Clientes
Segunda opción del menú. En ella se encuentra la información de los clientes registrados, tal como su número de tarjeta y su nombre completo.

![clientes](https://github.com/Supreme-Tempest/R-Card_Frontend/blob/master/public/images/SystemImg/clientes.png)
<br>

Al presionar el botón superior izquierdo de color celeste "Agregar cliente", se mostrarán los campos necesarios para registrar a un nuevo cliente. Luego de llenar los campos requeridos, al presionar el botón guardar, el cliente quedará registrado en la base de datos.

![agregar clientes](https://github.com/Supreme-Tempest/R-Card_Frontend/blob/master/public/images/SystemImg/agregarc.png)

<a name="item10"></a>

### Compras
Tercera opción del menú. Aquí se encuentra el detalle de todos los productos disponibles. 

![compras1](https://github.com/Supreme-Tempest/R-Card_Frontend/blob/master/public/images/SystemImg/compras1.png)

Al lado derecho se encuentra una tabla para ingresar información sobre el ingreso de productos existentes o nuevos.

![compras2](https://github.com/Supreme-Tempest/R-Card_Frontend/blob/master/public/images/SystemImg/compras2.png)

<a name="item11"></a>

### Ventas
Cuarta opción del menú. En el lado derecho se encuentran dos campos a rellenar, código del producto y cantidad. Al ser completados, la información se trasladará a la tabla que se encuentra en el lado derecho. Esta tabla representa una factura en la cual se acumularán todos los productos ingresados y el total. Cuando la información esté completa, bajo la tabla se encuentra el botón "facturar", la cuál generará una factura electrónica con los detalles de todos los productos.

![ventas](https://github.com/Supreme-Tempest/R-Card_Frontend/blob/master/public/images/SystemImg/ventas.png)

<a name="item12"></a>

### Empleados

última opción del menú. En ella se encuentra la información de los empleados registrados, tal como su número de carnet, nombre completo y el rol que desempeñan.

![empleados1](https://github.com/Supreme-Tempest/R-Card_Frontend/blob/master/public/images/SystemImg/empleados1.png)
<br>

Al lado derecho se encuentra una tabla para registrar a un nuevo empleado, así como asignar un rol y una sucursal.

![empleados2](https://github.com/Supreme-Tempest/R-Card_Frontend/blob/master/public/images/SystemImg/empleados2.png) 
