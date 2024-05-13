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
| 5| Members       |   **Crear un nuevo miembro exitosamente:** 1) Ingresar a Ghost con credenciales. 2) Dar click en "Members". 3) Dar click en "New member". 4) Ingresar en el campo nombre el nombre del miembro. 5) Ingresar en el campo email el correo del miembro. 6) Ingresar en el campo nota la nota que se le quiera añadir al miembro. 7) Dar click en "Save". 8) Dar click en "Members". 9) Recargar la página. 10) Verificar la creación buscando el miembro anteriormente creado por el email y darle click.|       Positivo          |
|6 | Members       |        **Eliminar un nuevo miembro exitosamente:** 1) Ingresar a Ghost con credenciales. 2) Dar click en "Members". 3) Dar click en "New member". 4) Ingresar en el campo nombre el nombre del miembro. 5) Ingresar en el campo email el correo del miembro. 6) Ingresar en el campo nota la nota que se le quiera añadir al miembro. 7) Dar click en "Save". 8) Dar click en "Members". 9) Recargar la página. 10) Verificar la creación buscando el miembro anteriormente creado por el email y darle click. 11) Dar click en "Delete member". 12) Validar que se abrió el modal con el título "Delete member account". 13) Dar click al botón "Delete member" del modal. 14) Valida si es exitoso al cerrar el modal y navegar en la lista.      |          Positivo         |
|7 | Tags          |      **Crear un nuevo tag exitosamente:** 1) Ingresar a Ghost con credenciales. 2) Dar click en "Tags". 3) Dar click en "New tag". 4) Ingresar en el campo nombre el nombre del tag. 5) Ingresar en el campo color el color del tag. 6) Ingresar en el campo slug el valor que corresponda. 7) Dar click en "Save". 8) Dar click en "Tags". 9) Verificar la creación buscando el tag anteriormente creado y darle click.        |           Positivo        |
| 8| Tags          |       **Eliminar un tag exitosamente:** 1) Ingresar a Ghost con credenciales. 2) Dar click en "Tags". 3) Dar click en "New tag". 4) Ingresar en el campo nombre el nombre del tag. 5) Ingresar en el campo color el color del tag. 6) Ingresar en el campo slug el valor que corresponda. 7) Dar click en "Save". 8) Dar click en "Tags". 9) Verificar la creación buscando el tag anteriormente creado y darle click. 10) En el detalle del tag dar click a la opción  "Delete tag". 11) Validar que se abrió el modal con el título "Are you sure you want to delete this tag?". 12) Dar click al botón "Delete" del modal. 14) Valida si es exitoso al cerrar el modal y navegar en la lista.       |          Positivo         |
| 9| Posts|   **Debería crear y luego editar un borrador de post:** 1) Ingresar a Ghost con credenciales. 2) Dar click en "post/drafts". 3) Dar click en "New post". 4) Ingresar en el campo tittle del post. 5) Ingresar la descripción del post. 6) Dar click en "Publish". 7) Dar click en "Editor". 8) Cambiar el titulo de post. 9) Borrar y escribir la descripción del post. 10) Click en el botón "publish". 11)validar el mesnaje de exitos 12) Validar se muestre en listado de posts/drafts.|       Positivo          |
| 10| Posts|       **Crear Draft Post y publicarlo y verificarlo en posts Publicados:** 1) Ingresar a Ghost con credenciales. 2) Dar click en "post/drafts". 3) Dar click en "New post". 4) Ingresar en el campo tittle del post. 5) Ingresar la descripción del post. 6) Dar click en "Publish". 7) Dar click en "Continue, final review". 8) Dar click en el botón "Publish post, right now". 9) Valida si es exitoso en el listado de post publicados.      |          Positivo         |