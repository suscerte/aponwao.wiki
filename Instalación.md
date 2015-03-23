El conjunto de instrucciones sobre cómo establecer todo a punto para tener las herramientas de desarrollo con las configuraciones del proyecto.

# Versión 2.X (Python)

## Instalación de PyQt4 y SIP

`aptitude install python-qt4 python-sip`

## Entorno de desarrollo
### Python-PIP
Como su nombre lo indica (Python Installation Package), es un paquete para instalación de python que nos permite instalar los paquetes python en una versión determinada y actualizada haciendo uso del repositorio python directamente.

**Instalación:**

`# aptitude install python-pip`

Hay que tener en consideración que debemos tener python-pip actualizado, así que lo actualizaremos con el mismo paquete pip:

**Actualización:**

`# pip install --upgrade pip`

### Virtualenv
Es una herramienta que permite hacer un entorno de desarrollo en un directorio controlado como si fuera una jaula. Permite el manejo de versiones específicas de paquetes específicos de python, sin que tenga conflictos con otros paquetes de otros proyectos o incluso del sistema operativo mismo.

**Instalación:**

`pip install virtualenv`

**Configuración:**

1) Creación de directorios del entorno virtual:

`virtualenv virtualenv`

Esto nos creará un directorio con una estructura predeterminada para virtualizar un entorno de desarrollo con python.

2) Activación del entorno de desarrollo:

`source virtualenv/bin/activate` ó `. virtualenv/bin/activate`

Esto nos debería activar el entorno de desarrollo. Siempre que empecemos un nuevo día y empecemos a programar, no hace falta el paso 1, sólo con el paso 2 bastará para tener los paquetes ya instalados en nuestro entorno de desarrollo.

## Enlazando PyQt4 y SIP en nuestro virtualenv

Paquetes como PyQt4 y SIP, no se encuentran disponibles en los repositorios pip, por tanto, es necesario que los instalemos a través de aptitude y añadirlos a nuestro entorno de desarrollo con un enlace simbólico de la siguiente manera:

`ln -s /usr/lib/python2.7/dist-packages/PyQt4/ virtualenv/local/lib/python2.7/site-packages/`

`ln -s /usr/lib/python2.7/dist-packages/sip.so virtualenv/local/lib/python2.7/site-packages/`
