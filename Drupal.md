# Drupal

*Funcionando con drupal 8.8.6*.
Este documento tiene la intención de dar una pequeña introducción o guía a la instalación de drupal en Ubuntu.

## Pre-requisitos 📋

Para instalar drupal necesitaremos instalar:

- Apache

```terminal
sudo apt install apache2
```

- PHP

```terminal
sudo apt install php php-cli php-fpm php-json php-pdo php-mysql php-zip php-gd  php-mbstring php-curl php-xml php-pear php-bcmath
```

- MySQL

```terminal
sudo apt install mysql-server
sudo mysql_secure_installation
```

Tras ejecutar el último comando, nos preguntará una serie de cuestiones a los que responderemos:

```terminal
(Si) Cambiar la contraseña del usuario "root".
(Si) Deshabilitar el acceso remoto para el usuario "root".
(Si) Eliminar cuentas de usuario anónimas que pueden ingresar sin necesidad de una contraseña.
(Si) Eliminar la base de datos "test" (si existe), y todo privilegio que permita a cualquier usuario el acceso a bases de datos cuyos nombres comienzan con "test_".
```

Ahora entraremos en `MySQL` para añadirle permisos al usuario root:

```terminal
sudo mysql
SELECT user,authentication_string,plugin,host FROM mysql.user;
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'test';
FLUSH PRIVILEGES;
SELECT user,authentication_string,plugin,host FROM mysql.user;
exit
```

Reiniciamos `Apache` con `sudo systemctl start mysql`.

- Composer

Necesitaremos instalar `Composer` un gestor de dependencias que nos ayudará con Drupal.

```terminal
sudo apt install composer
sudo apt install php-xml php-zip
```

- PHPMyAdmin

Para gestionar la base de datos usaremos `PHPMyAdmin`. Para instalarlo, deberemos colocarlos dentro del directorio `var/www/html`:

```terminal
sudo composer create-project phpmyadmin/phpmyadmin
```

Y reiniciamos el servicio apache con `systemctl apache2 restart`.

## Instalación 🛠

Para instalar drupar nos apoyaremos en `composer`, que nos instalará todas las dependencias necesarias para su correcto funcionamiento (y su posterior instalación).

⚠ **¡Ojo!** Deberás estar en `var/www` para que funcione correctamente con `apache`.

```terminal
composer create-project drupal/recommended-project drupal/
```

Esto generará una carpeta `/drupal` donde estará todo el contenido de nuestra web.

## Permisos ✏

Lo que más problema y controversia tiene drupal son los permisos que tienes que aplicar a los archivos internos. Una configuración válida (pero no la mejor) puede ser la siguiente:

```terminal
sudo chown -R <usuario>:www-data /var/www/drupal/
sudo find /var/www/drupal/ -type d -exec chmod 770 {} +
sudo find /var/www/drupal/ -type f -exec chmod 640 {} +
sudo find /var/www/drupal/web/ -type d -exec chmod g+s {} +
sudo chown -R www-data web/sites/default/
sudo chmod -R g+w web/sites/default/
chmod g+w -R web/modules/
sudo a2enmod rewrite
```

Reemplaza `<usuario>` por el usuario que va a administrar Drupal (la cuenta actual).

## Configuración de apache

Para redirigir a apache a nuestra nueva web drupal, necesitaremos modificar el fichero `/etc/apache2/apache2.config`.

Añadimos las siguientes líneas:

```terminal
<Directory /var/www/*/web/>
    Options Indexes FollowSymLinks
    AllowOverride All
    Require all granted
</Directory>
```

El paso definitivo para que pueda capturar nuestro drupal, es creando en `/etc/apache2/sites-available/` un nuevo fichero llamado `drupal.localhost`

```terminal
touch drupal.localhost | gedit
```

Y por último, añadimos el siguiente contenido:

```terminal
<VirtualHost *:80>
    ServerName drupal.localhost
    ServerAlias www.drupal.localhost
    ServerAdmin webmaster@localhost.com
    DocumentRoot /var/www/drupal/web
</VirtualHost>
```

Configuramos y reiniciamos el servicio con:

```terminal
sudo a2ensite drupal.localhost.conf
systemctl restart apache2
```

¡Ya tenemos disponible en `drupal.localhost` nuestra web drupal lista para instalar!

## Post-Instalación

Después de instalar drupal, podremos instalar nuevos módulos que nos podrán ser de ayuda:

En `var/www/drupal` podemos ejecutar:

```terminal
sudo chmod g+w default/
composer require drupal/token
composer require drupal/ctools
composer require drupal/pathauto
composer require drupal/admin_toolbar
composer require drupal/devel
composer require drupal/module_filter
composer require drupal/bootstrap4
```

## Migraciones

Si estás migrando el proyecto de Drupal de una máquina a otra deberás tener en cuenta una serie de cosas.

- Importación de SQL

Deberás importar en `phpmyadmin` el `.sql` que te generó la migración. Si este fichero es más grande de lo que permite, deberás modificar `php.ini` y reiniciar el servicio.

- Copia de archivos

Copia los archivos dentro de la carpeta (en este ejemplo `var/www/drupal`) y ejecuta:

```terminal
composer update
```

Para que funcione correctamente deberás tener en cuenta que el proyecto migrado tenga un `composer.json` correctamente actualizado. Este comando generará su `composer.lock` correspondiente, instalando los módulos que tenía.
