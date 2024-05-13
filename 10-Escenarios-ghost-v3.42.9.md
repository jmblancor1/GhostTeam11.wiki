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
| 3             | Settings      | **Acceder a las configuraciones de ghost: Personas (staff).** 1) Ingresar a Ghost con credenciales 2) En el menú lateral izquierdo seleccionar la opción "Staff" 3) Dar clic en el botón verde "Invite people" 4) Digitar el email 5) Seleccionar un rol en menu desplegable 6) Dar clic en el botón "Send invitation now"        |Mixto              |
| 4             | Settings      | **Acceder a las configuraciones de ghost: Añadir código a una publicación.** Ingresar a Ghost con credenciales 2)  En el menú lateral izquierdo bajo el apartado de "Settings" seleccionar la opción dar clic en "Code injection" 3) Ingresar un texto para el encabezado y/o pie de pagina del sitio 5) Dar clic en el botón azul "Save" |Positivo           |
| 5             | Settings      | **Acceder a las configuraciones de ghost: Descargar todas las publicaciones y configuraciones en un único archivo JSON.** Ingresar a Ghost con credenciales 2) En el menú lateral izquierdo bajo el apartado de "Settings" seleccionar la opción "Labs" 3) En el apartado "Migration options en "Export your content" dar clic en el botón "Export" |Positivo           |
| 6            | Posts         | **Debería crear y luego editar un borrador de post.(Kraken y Cypress).** 1) Ingresar a Ghost con credenciales. 2) Dar click en "post/drafts". 3) Dar click en "New post". 4) Ingresar en el campo tittle del post. 5) Ingresar la descripción del post. 6) Dar click en "Publish". 7) Dar click en "Editor". 8) Cambiar el titulo de post. 9) Borrar y escribir la descripción del post. 10) Click en el botón "publish". 11)validar el mesnaje de exitos 12) Validar se muestre en listado de posts/drafts.    |  Positivo                 |
| 7            | Posts         | **Crear Draft Post y publicarlo y verificarlo en posts Publicados.** 1) Ingresar a Ghost con credenciales. 2) Dar click en "post/drafts". 3) Dar click en "New post". 4) Ingresar en el campo tittle del post. 5) Ingresar la descripción del post. 6) Dar click en "Publish". 7) Dar click en "Continue, final review". 8) Dar click en el botón "Publish post, right now". 9)  Valida si es exitoso en el listado de post publicados. | Positivo                |
