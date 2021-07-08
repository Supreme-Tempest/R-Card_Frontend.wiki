# Contenido
<li><a href="#">1.Introducción</a>
   <ul>
       <li><a href="#">1.1 Propósito</a></li>
       <li><a href="#">1.2 Alcance</a></li>
   </ul>
</li> ​
<li><a href="#">2. Ambiente de operación</a>
   <ul>
       <li><a href="#">2.1 Perspectiva del producto.</a></li>
       <li><a href="#">2.2 Ambiente de desarrollo utilizado.</a></li> 
       <li><a href="#">2.3 Estructura del código fuente.</a>
            <ul>
               <li><a href="#">2.3.1 Estructura de archivos y directorios de la página web.</a></li>
               <li><a href="#">2.3.2 Estructura de la base de datos.</a></li> 
               <li><a href="#">2.3.3 Esquema de la base de datos.</a>
            </ul>​
   </ul>
</li>

# Introducción
La creación de este manual tiene como objetivo explicar las decisiones tomadas durante la implementación de software desarrollados para este proyecto, conocido por el equipo como R-Card. Se presentan y de se da una descripción de las plataformas utilizadas en el desarrollo de la aplicación.
## Propósito
Con la creación de este manual se busca facilitar la resolución de problemas que pueda presentar alguna característica interna del código fuente, dar mantenimiento al mismo e incluso ofrecer posibles puntos de inicio para la incorporación de nuevas características, optimizaciones y otra clase de modificaciones requeridas.
## Alcance
El presente documento fue diseñado para explicar el funcionamiento de la página R-Card junto con la base de datos y demás tecnologías. Puede ser tomado como referente para futuros proyectos semejantes.
# Ambiente de operación
## Perspectiva del producto
El sistema está diseñado por una página web y una base de datos. En la base se encuentra la información necesaria para el correcto funcionamiento de la página web, desde los usuarios involucrados, las ventas, compras y estadísticas. <br>
 La lógica está distribuida entre la página web y la base de datos.
La página web es responsive y se puede accesar a él desde cualquier dispositivo que tenga un navegador compatible con HTML, CSS y Javascript. Aún así, se recomienda utilizar los navegadores más reconocidos como son Google Chrome, Safari y Mozilla Firefox.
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

## Estructura del código fuente
### Estructura de archivos y directorios de la página web
### Estructura de la base de datos
### Esquema de la base de datos

