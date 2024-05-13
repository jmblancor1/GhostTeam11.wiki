# Funcionalidades

Se seleccionaron las siguientes funcionalidades de Ghost sobre las que se ejecutaron las pruebas automatizadas E2E.

## 1. Settings:
Para los usuarios de Ghost, se puede utilizar un archivo de configuración personalizado para anular el comportamiento predeterminado de Ghost. Esto le proporciona una variedad de opciones para configurar su publicación según sus necesidades.

## 2. Pages:

La funcionalidad de "Pages" permite a los administradores gestionar todas las acciones relacionadas con la publicación de páginas usando Ghost. Entre estas acciones se encuentran la creación, edición, eliminación, publicación al momento y publicación de manera programada de páginas.

## 3. Posts:
La funcionalidad de “Draft” es un apartado de Posts que permite a los administradores del sitio web gestionar los post con la categoría draft, esta subcatecoria de post tiene las operaciones: adición, edición y eliminación de posts con estado drafts.

## 4. Members:

La funcionalidad de “Members” permite a los administradores del sitio web gestionar los usuarios registrados, incluyendo la adición, edición y eliminación de miembros.

## 5. Tags:

La funcionalidad de “Tags” es una herramienta para organizar, buscar y relacionar el contenido dentro de un sitio web, lo que mejora la experiencia del usuario y facilita la gestión del contenido para los creadores.

# Escenarios

Se seleccionaron 10 escenarios para realizar pruebas automatizadas E2E parala version 3.42.9 de ghost.

| Id escenario  | Funcionalidad | Escenario    | Tipo de escenario |
|---------------|---------------|--------------|-------------------|
| 1             | Settings      | **Acceder a las configuraciones de ghost: Información de publicación.** 1) Ingresar a Ghost con credenciales 2) Dar clic en "General" 3) En el apartado "Title & description" dar clic en el botón "Expand" 4) Ingresar un título y una descripción para la publicación. 5) Clic en el botón "Save settings"   |Positivo           |
| 2             | Settings      |  **Acceder a las configuraciones de ghost: Metadatos.** 1) Ingresar a Ghost con credenciales 2) Dar clic en "General" 3) En el apartado "Site meta setting > Meta data" dar clic en el botón "Expand" 4) Ingresar un título para el metadato. 5) Clic en el botón "Save settings" |Positivo           |
| 3             | Pages         | **Crear una página correctamente:** 1) Ingresar a Ghost con credenciales 2) En el menú lateral izquierdo bajo el apartado de "Manage" seleccionar la opción "Pages" 3) Dar clic en el botón verde "New page" 4) En el título de la página, ingresar un texto no mayor a 255 caracteres 5) (Opcional) En el cuerpo de la página, ingresar un texto que describa la publicación 6) En la opción superior derecha dar clic en "Publish" 7) Seleccionar la fecha actual o posterior 8) Dar clic en el botón azul "Publish" | Positivo|
| 4             | Pages         | **Listar publicaciones creadas:** 1) Ingresar a Ghost con credenciales 2) En el menú lateral izquierdo bajo el apartado de "Manage" seleccionar la opción [Pages](https://ghost-3.onrender.com/ghost/#/pages) de Ghost 3) Verificar que en la lista de páginas se encuentre la página creada y que se encuentre en estado "PUBLISHED" | Positivo|

