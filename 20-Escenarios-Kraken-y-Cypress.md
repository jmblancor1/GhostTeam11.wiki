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

Se seleccionaron 20 escenarios para realizar pruebas automatizadas E2E tanto con Kraken como con Cypress.

| Id escenario  | Funcionalidad | Escenario    | Tipo de escenario |
|---------------|---------------|--------------|-------------------|
| 1             | Settings      | Acceder a las configuraciones de ghost: Información de publicación.    |Positivo           |
| 2             | Settings      | Acceder a las configuraciones de ghost: Metadatos                      |Positivo           |
| 3             | Settings      | Acceder a las configuraciones de ghost: Personas (staff)               |Mixto              |
| 4             | Settings      | Acceder a las configuraciones de ghost: Añadir código a una publicación|Positivo           |
| 5             | Settings      |              |                   |
| 6             | Pages         | **Crear una página correctamente:** 1) Ingresar a Ghost con credenciales 2) Dar clic en "Pages" 3) Dar clic en "New page" 4) En el título de la página, ingresar un texto no mayor a 255 caracteres 5) (Opcional) En el cuerpo de la página, ingresar un texto cualquiera 6) Dar clic en "Publish" 7) Dar clic en "Continue, final review" 8) Dar clic en "Publish page, right now" 9) Ir a la ULR de [páginas](https://ghost-grupo-11.onrender.com/ghost/#/pages) de Ghost 10) Se debe verificar que en la lista de páginas se encuentre la página creada y que se encuentre en estado "PUBLISHED" | Positivo|
| 7             | Pages         | **Borrar una página:** 1) Ingresar a Ghost con credenciales 2) Dar clic en "Pages" 3) Dar clic en "New page" 4) En el título de la página, ingresar un texto no mayor a 255 caracteres 5) (Opcional) En el cuerpo de la página, ingresar un texto cualquiera 6) Dar clic en "Publish" 7) Dar clic en "Continue, final review" 8) Dar clic en "Publish page, right now" 9) Ir a la ULR de [páginas](https://ghost-grupo-11.onrender.com/ghost/#/pages) de Ghost 10) Se debe verificar que en la lista de páginas se encuentre la página creada y que se encuentre en estado "PUBLISHED" 11) Dar clic en la página creada 12) Dar clic en el icono de cuadrado a la derecha de la opción "Unpublish" 13) Hacer scroll sobre el panel abierto al costado derecho 14) Dar clic en "Delete page" 15) Volver a dirigirse a la URL de [páginas](https://ghost-grupo-11.onrender.com/ghost/#/pages) 16) Verificar que ya no se encuentra la página creada en la lista | Positivo |
| 8             | Pages         | **Crear una página con título superior a 255 caracteres:** 1) Ingresar a Ghost con credenciales 2) Dar clic en "Pages" 3) Dar clic en "New page" 4) En el título de la página, ingresar un texto mayor a 255 caracteres 5) (Opcional) En el cuerpo de la página, ingresar un texto cualquiera 6) Dar clic en "Publish" 7) Verificar que se haya generado un aviso de validación fallida  | Negativo |
| 9             | Pages         | **Editar la hora de publicación de una página con una hora correcta:** 1) Ingresar a Ghost con credenciales 2) Dar clic en "Pages" 3) Dar clic en "New page" 4) En el título de la página, ingresar un texto no mayor a 255 caracteres 5) (Opcional) En el cuerpo de la página, ingresar un texto cualquiera 6) Dar clic en "Publish" 7) Dar clic en "Continue, final review" 8) Dar clic en "Publish page, right now" 9) Ir a la ULR de [páginas](https://ghost-grupo-11.onrender.com/ghost/#/pages) de Ghost 10) Se debe verificar que en la lista de páginas se encuentre la página creada y que se encuentre en estado "PUBLISHED" 11) Dar clic en la página creada 12) Dar clic en el icono de cuadrado a la derecha de la opción "Unpublish" 13) Limpiar el texto de hora que se encuentra en el panel desplegado a la derecha 14) Colocar una hora correcta en reemplazo de la anterior (00:00 - 23:59) 15) Recargar la página 16) Dar clic nuevamente en el icono de cuadrado y verificar que la nueva hora se encuentra setteada correctamente | Positivo |
| 10             | Pages         | **Editar la hora de publicación de una página con una hora correcta:** 1) Ingresar a Ghost con credenciales 2) Dar clic en "Pages" 3) Dar clic en "New page" 4) En el título de la página, ingresar un texto no mayor a 255 caracteres 5) (Opcional) En el cuerpo de la página, ingresar un texto cualquiera 6) Dar clic en "Publish" 7) Dar clic en "Continue, final review" 8) Dar clic en "Publish page, right now" 9) Ir a la ULR de [páginas](https://ghost-grupo-11.onrender.com/ghost/#/pages) de Ghost 10) Se debe verificar que en la lista de páginas se encuentre la página creada y que se encuentre en estado "PUBLISHED" 11) Dar clic en la página creada 12) Dar clic en el icono de cuadrado a la derecha de la opción "Unpublish" 13) Limpiar el texto de hora que se encuentra en el panel desplegado a la derecha 14) Colocar una hora correcta en reemplazo de la anterior (25:00) 15) Verificar que se genera el mensaje de error respecto a la hora errónea | Negativo |
| 11            | Posts/Drafts  | Debería crear y luego editar un borrador de post.(Kraken y Cypress).  |  Positivo                 |
| 12            | Posts/Drafts  | Debería crear un draft post sin descripción.(Kraken y Cypress).       |  Negativo                 |
| 13            | Posts/Drafts  | Debería eliminar un draft post creado.(Kraken).                       |  Positivo                 |
| 14            | Posts/Drafts  | Cancelar la eliminacion de un draft post creado.(Kraken)              |  Negativo                 |
| 15            | Posts/Drafts  | Crear Draft Post y publicarlo y verificarlo en posts Publicados.(Kraken)| Positivo                |
|               | Posts/Drafts  | Debería verificar la habilitación del boton publicar cuando el titulo tiene solo caracteres especiales.(Cypress).                       |  Negativo                 |
|               | Posts/Drafts  | Debería crear un draft post con título y descripción validando la cantidad de palabras.(Cypress)              |  Negativo                 |
|               | Posts/Drafts  | Debería crear un draft post con un título y contenido con caracteres especiales.(Cypress)| Negativo                |
| 16            | Members       |   **Crear un nuevo miembro exitosamente:** 1) Ingresar a Ghost con credenciales. 2) Dar click en "Members". 3) Dar click en "New member". 4) Ingresar en el campo nombre el nombre del miembro. 5) Ingresar en el campo email el correo del miembro. 6) Ingresar en el campo nota la nota que se le quiera añadir al miembro. 7) Dar click en "Save". 8) Dar click en "Members". 9) Recargar la página. 10) Verificar la creación buscando el miembro anteriormente creado por el email y darle click.|       Positivo          |
| 17            | Members       |        **Eliminar un nuevo miembro exitosamente:** 1) Ingresar a Ghost con credenciales. 2) Dar click en "Members". 3) Dar click en "New member". 4) Ingresar en el campo nombre el nombre del miembro. 5) Ingresar en el campo email el correo del miembro. 6) Ingresar en el campo nota la nota que se le quiera añadir al miembro. 7) Dar click en "Save". 8) Dar click en "Members". 9) Recargar la página. 10) Verificar la creación buscando el miembro anteriormente creado por el email y darle click. 11) Dar click en el botón dropdown con ícono de settings. 12) Dar click en "Delete member". 12) Validar que se abrió el modal con el título "Delete member account". 13) Dar click al botón "Delete member" del modal. 14) Valida si es exitoso al cerrar el modal y navegar en la lista.      |          Positivo         |
| 18            | Members       |        **Eliminar un nuevo miembro exitosamente:** 1) Ingresar a Ghost con credenciales. 2) Dar click en "Members". 3) Dar click en "New member". 4) Ingresar en el campo nombre el nombre del miembro. 5) Ingresar en el campo email el correo del miembro. 6) Ingresar en el campo nota la nota que se le quiera añadir al miembro. 7) Dar click en "Save". 8) Dar click en "Members". 9) Recargar la página. 10) Verificar la creación buscando el miembro anteriormente creado por el email y darle click. 11) En el perfil del miembro dar click en la opción "See all member activity". 12) Dar click en el botón filter. 13) Dar click en todos los checks del filtro, si están chequeados quitar el check de lo contrario chequearlo. 14) Repetir paso 13. 15) En los pasos 13 y 14 analizar la actividad del miembro.      |            Positivo       |
| 19            | Tags          |              |                   |
| 20            | Tags          |              |                   |