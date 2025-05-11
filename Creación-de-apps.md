Antes que nada, vamos a hacer migraciones (más adelante explico para qué es eso). Nos ubicamos dentro de la carpeta del proyecto y ejecutamos:

```
py manage.py migrate
```

# Git & GitHub

Ahora, antes de continuar la creación de Apps de Django, vamos a crear el repositorio local con git. Para ello tienes que tener instalado [git](https://git-scm.com).

Para iniciar el repositorio local, realizar el siguiente comando:

```
git init
```

Luego, para mandar todos los cambios a la Staging Area, realizar el siguiente comando:

```
git add .
```

Luego, para hacer nuestro primer commit al repositorio local, realizamos el siguiente comando:

```
git commit -m "ADD: Primer Commit"
```

Ahora, tenemos que conectar nuestro repositorio en línea. Para ello creamos un repositorio nuevo en GitHub y lo conectamos de la siguiente manera (**le debes cambiar el link por el link de tu repositorio remoto**):

```
git remote add origin https://github.com/Manco312/SchoolManagement---Ejemplo-de-Django.git
git branch -M main
git push -u origin main
```

Con ese comando push ya logramos subir todos los cambios al repositorio de GitHub.

**Nota:** Recordar realizar más commits y push a medida que siguen el tutorial.

# Crear una App

Las apps en Django representan los componentes de la Aplicación Web que vamos a crear. Por ahora solo tengamos un componente, que será el de registro de escuelas y estudiantes. Llamemoslo **studentreg**. Para crear la app ejecutamos el siguiente comando en la consola (estando en la carpeta del proyecto).

```
py manage.py startapp studentreg
```

Luego, registremos la app en el archivo settings.py de la carpeta schoolmanagement. Modificamos así la parte de apps del archivo:

```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'studentreg', # Custom app para registro de estudiantes
]
```
