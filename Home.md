# Aponwao

## Descripción
Aplicación para firma electrónica de archivos PDF

## Repositorio y ramas

El repositorio principal de Aponwao se encuentra alojado en [GitHub](https://github.com/suscerte/aponwao).

Dado que se asegura la mantenibilidad del proyecto en distintos lenguajes/plataformas, sus ramas se mantendrán de la siguiente forma:

`
master/

└── LENGUAJE/

    ├── develop

    │   └── feature/<nombre_de_funcionalidad>

    └── master

        └── hotfix/<nombre_de_correccion>
`

Por ejemplo:

`
master/

└── Java

    ├── develop

    │   └── feature/soporte_tarjetas

    └── master

        └── hotfix/imagen_distorcionada
`

De esta forma, al hacer un `git branch -r` podríamos observar algo como:
`
master/java

master/hotfix/imagen_distorcionada

develop/java

develop/feature/soporte_tarjetas
`

### Ramas
Para entender un poco el flujo del código, se explicará desde los hijos hacia los padres:
 * feature: Se alojará el código de las funcionalidades nuevas de la herramienta. Una vez culminada, probada y aprobada se moverá a master/<lenguaje>
 * hotfix: Se utilizará la rama sólo para correcciones provenientes de master, correcciones de seguridad, de emergencia que necesiten ser retornadas a master/<lenguaje> sin necesidad de pasar por la rama develop
 * master/<lenguaje>: Es la rama que contendrán la última versión estable de la herramienta desarrollada en un lenguaje específico. Se utilizará la rama para liberación. Cuando se establezca una versión o tag 1.X o 2.X, se subirá a master para generar el tag.