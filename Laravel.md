# Laravel con Vagrant

Guía de pasos a seguir para tener el proyecto a punto para el desarrollo. También incluye pasos básicos para la realización del proyecto.

*Laravel 8.6*

## Requisitos 📝

- Instalamos [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
- Instalamos [Git](https://git-scm.com/)
    - Podemos actualizarlo ejecutando en PowerShell como administrador `git update-git-for-windows`
- Instalamos [Vagrant](https://www.vagrantup.com/downloads.html) y reiniciamos

## Preparación del entorno

Abrimos `git bash` tras reiniciar:

- Actualizamos vagrant: `vagrant plugin update`
- Instalamos el box Homestead: `vagrant box add laravel/homestead`

Ahora tendremos que clonar el repositorio de `Homestead` en nuestro home.
En mi caso prefiero una carpeta padre llamada Laravel.

```terminal
git clone https://github.com/laravel/homestead.git ~/Laravel/Homestead
```

Accedemos a la carpeta y ejecutamos:

```terminal
cd Laravel/Homestead/
git checkout release
bash init.sh
```

Y modificamos el `Homestead.yaml` con nuestras preferencias:

```yaml
folders:
    - map: D:/Proyectos/Laravel
      to: /home/vagrant/Laravel

sites:
    - map: homestead.test
      to: /home/vagrant/Laravel/Project1/public
```

El apartado `folders` hace referencia a la carpeta que se sincronizará con la máquina virtual. Ahí es donde contendrá los proyectos.

El apartado `sites` hace referencia a la dirección donde redigirá al introducir el `map` en el navegador.

Generamos la pareja de claves pública/privada:

```bash
ssh-keygen -t rsa -C "you@homestead"
```

## Arranque e instalación de Laravel

Hasta ahora tenemos todo el entorno listo. Solo falta iniciar la máquina virtual e instalar Laravel.

*Ver [Vagrant](#Vagrant) para los comandos*

- Instalamos Laravel

```bash
composer global require laravel/installer
```

- Creación de un proyecto

La carpeta que hemos puesto en `folder` en este caso `Laravel`, será el home Directory de la máquina virtual. Nos movemos en ese directorio y creamos un proyecto:

```bash
laravel new Name
```

## Vagrant

Algunos comandos que podemos hacer dentro de la carpeta `Homestead` son:

- `vagrant up` para iniciar la máquina
- `vagrant halt` para apagar la máquina
. `vagrant ssh` para acceder a la máquina.
- `vagrant provision` para capturar los cambios en los ficheros de configuración.

## MySQL

Para conectar la BD a Laravel hay que configurar el fichero `.env`.

```env
DB_CONNECTION=mysql
DB_HOST=190.0.0.1
DB_PORT=4008
DB_DATABASE=testProject
DB_USERNAME=root
DB_PASSWORD=secure
```

Posteriormente, ejecutamos `php artisan migrate`.

⚠ En caso de olvidar la contraseña, se puede restaurar introduciendo:

```bash
mysql -u root
```

```sql
FLUSH PRIVILEGES;
ALTER USER 'root'@'localhost' IDENTIFIED BY 'new_password';
```

## Rutas
Las rutas para `web.php` han cambiado ligeramente en esta versión.

```php
use App\Http\Controllers\ProductoController;

Route::get('/', [ProductoController::class, 'index']);
```

## SCSS

El uso de SASS requiere de librerías para _compilarlo y convertirlo en CSS_. Para ello es necesario instalar `node.js` en nuestro proyecto. *Ejecutando en powershell (o terminal windows)*

```batch
npm install
```

Ahora tendremos que crear nuestros `.scss` en `/resources/sass`. Una vez añadido tenemos que añadir la siguiente linea en `webpack.mix.js` *(en caso de querer otro scss diferente a `app.scss`*:

```javascript
.sass('resources/sass/welcome.scss', 'public/css')
```

Para compilarlo tendremos que hacer:

```batch
npm run dev
```

O también podemos hacerlo de forma automática haciendo

```batch
npm run watch
```

Para linkear nuestro CSS a nuestro `.blade` deberemos añadir las siguientes líneas:

```html
<link href="{{asset('css/welcome.css')}}" rel="stylesheet">
```

## Bootstrap

Para añadir bootstrap a nuestro proyecto, deberemos añadir `laravel/ui` y posteriormente bootstrap.

```bash
composer require laravel/ui
php artisan ui bootstrap
```

Ahora tendremos que instalar las dependencias faltantes con node

```batch
npm install
```

En nuestras hojas de estilo, deberemos añadir:

```scss
// Variables
@import 'variables';

// Bootstrap
@import '~bootstrap/scss/bootstrap';
```

y en el html, al final del body:

```html
<script src='{{'js/bootstrap.js'}}'></script>
```

## Crear Modelo

Para crear un modelo para interacturar en la base de datos deberemos:

```batch
php artisan make:model Producto -cmr
```

Se nos creará una migración en la carpeta `migrations`. Accedemos y deberemos colocar las columnas que deseamos. Por ejemplo:

```php
Schema::create('productos', function (Blueprint $table) {
    $table->bigIncrements('id');
    $table->string('nombre');
    $table->string('descripcion');
    $table->timestamps();
});
```

Para configurar los campos (longitud o similar) deberemos ir a `AppServiceProvider.php` que se encuentra en `App > Providers`.

En la función `boot()` podremos colocar lo que deseamos como por ejemplo:

```php
public function boot(){
  Schema::defaultStringLength(191);
}
```

Y migramos a la base de datos:

```batch
php artisan migrate
```

## Operaciones en BD

- Para editar un elemento en la base de datos podemos hacer:

```php
public function edit($id)
    {
        //
        $producto = Producto::query()->findOrFail($id);
        return View('edit', compact('producto'));
    }
```

- Para actualizarlo:

```php
public function update(Request $request, $id)
    {
        $producto = Producto::findOrFail($id);
        $producto->nombre = $request->nombre;
        $producto->descripcion = $request->descripcion;
        $producto->precio = $request->precio;
        $producto->save();
        return redirect('/') -> with('msg', $producto->nombre . ' se ha actualizado correctamente');
    }
```

- Para eliminarlo:

```php
public function destroy($id)
    {
        $producto = Producto::query()->findOrFail($id);
        $producto->delete();
        return redirect('/') -> with('msg', $producto->nombre . ' se ha borrado correctamente');
    }
```

- Para guardar un nuevo elemento:

```php
public function store(Request $request)
    {
        $validator = Validator::make($request->all(), [
            'nombre' => 'required',
            'descripcion' => 'required',
            'precio' => 'required'
        ]);

        if($validator->fails()){
            return redirect('/add')
                -> withErrors($validator)
                -> withInput();
        }

        $producto = new Producto;
        $producto -> nombre = $request->nombre;
        $producto -> descripcion = $request->descripcion;
        $producto -> precio = $request->precio;
        $producto->save();
        return redirect('/')->with('msg', 'Se ha creado ' . $producto->nombre . ' correctamente');
    }
```

- Para mostrar todos:

```php
public function index()
    {
        $productos = Producto::all();
        return view('welcome', compact('productos'));
    }
```