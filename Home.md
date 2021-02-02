Requisitos:

Espacio de disco: 200 MB para el código de Moodle, más cuanto Usted necesite para almacenar sus materiales.

Procesador: 1GHz (mínimo), se recomienda 2GHZ doble núcleo o más.

Memoria: 512 (mínimo), 1GB o más es fuertemente recomendado.

Considere servidores separados para el "frente en web" y la base de datos.


Instalación Moodle:

Instalamos MOODLE 3.10.1:

![](https://github.com/DavidHernandezBlanco/UF4A1_Instalacion_Moodle/blob/main/Imagen1.png)

Añadimos en la carpeta htdocs:

![](https://github.com/DavidHernandezBlanco/UF4A1_Instalacion_Moodle/blob/main/Imagen4.png)

Añadimos la base de datos:

![](https://github.com/DavidHernandezBlanco/UF4A1_Instalacion_Moodle/blob/main/Imagen5.png)

Ponemos el nombre de la base de datos:

![](https://github.com/DavidHernandezBlanco/UF4A1_Instalacion_Moodle/blob/main/6.png)

Escribimos en el navegador localhost/(nombre de la base de datos):

![](https://github.com/DavidHernandezBlanco/UF4A1_Instalacion_Moodle/blob/main/Imagen7.png)

Me da un error que dice que no puede acceder:

![](https://github.com/DavidHernandezBlanco/UF4A1_Instalacion_Moodle/blob/main/Imagen2.png)

El error viene que que se a instalado una versión de moodle muy nueva y no es compatible:

![](https://github.com/DavidHernandezBlanco/UF4A1_Instalacion_Moodle/blob/main/Imagen3.png)

Escribimos en el navegador localhost/(nombre de la base de datos):

![](https://github.com/DavidHernandezBlanco/UF4A1_Instalacion_Moodle/blob/main/Imagen7.png)

Seleccionamos un idioma:

![](https://github.com/DavidHernandezBlanco/UF4A1_Instalacion_Moodle/blob/main/Imagen8.png)

Confirmamos el directorio de moodle:

![](https://github.com/DavidHernandezBlanco/UF4A1_Instalacion_Moodle/blob/main/Imagen9.png)

Seleccionamos el controlador de la base de datos:

![](https://github.com/DavidHernandezBlanco/UF4A1_Instalacion_Moodle/blob/main/Imagen10.png)

Continuamos con la información poniendo el puerto de la base de datos:

![](https://github.com/DavidHernandezBlanco/UF4A1_Instalacion_Moodle/blob/main/Imagen11.png)

Continuamos y aceptamos la licencia de copyright:

![](https://github.com/DavidHernandezBlanco/UF4A1_Instalacion_Moodle/blob/main/Imagen12.png)

A mi me dan dos errores que los voy a solucionar:

![](https://github.com/DavidHernandezBlanco/UF4A1_Instalacion_Moodle/blob/main/Imagen13.png)

Voy al documento config.php para cambiar los parámetros y cambiando "mysql" por "mariadb":

![](https://github.com/DavidHernandezBlanco/UF4A1_Instalacion_Moodle/blob/main/Imagen14.png)

En el segundo error que nos da, he ido a la extensión, he quitado el punto y coma de extensión=intl y ya debería de funcionar todo correctamente sin ningún fallo:

![](https://github.com/DavidHernandezBlanco/UF4A1_Instalacion_Moodle/blob/main/Imagen15.png)

Reiniciamos Apache:

![](https://github.com/DavidHernandezBlanco/UF4A1_Instalacion_Moodle/blob/main/Imagen16.png)

Seguimos ya que cumple todos los requisitos correspondientes:

![](https://github.com/DavidHernandezBlanco/UF4A1_Instalacion_Moodle/blob/main/Imagen17.png)

Se empieza a instalar moodle en local:

![](https://github.com/DavidHernandezBlanco/UF4A1_Instalacion_Moodle/blob/main/Imagen18.png)

Ponemos la información correspondiente, el nombre de usuario, contraseña válida, etc:

![](https://github.com/DavidHernandezBlanco/UF4A1_Instalacion_Moodle/blob/main/Imagen19.png)

Seguimos con la instalación de Moodle modificando la página principal:

![](https://github.com/DavidHernandezBlanco/UF4A1_Instalacion_Moodle/blob/main/Imagen20.png)

Añadimos un correo electrónico:

![](https://github.com/DavidHernandezBlanco/UF4A1_Instalacion_Moodle/blob/main/Imagen21.png)

Finalizamos la instalación de Moodle:

![](https://github.com/DavidHernandezBlanco/UF4A1_Instalacion_Moodle/blob/main/Imagen22.png)


