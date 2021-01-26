Antes de instalar XAMPP hay que tener en cuenta estos requerimientos antes de empezar con su instalación, los requisitos mínimos recomendados son 256 MB de RAM para un sitio web de un único ordenador y 85 MB de almacenaje, aunque esto no baste para un sitio público frecuentado o un sitio con subidas de archivos habilitadas. Algunos usuarios han comentado que han ejecutado MediaWiki sobre ordenadores con poca memoria como 48 MB de RAM. El tamaño de instalación puede reducirse en unos 50Mb para una instalación de desarrollo, y en unos 26Mb para una instalación normal de usuario final.
Una vez tengamos todo lo necesario podemos proceder con la instalación. 
Una vez podemos realizar la instalación nos saldrá la siguiente captura. 

![xampp](https://github.com/Jordi-Reyes/UF3A4-wordpress/blob/main/Captura%20xampp%201.PNG)

Clicamos sobre Next y nos aparecerán los diferentes componentes que deseamos instalar.

El siguiente paso será elegir los servidores que queremos. 

![xampp](https://github.com/Jordi-Reyes/UF3A4-wordpress/blob/main/Captura%20xampp%202.PNG)

En el siguiente paso nos solicitará la ruta donde deseamos instalar todos nuestros paquetes. Por defecto la ruta donde lo instala es «c:\xampp\«.

![xampp](https://github.com/Jordi-Reyes/UF3A4-wordpress/blob/main/Captura%20xampp%203.PNG)

En algún momento de la instalación, el firewall de Windows nos preguntará si deseamos permitir conexiones del servidor Apache. Deberemos concederle los permisos correspondientes para poder funcionar.

![xampp](https://github.com/Jordi-Reyes/UF3A4-wordpress/blob/main/Captura%20xampp%2010.PNG)

Una vez llegado al final de la instalación nos preguntará si queremos iniciar el Panel de Control de XAMPP. Le decimos que si para iniciarlo.

![xampp](https://github.com/Jordi-Reyes/UF3A4-wordpress/blob/main/Captura%20xampp%208.PNG)

Una vez iniciado podremos ver una pantalla como la que se mostrara a continuación. Los servicios vendrán detenidos, así que para iniciarlos deberemos clicar sobre Start.

![xampp](https://github.com/Jordi-Reyes/UF3A4-wordpress/blob/main/Captura%20xampp%209.PNG)

Para comprobar el correcto funcionamiento de nuestro servidor Apache abriremos un navegador web y teclearemos http://localhost.

Y una vez hecho todo lo anterior ya tendremos instalado XAMPP. 

Las versiones que he utilizado para realizar este trabajo son las siguientes: 

XAMPP: v3.2.4 
PHP: v7.4.13
MySQL: v8.0.22
Apache: v2.4.46
WordPress: v5.6
Sistema Operativo en donde se instala la aplicación: Windows 10

Después de la instalación de XAMPP toca configurar el phpMyAdmin para poder empezar con la instalación de WordPress. En el navegador tendremos que escribir local host, todo esto hay que hacerlo con los servidores de XAMPP encendidos por que si no no te dejara entrar, una vez dentro tendremos que hacer clic donde pone phpMyAdmin. Dentro del phpMyAdmin tendremos que crear una base de datos y una tabla dentro de esa base de datos. 

![phpadmin](https://github.com/Jordi-Reyes/UF3A4-wordpress/blob/main/Captura%20phpMyAdmin%201.PNG)
 
![phpadmin](https://github.com/Jordi-Reyes/UF3A4-wordpress/blob/main/Captura%20phpMyAdmin%202.PNG)

![wordpress](https://github.com/Jordi-Reyes/UF3A4-wordpress/blob/main/Captura%20wordpress%201.PNG)

![wordpress](https://github.com/Jordi-Reyes/UF3A4-wordpress/blob/main/Captura%20wordpress%202.PNG)

![wordpress](https://github.com/Jordi-Reyes/UF3A4-wordpress/blob/main/Captura%20wordpress%203.PNG)

![wordpress](https://github.com/Jordi-Reyes/UF3A4-wordpress/blob/main/Captura%20wordpress%204.PNG)

Glosario:

Back end
PHP: Es un lenguaje de código abierto muy popular especialmente adecuado para el desarrollo web y que puede ser incrustado en HTML.  La mayor parte del núcleo del software de WordPress está escrito en PHP, lo que hace al PHP un lenguaje muy importante para la comunidad de WordPress. La ruta seria la siguiente https://tudominio.com/wp-admin

Front end 
El Front end es la parte de una web que conecta e interactúa con los usuarios que la visitan. Es la parte visible, la que muestra el diseño, los contenidos y la que permite a los visitantes navegar por las diferentes páginas mientras lo deseen. 

Database 
VaultPress: Este plugin fue creado por el fundador de WordPress, que también creó Automatic. Puedes estar tranquilo, sabiendo que todas las mejores prácticas fueron tenidas en cuenta al hacer este plugin. Lo mejor es que la copia de seguridad se ejecuta en tiempo real, guardando cada cambio que hagas. También puede realizar una copia de seguridad diaria automatizada y enviar los resultados a tu computadora.

htdocs
Su directorio es C: / xampp / htdocs . Es en esta carpeta donde guardaremos todos los archivos y sitios que hagamos utilizando PHP. La carpeta htdocs tiene también algunos archivos y subcarpetas que se han creado al instalar Xampp. En esta carpeta es necesario hacer unos cambios para poder instalar wordpress en local. 

PHP
Es un lenguaje de código abierto muy popular especialmente adecuado para el desarrollo web y que puede ser incrustado en HTML.  La mayor parte del núcleo del software de WordPress está escrito en PHP, lo que hace al PHP un lenguaje muy importante para la comunidad de WordPress. La ruta seria la siguiente https://tudominio.com/wp-admin

phpMyAdmin
Es una herramienta escrita en PHP con la intención de manejar la administración de MySQL a través de páginas web, utilizando un navegador web. Actualmente puede crear y eliminar Bases de Datos, crear, eliminar y alterar tablas, borrar, editar y añadir campos, ejecutar cualquier sentencia SQL, administrar claves en campos, administrar privilegios, exportar datos en varios formatos y está disponible en 72 idiomas. Es necesario crearle a WordPress una base de datos en phpMyAdmin. 

Role
Un rol en términos de accesibilidad se refiere a un indicador de atajo de un patrón específico de IU. ARIA brinda un vocabulario de patrones que podemos usar a través del atributo role en cualquier elemento HTML.

Web Server
es un programa informático que procesa una aplicación del lado del servidor, realizando conexiones bidireccionales o unidireccionales y síncronas o asíncronas con el cliente y generando o cediendo una respuesta en cualquier lenguaje o aplicación del lado del cliente. El código recibido por el cliente es renderizado por un navegador web. Para la transmisión de todos estos datos suele utilizarse algún protocolo. Generalmente se usa el protocolo HTTP. 

Widget
Social Icons Widget by WPZOOM:  Con este widget mostraremos los iconos con nuestras redes sociales enlazados a los distintos perfiles para que puedan llegar fácilmente y con un poco de suerte seguirnos.
El widget es muy completo ya que permite personalizar los iconos de las redes sociales en cuanto a posición, tamaño, separación, colores y decidir el orden en que se muestran.

