# Información general

[Django](https://www.djangoproject.com) es un Framework de desarrollo web de Python que aplica el patrón MVC (Modelo Vista Controlador), aunque con otro nombre, Modelo Vista Template, donde:

* **Modelo:** Son las partes donde se maneja todo el tema de los datos (base de datos).
* **Vista:** Son las partes donde se maneja toda la lógica de negocio o funcionalidades (Backend).
* **Template:** Son las partes donde se maneja toda la parte de UI (Frontend).

Además, tiene una base SQLite3 integrada que se construye Code First.

*¿Qué es Code First?* Básicamente que la Base de datos se construye a partir de clases de la Programación Orientada a Objetos (OOP), lo cual no ocurre cuando se hace *Database First*.

Usaremos como sistema de control de versiones a Git integrado con GitHub.

Mi objetivo con este curso es hacer algo bastante general, por tanto no entraré en muchos detalles y mostraré lo más importante.

# Prerrequisitos

Instalar python y pip.

# Instalar Django

En la consola pones:

```
pip install django
```

# Crear un proyecto de Django

En la consola viajamos hasta donde queremos crear el proyecto y colocamos:

```
py -m django startproject schoolmanagement
```

Para probar que todo haya salido bien

```
cd schoolmanagement
py manage.py runserver
```

Ahora vamos a [http://localhost:8000/](http://localhost:8000/).

**Nota:** Cambiemosle el nombre a la carpeta del proyecto y le ponemos schoolmanagementproject porque dentro hay una carpeta llamada igual.
