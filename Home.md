# INEI - OTIN #
## PROYECTO WALLET ##
***
Wallet es una aplicación web para gestionar las finanzas personales, como son el ingreso y egreso diario de dinero.
Realizado con el framework PHP Laravel 5.2 y componentes JavaScript.

***
### REQUERIMIENTOS ###

Los requerimientos necesarios para el proyecto son:
* **PHP 5.5.9** minimo
* Tener PHP disponible desde la consola
* Editor de Texto
* Internet


***
### INSTALACIÓN Y CONFIGURACIÓN ###

Se va proceder a instalar el framework **Laravel** usado para el _Proyecto Wallet_ y realizar la configuración base para su funcionamiento.

 1. Descargar proyecto [https://www.dropbox.com/s/y5hrvv30r7ckg4c/wallet.rar?dl=1](https://www.dropbox.com/s/y5hrvv30r7ckg4c/wallet.rar?dl=1)
 2. Descomprimir en la carpeta `wallet`
 3. Ubicar su consola en la carpeta `wallet`
 4. Crear el archivo SQLite: `touch ./database/database.sqlite`
 5. Ejecutar el comando `php artisan make:auth`
 6. Ejecutar el comando `php artisan migrate:install && php artisan migrate`
 7. Activar el servidor web integrado `php artisan serve`

Con todo lo anterior tenemos nuestra instalación de **Laravel** funcionando. 

Si vamos a la ruta [Localhost](http://localhost:8000) debemos ver la siguiente:

![LARAVEL WELCOME](https://cdn.pbrd.co/images/1ovn0NkH.png)

###[Siguiente: LOGIN](https://github.com/LaravelPeru/wallet/wiki/Login)###
