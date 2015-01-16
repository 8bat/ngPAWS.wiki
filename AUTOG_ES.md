**AUTOG**

Versión automática de [[GET|GET_ES]]

La búsqueda se hace por un objeto buscado en diferentes localidades en un orden de preferencia determinado. Esta búsqueda priorizada permite a Superglús saber qué objeto esta implicado si existe mas de un objeto con el mismo nombre (si el adjetivo no esta especificado) dependiendo de si el objeto esta puesto, en las manos, en la localidad actual o en un contenedor.

Prioridad:

* Localidad actual
* Llevado
* Puesto

Se supone que el jugador pretenderá coger antes un objeto que este en la localidad actual. Cuando se encuentra un objeto se le pasa a la acción GET, si no se encuentra ninguno el mensaje del sistema 8 (“No puedes hacer eso”) aparece. En cualquier caso las acciones [[NEWTEXT|NEWTEXT_ES]] y [[DONE|DONE_ES]] se ejecutan.

Ver también:

* [[AUTOD|AUTOD_S]]
* [[GET|GET_ES]]
