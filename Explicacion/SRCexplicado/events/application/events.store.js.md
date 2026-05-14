# Explicacion de events/application/events.store.js

## Ubicacion

Archivo original: `anitec-frontend/src/events/application/events.store.js`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Store de Pinia. Guarda datos del modulo, carga informacion desde la API y contiene funciones para consultar, agregar, actualizar o eliminar datos.

Pertenece a: Events, encargado del calendario y actividades programadas.

Capa application: guarda estado, funciones principales y comunicacion entre vistas y datos.

## Tecnologias y recursos usados

- `import {defineStore} from "pinia";`: Importa Pinia para crear stores de estado.
- `import {computed, ref} from "vue";`: Importa funciones de Vue como `ref`, `computed` u `onMounted` para manejar estado y ciclo de vida.
- `import {EventsApi} from "../infrastructure/events-api.js";`: Importa una clase de API para comunicarse con endpoints.
- `import {FarmEventAssembler} from "../infrastructure/farm-event.assembler.js";`: Importa un assembler para convertir respuestas de API a entidades.

## Explicacion detallada de funciones, clases, constructores y constantes

### Funcion: fetchEvents

Bloque de codigo:

```js
function fetchEvents() {
        return api.getEvents().then(response => {
            events.value = FarmEventAssembler.toEntitiesFromResponse(response);
            loaded.value = true;
        }).catch(error => errors.value.push(error));
    }
```

Explicacion:

- **Que es:** `fetchEvents` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** carga datos desde la API y actualiza el estado local.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: getEventById

Bloque de codigo:

```js
function getEventById(id) {
        let selectedEvent = null;

        for (let i = 0; i < events.value.length; i++) {
            const event = events.value[i];

            if (Number(event.id) === Number(id)) {
                selectedEvent = event;
            }
        }

        return selectedEvent;
    }
```

Explicacion:

- **Que es:** `getEventById` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** busca y devuelve informacion especifica.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: addEvent

Bloque de codigo:

```js
function addEvent(event) {
        return api.createEvent(event).then(response => events.value.push(FarmEventAssembler.toEntityFromResource(response.data)))
            .catch(error => errors.value.push(error));
    }
```

Explicacion:

- **Que es:** `addEvent` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** agrega un registro nuevo.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: updateEvent

Bloque de codigo:

```js
function updateEvent(event) {
        return api.updateEvent(event).then(response => {

            const updated = FarmEventAssembler.toEntityFromResource(response.data);

            let index = -1;

            for (let i = 0; i < events.value.length; i++) {
                const item = events.value[i];

                if (Number(item.id) === Number(updated.id)) {
                    index = i;
                }
            }

            if (index !== -1) events.value[index] = updated;
        }).catch(error => errors.value.push(error));
    }
```

Explicacion:

- **Que es:** `updateEvent` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** actualiza un registro existente.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: deleteEvent

Bloque de codigo:

```js
function deleteEvent(event) {
        return api.deleteEvent(event.id).then(() => {
            const newEvents = [];

            events.value.forEach(item => {
                if (Number(item.id) !== Number(event.id)) {
                    newEvents.push(item);
                }
            });

            events.value = newEvents;
        }).catch(error => errors.value.push(error));
    }
```

Explicacion:

- **Que es:** `deleteEvent` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** elimina o desasigna un registro.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Computed: highPriorityCount

Bloque de codigo:

```js
const highPriorityCount = computed(() => {
        let total = 0;

        events.value.forEach(event => {
            if (event.priority === 'Alta') {
                total++;
            }
        });

        return total;
    });
```

Explicacion:

- **Que es:** `highPriorityCount` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Constante: events

Bloque de codigo:

```js
const events = ref([]);
```

Explicacion:

- **Que es:** `events` es una constante usada en este archivo.
- **Para que sirve:** guarda un dato reactivo que puede actualizar la interfaz.

### Constante: errors

Bloque de codigo:

```js
const errors = ref([]);
```

Explicacion:

- **Que es:** `errors` es una constante usada en este archivo.
- **Para que sirve:** guarda un dato reactivo que puede actualizar la interfaz.

### Constante: loaded

Bloque de codigo:

```js
const loaded = ref(false);
```

Explicacion:

- **Que es:** `loaded` es una constante usada en este archivo.
- **Para que sirve:** guarda un dato reactivo que puede actualizar la interfaz.

## Flujo general del archivo

1. Primero se preparan imports, variables o configuraciones iniciales.
2. El store guarda el estado principal del modulo.
3. Las funciones cargan datos, buscan registros, agregan, actualizan o eliminan.
4. Las vistas usan este store para no repetir logica.

## Codigo completo del archivo

Este es el archivo completo para ubicar cada bloque explicado. Tiene 91 lineas.

```js
import {defineStore} from "pinia";
import {computed, ref} from "vue";
import {EventsApi} from "../infrastructure/events-api.js";
import {FarmEventAssembler} from "../infrastructure/farm-event.assembler.js";

const api = new EventsApi();

const useEventsStore = defineStore('events', () => {

    const events = ref([]);

    const errors = ref([]);

    const loaded = ref(false);

    const highPriorityCount = computed(() => {
        let total = 0;

        events.value.forEach(event => {
            if (event.priority === 'Alta') {
                total++;
            }
        });

        return total;
    });

    function fetchEvents() {
        return api.getEvents().then(response => {
            events.value = FarmEventAssembler.toEntitiesFromResponse(response);
            loaded.value = true;
        }).catch(error => errors.value.push(error));
    }

    function getEventById(id) {
        let selectedEvent = null;

        for (let i = 0; i < events.value.length; i++) {
            const event = events.value[i];

            if (Number(event.id) === Number(id)) {
                selectedEvent = event;
            }
        }

        return selectedEvent;
    }

    function addEvent(event) {
        return api.createEvent(event).then(response => events.value.push(FarmEventAssembler.toEntityFromResource(response.data)))
            .catch(error => errors.value.push(error));
    }

    function updateEvent(event) {
        return api.updateEvent(event).then(response => {

            const updated = FarmEventAssembler.toEntityFromResource(response.data);

            let index = -1;

            for (let i = 0; i < events.value.length; i++) {
                const item = events.value[i];

                if (Number(item.id) === Number(updated.id)) {
                    index = i;
                }
            }

            if (index !== -1) events.value[index] = updated;
        }).catch(error => errors.value.push(error));
    }

    function deleteEvent(event) {
        return api.deleteEvent(event.id).then(() => {
            const newEvents = [];

            events.value.forEach(item => {
                if (Number(item.id) !== Number(event.id)) {
                    newEvents.push(item);
                }
            });

            events.value = newEvents;
        }).catch(error => errors.value.push(error));
    }

    return { events, errors, loaded, highPriorityCount, fetchEvents, getEventById, addEvent, updateEvent, deleteEvent };
});

export default useEventsStore;

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Store de Pinia. Guarda datos del modulo, carga informacion desde la API y contiene funciones para consultar, agregar, actualizar o eliminar datos.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
