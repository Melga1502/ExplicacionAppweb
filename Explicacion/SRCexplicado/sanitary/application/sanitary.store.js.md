# Explicacion de sanitary/application/sanitary.store.js

## Ubicacion

Archivo original: `anitec-frontend/src/sanitary/application/sanitary.store.js`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Store de Pinia. Guarda datos del modulo, carga informacion desde la API y contiene funciones para consultar, agregar, actualizar o eliminar datos.

Pertenece a: Sanitary, encargado de eventos sanitarios e historial clinico.

Capa application: guarda estado, funciones principales y comunicacion entre vistas y datos.

## Tecnologias y recursos usados

- `import {defineStore} from "pinia";`: Importa Pinia para crear stores de estado.
- `import {computed, ref} from "vue";`: Importa funciones de Vue como `ref`, `computed` u `onMounted` para manejar estado y ciclo de vida.
- `import {SanitaryApi} from "../infrastructure/sanitary-api.js";`: Importa una clase de API para comunicarse con endpoints.
- `import {HealthEventAssembler} from "../infrastructure/health-event.assembler.js";`: Importa un assembler para convertir respuestas de API a entidades.

## Explicacion detallada de funciones, clases, constructores y constantes

### Funcion: fetchHealthEvents

Bloque de codigo:

```js
function fetchHealthEvents() {
        return api.getHealthEvents().then(response => {
            healthEvents.value = HealthEventAssembler.toEntitiesFromResponse(response);
            loaded.value = true;
        }).catch(error => errors.value.push(error));
    }
```

Explicacion:

- **Que es:** `fetchHealthEvents` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** carga datos desde la API y actualiza el estado local.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: getHealthEventById

Bloque de codigo:

```js
function getHealthEventById(id) {
        let selectedHealthEvent = null;

        for (let i = 0; i < healthEvents.value.length; i++) {
            const event = healthEvents.value[i];

            if (Number(event.id) === Number(id)) {
                selectedHealthEvent = event;
            }
        }

        return selectedHealthEvent;
    }
```

Explicacion:

- **Que es:** `getHealthEventById` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** busca y devuelve informacion especifica.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: addHealthEvent

Bloque de codigo:

```js
function addHealthEvent(event) {
        return api.createHealthEvent(event).then(response => healthEvents.value.push(HealthEventAssembler.toEntityFromResource(response.data)))
            .catch(error => errors.value.push(error));
    }
```

Explicacion:

- **Que es:** `addHealthEvent` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** agrega un registro nuevo.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: updateHealthEvent

Bloque de codigo:

```js
function updateHealthEvent(event) {
        return api.updateHealthEvent(event).then(response => {

            const updated = HealthEventAssembler.toEntityFromResource(response.data);

            let index = -1;

            for (let i = 0; i < healthEvents.value.length; i++) {
                const item = healthEvents.value[i];

                if (Number(item.id) === Number(updated.id)) {
                    index = i;
                }
            }

            if (index !== -1) healthEvents.value[index] = updated;
        }).catch(error => errors.value.push(error));
    }
```

Explicacion:

- **Que es:** `updateHealthEvent` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** actualiza un registro existente.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: deleteHealthEvent

Bloque de codigo:

```js
function deleteHealthEvent(event) {
        return api.deleteHealthEvent(event.id).then(() => {
            const newHealthEvents = [];

            healthEvents.value.forEach(item => {
                if (Number(item.id) !== Number(event.id)) {
                    newHealthEvents.push(item);
                }
            });

            healthEvents.value = newHealthEvents;
        }).catch(error => errors.value.push(error));
    }
```

Explicacion:

- **Que es:** `deleteHealthEvent` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** elimina o desasigna un registro.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Computed: pendingAlerts

Bloque de codigo:

```js
const pendingAlerts = computed(() => {
        let total = 0;

        healthEvents.value.forEach(event => {
            if (event.nextDueDate) {
                total++;
            }
        });

        return total;
    });
```

Explicacion:

- **Que es:** `pendingAlerts` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Constante: healthEvents

Bloque de codigo:

```js
const healthEvents = ref([]);
```

Explicacion:

- **Que es:** `healthEvents` es una constante usada en este archivo.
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
import {SanitaryApi} from "../infrastructure/sanitary-api.js";
import {HealthEventAssembler} from "../infrastructure/health-event.assembler.js";

const api = new SanitaryApi();

const useSanitaryStore = defineStore('sanitary', () => {

    const healthEvents = ref([]);

    const errors = ref([]);

    const loaded = ref(false);

    const pendingAlerts = computed(() => {
        let total = 0;

        healthEvents.value.forEach(event => {
            if (event.nextDueDate) {
                total++;
            }
        });

        return total;
    });

    function fetchHealthEvents() {
        return api.getHealthEvents().then(response => {
            healthEvents.value = HealthEventAssembler.toEntitiesFromResponse(response);
            loaded.value = true;
        }).catch(error => errors.value.push(error));
    }

    function getHealthEventById(id) {
        let selectedHealthEvent = null;

        for (let i = 0; i < healthEvents.value.length; i++) {
            const event = healthEvents.value[i];

            if (Number(event.id) === Number(id)) {
                selectedHealthEvent = event;
            }
        }

        return selectedHealthEvent;
    }

    function addHealthEvent(event) {
        return api.createHealthEvent(event).then(response => healthEvents.value.push(HealthEventAssembler.toEntityFromResource(response.data)))
            .catch(error => errors.value.push(error));
    }

    function updateHealthEvent(event) {
        return api.updateHealthEvent(event).then(response => {

            const updated = HealthEventAssembler.toEntityFromResource(response.data);

            let index = -1;

            for (let i = 0; i < healthEvents.value.length; i++) {
                const item = healthEvents.value[i];

                if (Number(item.id) === Number(updated.id)) {
                    index = i;
                }
            }

            if (index !== -1) healthEvents.value[index] = updated;
        }).catch(error => errors.value.push(error));
    }

    function deleteHealthEvent(event) {
        return api.deleteHealthEvent(event.id).then(() => {
            const newHealthEvents = [];

            healthEvents.value.forEach(item => {
                if (Number(item.id) !== Number(event.id)) {
                    newHealthEvents.push(item);
                }
            });

            healthEvents.value = newHealthEvents;
        }).catch(error => errors.value.push(error));
    }

    return { healthEvents, errors, loaded, pendingAlerts, fetchHealthEvents, getHealthEventById, addHealthEvent, updateHealthEvent, deleteHealthEvent };
});

export default useSanitaryStore;

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Store de Pinia. Guarda datos del modulo, carga informacion desde la API y contiene funciones para consultar, agregar, actualizar o eliminar datos.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
