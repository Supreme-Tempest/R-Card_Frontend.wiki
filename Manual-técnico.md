# Contenido
<li><a href="#item1">1.Introducción</a>
   <ul>
       <li><a href="#item2">1.1 Propósito</a></li>
       <li><a href="#item3">1.2 Alcance</a></li>
   </ul>
</li> ​
<li><a href="#item4">2. Ambiente de operación</a>
   <ul>
       <li><a href="#item5">2.1 Perspectiva del producto.</a></li>
       <li><a href="#item6">2.2 Ambiente de desarrollo utilizado.</a></li> 
       <li><a href="#item7">2.3 Estructura del código fuente.</a>
            <ul>
               <li><a href="#item8">2.3.1 Estructura de archivos y directorios de la página web.</a></li>
               <li><a href="#item9">2.3.2 Estructura de la base de datos.</a></li> 
               <li><a href="#item10">2.3.3 Esquema de la base de datos.</a>
            </ul>​
   </ul>
</li>
<a name="item1"></a>

# Introducción
La creación de este manual tiene como objetivo explicar las decisiones tomadas durante la implementación de software desarrollados para este proyecto, conocido por el equipo como R-Card. Se presentan y de se da una descripción de las plataformas utilizadas en el desarrollo de la aplicación.

<a name="item2"></a>

## Propósito
Con la creación de este manual se busca facilitar la resolución de problemas que pueda presentar alguna característica interna del código fuente, dar mantenimiento al mismo e incluso ofrecer posibles puntos de inicio para la incorporación de nuevas características, optimizaciones y otra clase de modificaciones requeridas.

<a name="item3"></a>

## Alcance
El presente documento fue diseñado para explicar el funcionamiento de la página R-Card junto con la base de datos y demás tecnologías. Puede ser tomado como referente para futuros proyectos semejantes.

<a name="item4"></a>

# Ambiente de operación

<a name="item5"></a>

## Perspectiva del producto
El sistema está diseñado por una página web y una base de datos. En la base se encuentra la información necesaria para el correcto funcionamiento de la página web, desde los usuarios involucrados, las ventas, compras y estadísticas. <br>
 La lógica está distribuida entre la página web y la base de datos.
La página web es responsive y se puede accesar a él desde cualquier dispositivo que tenga un navegador compatible con HTML, CSS y Javascript. Aún así, se recomienda utilizar los navegadores más reconocidos como son Google Chrome, Safari y Mozilla Firefox.

<a name="item6"></a>

## Ambiente de desarrollo utilizado.
A continuación, se describen las diferentes tecnologías para la realización del proyecto:
* Las computadoras utilizadas cuentan con distribución Linux/GNU y Microsoft Windows 10.
* Se utilizó el sistema de base de datos relacional MySQL para la implementación de la base de datos que será utilizada por la página web.
* Se ha utilizado MySQL Workbench como herramienta para implementar la base de datos.
<li>Para la implementación de la página web, se utilizaron las siguientes tecnologías:
    <ul>
       <li>La estructura y apariencia visual fueron realizadas con HTML, Pug y CSS3 respectivamente.</li>
       <li>Chart.js para la realización de gráficos</li> 
       <li>Se utilizó Node.js para la parte de Backend.</li>
    </ul>

<a name="item7"></a>

## Estructura del código fuente
A continuación se presenta la estructura del código fuente de la página web , todos los archivos y directorios se encuentran ubicados dentro de la misma carpeta raíz. Está dividido en tres repositorios diferentes: R-Card_Backend,R-Card_Frontend,R-Card_FrontEnd_views.
Para facilitar la comprensión en la lectura se toman las siguientes consideraciones:
* El anidamiento indica jerarquía entre los elementos.
* Se adjunta descripción general de los archivos o directorios al lado de sus nombres.
* Los archivos tienen su extensión correspondiente. Los directorios no tienen extensión de archivos.

<a name="item8"></a>

### Estructura de archivos y directorios de la página web
* **R-Card_Frontend:**
<li>public
    <ul>
       <li>fonts (Contiene los diferentes tipos de fuentes utilizados)</li>
       <li>images C</li> 
       <li>javascript (Funciones para realizar acciones al presionar los botones)</li>
       <li>Stylesheets (Archivos CSS para las diferentes vistas de la página web)</li>
       <li>Vendor (Contiene archivos Boostrap a utilizar en las vistas) </li>
    </ul>

<li>routes
    <ul>
       <li>Tools (Carpeta que contiene request o peticiones y diferentes rutas) </li>
       <li>Employees.js</li> 
       <li>admin.js</li>
       <li>clients.js</li>
       <li>diagnostics.js</li>
       <li>index.js</li>
       <li>products.js</li>
       <li>sales.js</li>
       <li>user.js</li>
    </ul>

<li>views
    <ul>
       <li>Employee</li>
       <li>client</li> 
       <li>diagnostic</li>
       <li>purchase</li>
       <li>sale</li>
       <li>tools</li>
       <li>user</li>
       <li>eror.pug</li>
       <li>imports.pug</li>
       <li>index.pug</li>
       <li>login.pug</li>
       <li>signup.pug</li>
    </ul>

* **R-Card_Backend:**
<li>controllers
    <ul>
       <li>authorization
           <ul>
              <li>auth.js</li>
           </ul>
       </li>
      <li>client
           <ul>
              <li>client.js</li>
              <li>listclient.js</li>
           <ul>
      </li>
      <li>product
           <ul>
              <li>identificative.js</li>
              <li>identificativeType.js</li>
              <li>listproduct.js</li>
              <li>product.js</li>
              <li>productType.js</li>
           <ul>
      </li>
      <li>tools
           <ul>
              <li>pagination.js</li>
           <ul>
      </li>
     <li>users
           <ul>
              <li>listUser.js</li>
              <li>roles.js</li>
              <li>theUser.js</li>
              <li>users.js</li>
           <ul>
      </li>
      <li>workshop
           <ul>
              <li>department.js</li>
              <li>listworkshop.js</li>
              <li>municipio.js</li>
              <li>workshop.js</li>
           <ul>
      </li>
</li>

<li>models
    <ul>
       <li>client
           <ul>
              <li>clientt.js</li>
           </ul>
       </li>
      <li>product
           <ul>
              <li>identificative.js</li>
              <li>identificativeType.js</li>
              <li>product.js</li>
              <li>productType.js</li>
           <ul>
      </li>
      <li>users
           <ul>
              <li>role.js</li>
              <li>user.js</li>
           <ul>
      </li>
      <li>workshop
           <ul>
              <li>department.js</li>
              <li>municipio.js</li>
              <li>workshop.js</li>
           <ul>
      </li>
      <li>query.sql (Inserts en diferentes campos de la base de datos)</li>
</li>

<li>routes
    <ul>
       <li>clients.js</li>
       <li>index.js</li>
       <li>products.js</li>
       <li>users.js</li> 
       <li>workshops.js</li>
    </ul>

<li>services
    <ul>
       <li>initService.js</li>
    </ul>

<li>tools
    <ul>
       <li>roles.js</li>
    </ul>

* **R-Card_FrontEnd_views:**
<li>.vscode
           <ul>
              <li>settings.jason</li>
           <ul>
      </li>

<li>CSS
           <ul>
              <li>ClienteNuevo-Grid.css</li>
              <li>Clientes-Grid.css</li>
              <li>ComprasNuevo-Grid.css</li>
              <li>ComprasRegistro-Grid.css</li>
              <li>Estadisticas.css</li>
              <li>Ventas-Grid.css</li>
              <li>global.css</li>
              <li>master.css</li>
           <ul>
      </li>

<li>HTML
           <ul>
              <li>ClienteNuevo-Grid.html</li>
              <li>ClientesLista.html</li>
              <li>ComprasNuevo.html</li>
              <li>ComprasRegistro.html</li>
              <li>Estadisticas.html</li>
              <li>Login.html</li>
              <li>Ventas.html</li>
              <li>menu.pug</li>
           <ul>
      </li>
<li>IMG (Imágenes)</li>
<br>
<li>fonts</li>
<br>
<li>Index.html</li>
<br>
Los siguientes archivos son comunes para los tres repositorios:
<li>.gitignore</li>
<li>LICENSE</li>
<li>README.md</li>
<li>app.js</li>
<li>middleware.js</li>
<li>package-lock.json</li>
<li>package.json</li>

<a name="item9"></a>

### Estructura de la base de datos
El siguiente es el diagrama Entidad-Relación de la base de datos para la página web <br>
![Entidad-Relación](https://github.com/Supreme-Tempest/R-Card_Frontend/blob/master/public/images/ImgDataBase/er.png)

<a name="item10"></a>

### Esquema de la base de datos
* Cliente <br>
![Cliente](https://github.com/Supreme-Tempest/R-Card_Frontend/blob/master/public/images/ImgDataBase/cliente.png)
* Movimiento <br>
![Movimiento](https://github.com/Supreme-Tempest/R-Card_Frontend/blob/master/public/images/ImgDataBase/movimiento.png)
* Producto <br>
![producto](https://github.com/Supreme-Tempest/R-Card_Frontend/blob/master/public/images/ImgDataBase/producto.png)
* Tarjeta <br>
![Tarjeta](https://github.com/Supreme-Tempest/R-Card_Frontend/blob/master/public/images/ImgDataBase/tarjeta.png)
* Vendedor <br>
![Vendedor](https://github.com/Supreme-Tempest/R-Card_Frontend/blob/master/public/images/ImgDataBase/vendedor.png)


