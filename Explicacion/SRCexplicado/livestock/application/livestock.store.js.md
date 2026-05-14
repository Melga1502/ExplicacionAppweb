# Explicacion de livestock/application/livestock.store.js

## Ubicacion

Archivo original: `anitec-frontend/src/livestock/application/livestock.store.js`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Store de Pinia. Guarda datos del modulo, carga informacion desde la API y contiene funciones para consultar, agregar, actualizar o eliminar datos.

Pertenece a: Livestock, encargado de animales, fincas/hatos y datos productivos.

Capa application: guarda estado, funciones principales y comunicacion entre vistas y datos.

## Tecnologias y recursos usados

- `import {defineStore} from "pinia";`: Importa Pinia para crear stores de estado.
- `import {computed, ref} from "vue";`: Importa funciones de Vue como `ref`, `computed` u `onMounted` para manejar estado y ciclo de vida.
- `import {LivestockApi} from "../infrastructure/livestock-api.js";`: Importa una clase de API para comunicarse con endpoints.
- `import {AnimalAssembler} from "../infrastructure/animal.assembler.js";`: Importa un assembler para convertir respuestas de API a entidades.
- `import {HerdAssembler} from "../infrastructure/herd.assembler.js";`: Importa un assembler para convertir respuestas de API a entidades.
- `import useIamStore from "../../iam/application/iam.store.js";`: Importa un store para leer o modificar datos compartidos.

## Explicacion detallada de funciones, clases, constructores y constantes

### Funcion: fetchAnimals

Bloque de codigo:

```js
function fetchAnimals() {
        return api.getAnimals().then(response => {
            animals.value = AnimalAssembler.toEntitiesFromResponse(response);
            loaded.value = true;
        }).catch(error => errors.value.push(error));
    }
```

Explicacion:

- **Que es:** `fetchAnimals` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** carga datos desde la API y actualiza el estado local.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: fetchHerds

Bloque de codigo:

```js
function fetchHerds() {
        return api.getHerds().then(response => {
            herds.value = HerdAssembler.toEntitiesFromResponse(response);
        }).catch(error => errors.value.push(error));
    }
```

Explicacion:

- **Que es:** `fetchHerds` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** carga datos desde la API y actualiza el estado local.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: getAnimalById

Bloque de codigo:

```js
function getAnimalById(id) {
        let selectedAnimal = null;

        for (let i = 0; i < animals.value.length; i++) {
            const animal = animals.value[i];

            if (Number(animal.id) === Number(id)) {
                selectedAnimal = animal;
            }
        }

        return selectedAnimal;
    }
```

Explicacion:

- **Que es:** `getAnimalById` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** busca y devuelve informacion especifica.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: getHerdName

Bloque de codigo:

```js
function getHerdName(herdId) {
        let herdName = 'Sin hato';

        for (let i = 0; i < herds.value.length; i++) {
            const herd = herds.value[i];

            if (Number(herd.id) === Number(herdId)) {
                herdName = herd.name;
            }
        }

        return herdName;
    }
```

Explicacion:

- **Que es:** `getHerdName` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** busca y devuelve informacion especifica.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: getRancherById

Bloque de codigo:

```js
function getRancherById(id) {
        let selectedRancher = null;

        for (let i = 0; i < iam.demoUsers.length; i++) {
            const user = iam.demoUsers[i];

            if (user.role === 'rancher' && Number(user.id) === Number(id)) {
                selectedRancher = user;
            }
        }

        return selectedRancher;
    }
```

Explicacion:

- **Que es:** `getRancherById` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** busca y devuelve informacion especifica.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: getAssignedRanchers

Bloque de codigo:

```js
function getAssignedRanchers(veterinarianId = iam.currentUserId) {
        const ranchers = [];

        iam.demoUsers.forEach(user => {
            if (user.role === 'rancher' && Number(user.veterinarianId) === Number(veterinarianId)) {
                ranchers.push(user);
            }
        });

        return ranchers;
    }
```

Explicacion:

- **Que es:** `getAssignedRanchers` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** busca y devuelve informacion especifica.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: getHerdsByOwnerId

Bloque de codigo:

```js
function getHerdsByOwnerId(ownerId) {
        const ownerHerds = [];

        herds.value.forEach(herd => {
            if (Number(herd.ownerId) === Number(ownerId)) {
                ownerHerds.push(herd);
            }
        });

        return ownerHerds;
    }
```

Explicacion:

- **Que es:** `getHerdsByOwnerId` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** busca y devuelve informacion especifica.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: getHerdsByVeterinarianId

Bloque de codigo:

```js
function getHerdsByVeterinarianId(veterinarianId = iam.currentUserId) {
        const veterinarianHerds = [];

        herds.value.forEach(herd => {

            const owner = getRancherById(herd.ownerId);

            if (owner) {
                if (Number(owner.veterinarianId) === Number(veterinarianId)) {
                    veterinarianHerds.push(herd);
                }
            } else {
                if (Number(herd.veterinarianId) === Number(veterinarianId)) {
                    veterinarianHerds.push(herd);
                }
            }
        });

        return veterinarianHerds;
    }
```

Explicacion:

- **Que es:** `getHerdsByVeterinarianId` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** busca y devuelve informacion especifica.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: getAnimalsByHerdIds

Bloque de codigo:

```js
function getAnimalsByHerdIds(herdIds) {
        const ids = [];

        herdIds.forEach(id => {
            ids.push(Number(id));
        });

        const selectedAnimals = [];

        animals.value.forEach(animal => {
            if (ids.includes(Number(animal.herdId))) {
                selectedAnimals.push(animal);
            }
        });

        return selectedAnimals;
    }
```

Explicacion:

- **Que es:** `getAnimalsByHerdIds` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** busca y devuelve informacion especifica.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: getAnimalsByOwnerId

Bloque de codigo:

```js
function getAnimalsByOwnerId(ownerId) {
        const herdIds = [];

        getHerdsByOwnerId(ownerId).forEach(herd => {
            herdIds.push(herd.id);
        });

        return getAnimalsByHerdIds(herdIds);
    }
```

Explicacion:

- **Que es:** `getAnimalsByOwnerId` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** busca y devuelve informacion especifica.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: getAnimalsByVeterinarianId

Bloque de codigo:

```js
function getAnimalsByVeterinarianId(veterinarianId = iam.currentUserId) {
        const herdIds = [];

        getHerdsByVeterinarianId(veterinarianId).forEach(herd => {
            herdIds.push(herd.id);
        });

        return getAnimalsByHerdIds(herdIds);
    }
```

Explicacion:

- **Que es:** `getAnimalsByVeterinarianId` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** busca y devuelve informacion especifica.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: getHerdById

Bloque de codigo:

```js
function getHerdById(id) {
        let selectedHerd = null;

        for (let i = 0; i < herds.value.length; i++) {
            const herd = herds.value[i];

            if (Number(herd.id) === Number(id)) {
                selectedHerd = herd;
            }
        }

        return selectedHerd;
    }
```

Explicacion:

- **Que es:** `getHerdById` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** busca y devuelve informacion especifica.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: getAnimalCountByHerd

Bloque de codigo:

```js
function getAnimalCountByHerd(herdId) {
        let total = 0;

        animals.value.forEach(animal => {
            if (Number(animal.herdId) === Number(herdId)) {
                total++;
            }
        });

        return total;
    }
```

Explicacion:

- **Que es:** `getAnimalCountByHerd` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** busca y devuelve informacion especifica.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: addAnimal

Bloque de codigo:

```js
function addAnimal(animal) {
        return api.createAnimal(animal).then(response => animals.value.push(AnimalAssembler.toEntityFromResource(response.data)))
            .catch(error => errors.value.push(error));
    }
```

Explicacion:

- **Que es:** `addAnimal` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** agrega un registro nuevo.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: updateAnimal

Bloque de codigo:

```js
function updateAnimal(animal) {
        return api.updateAnimal(animal).then(response => {

            const updated = AnimalAssembler.toEntityFromResource(response.data);

            let index = -1;

            for (let i = 0; i < animals.value.length; i++) {
                const item = animals.value[i];

                if (Number(item.id) === Number(updated.id)) {
                    index = i;
                }
            }

            if (index !== -1) animals.value[index] = updated;
        }).catch(error => errors.value.push(error));
    }
```

Explicacion:

- **Que es:** `updateAnimal` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** actualiza un registro existente.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: deleteAnimal

Bloque de codigo:

```js
function deleteAnimal(animal) {
        return api.deleteAnimal(animal.id).then(() => {
            const newAnimals = [];

            animals.value.forEach(item => {
                if (Number(item.id) !== Number(animal.id)) {
                    newAnimals.push(item);
                }
            });

            animals.value = newAnimals;
        }).catch(error => errors.value.push(error));
    }
```

Explicacion:

- **Que es:** `deleteAnimal` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** elimina o desasigna un registro.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: addHerd

Bloque de codigo:

```js
function addHerd(herd) {
        return api.createHerd(herd).then(response => herds.value.push(HerdAssembler.toEntityFromResource(response.data)))
            .catch(error => errors.value.push(error));
    }
```

Explicacion:

- **Que es:** `addHerd` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** agrega un registro nuevo.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: updateHerd

Bloque de codigo:

```js
function updateHerd(herd) {
        return api.updateHerd(herd).then(response => {

            const updated = HerdAssembler.toEntityFromResource(response.data);

            let index = -1;

            for (let i = 0; i < herds.value.length; i++) {
                const item = herds.value[i];

                if (Number(item.id) === Number(updated.id)) {
                    index = i;
                }
            }

            if (index !== -1) herds.value[index] = updated;
        }).catch(error => errors.value.push(error));
    }
```

Explicacion:

- **Que es:** `updateHerd` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** actualiza un registro existente.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: deleteHerd

Bloque de codigo:

```js
function deleteHerd(herd) {
        return api.deleteHerd(herd.id).then(() => {
            const newHerds = [];

            herds.value.forEach(item => {
                if (Number(item.id) !== Number(herd.id)) {
                    newHerds.push(item);
                }
            });

            herds.value = newHerds;
        }).catch(error => errors.value.push(error));
    }
```

Explicacion:

- **Que es:** `deleteHerd` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** elimina o desasigna un registro.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Computed: healthyCount

Bloque de codigo:

```js
const healthyCount = computed(() => {
        let total = 0;

        animals.value.forEach(animal => {
            if (animal.status === 'Saludable') {
                total++;
            }
        });

        return total;
    });
```

Explicacion:

- **Que es:** `healthyCount` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Constante: iam

Bloque de codigo:

```js
const iam = useIamStore();
```

Explicacion:

- **Que es:** `iam` es una constante usada en este archivo.
- **Para que sirve:** guarda una herramienta, store o router para usarlo despues.

### Constante: animals

Bloque de codigo:

```js
const animals = ref([]);
```

Explicacion:

- **Que es:** `animals` es una constante usada en este archivo.
- **Para que sirve:** guarda un dato reactivo que puede actualizar la interfaz.

### Constante: herds

Bloque de codigo:

```js
const herds = ref([]);
```

Explicacion:

- **Que es:** `herds` es una constante usada en este archivo.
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

Este es el archivo completo para ubicar cada bloque explicado. Tiene 280 lineas.

```js
import {defineStore} from "pinia";
import {computed, ref} from "vue";
import {LivestockApi} from "../infrastructure/livestock-api.js";
import {AnimalAssembler} from "../infrastructure/animal.assembler.js";
import {HerdAssembler} from "../infrastructure/herd.assembler.js";
import useIamStore from "../../iam/application/iam.store.js";

const api = new LivestockApi();

const useLivestockStore = defineStore('livestock', () => {

    const iam = useIamStore();

    const animals = ref([]);

    const herds = ref([]);

    const errors = ref([]);

    const loaded = ref(false);

    const animalCount = computed(() => animals.value.length);

    const healthyCount = computed(() => {
        let total = 0;

        animals.value.forEach(animal => {
            if (animal.status === 'Saludable') {
                total++;
            }
        });

        return total;
    });

    function fetchAnimals() {
        return api.getAnimals().then(response => {
            animals.value = AnimalAssembler.toEntitiesFromResponse(response);
            loaded.value = true;
        }).catch(error => errors.value.push(error));
    }

    function fetchHerds() {
        return api.getHerds().then(response => {
            herds.value = HerdAssembler.toEntitiesFromResponse(response);
        }).catch(error => errors.value.push(error));
    }

    function getAnimalById(id) {
        let selectedAnimal = null;

        for (let i = 0; i < animals.value.length; i++) {
            const animal = animals.value[i];

            if (Number(animal.id) === Number(id)) {
                selectedAnimal = animal;
            }
        }

        return selectedAnimal;
    }

    function getHerdName(herdId) {
        let herdName = 'Sin hato';

        for (let i = 0; i < herds.value.length; i++) {
            const herd = herds.value[i];

            if (Number(herd.id) === Number(herdId)) {
                herdName = herd.name;
            }
        }

        return herdName;
    }

    function getRancherById(id) {
        let selectedRancher = null;

        for (let i = 0; i < iam.demoUsers.length; i++) {
            const user = iam.demoUsers[i];

            if (user.role === 'rancher' && Number(user.id) === Number(id)) {
                selectedRancher = user;
            }
        }

        return selectedRancher;
    }

    function getAssignedRanchers(veterinarianId = iam.currentUserId) {
        const ranchers = [];

        iam.demoUsers.forEach(user => {
            if (user.role === 'rancher' && Number(user.veterinarianId) === Number(veterinarianId)) {
                ranchers.push(user);
            }
        });

        return ranchers;
    }

    function getHerdsByOwnerId(ownerId) {
        const ownerHerds = [];

        herds.value.forEach(herd => {
            if (Number(herd.ownerId) === Number(ownerId)) {
                ownerHerds.push(herd);
            }
        });

        return ownerHerds;
    }

    function getHerdsByVeterinarianId(veterinarianId = iam.currentUserId) {
        const veterinarianHerds = [];

        herds.value.forEach(herd => {

            const owner = getRancherById(herd.ownerId);

            if (owner) {
                if (Number(owner.veterinarianId) === Number(veterinarianId)) {
                    veterinarianHerds.push(herd);
                }
            } else {
                if (Number(herd.veterinarianId) === Number(veterinarianId)) {
                    veterinarianHerds.push(herd);
                }
            }
        });

        return veterinarianHerds;
    }

    function getAnimalsByHerdIds(herdIds) {
        const ids = [];

        herdIds.forEach(id => {
            ids.push(Number(id));
        });

        const selectedAnimals = [];

        animals.value.forEach(animal => {
            if (ids.includes(Number(animal.herdId))) {
                selectedAnimals.push(animal);
            }
        });

        return selectedAnimals;
    }

    function getAnimalsByOwnerId(ownerId) {
        const herdIds = [];

        getHerdsByOwnerId(ownerId).forEach(herd => {
            herdIds.push(herd.id);
        });

        return getAnimalsByHerdIds(herdIds);
    }

    function getAnimalsByVeterinarianId(veterinarianId = iam.currentUserId) {
        const herdIds = [];

        getHerdsByVeterinarianId(veterinarianId).forEach(herd => {
            herdIds.push(herd.id);
        });

        return getAnimalsByHerdIds(herdIds);
    }

    function getHerdById(id) {
        let selectedHerd = null;

        for (let i = 0; i < herds.value.length; i++) {
            const herd = herds.value[i];

            if (Number(herd.id) === Number(id)) {
                selectedHerd = herd;
            }
        }

        return selectedHerd;
    }

    function getAnimalCountByHerd(herdId) {
        let total = 0;

        animals.value.forEach(animal => {
            if (Number(animal.herdId) === Number(herdId)) {
                total++;
            }
        });

        return total;
    }

    function addAnimal(animal) {
        return api.createAnimal(animal).then(response => animals.value.push(AnimalAssembler.toEntityFromResource(response.data)))
            .catch(error => errors.value.push(error));
    }

    function updateAnimal(animal) {
        return api.updateAnimal(animal).then(response => {

            const updated = AnimalAssembler.toEntityFromResource(response.data);

            let index = -1;

            for (let i = 0; i < animals.value.length; i++) {
                const item = animals.value[i];

                if (Number(item.id) === Number(updated.id)) {
                    index = i;
                }
            }

            if (index !== -1) animals.value[index] = updated;
        }).catch(error => errors.value.push(error));
    }

    function deleteAnimal(animal) {
        return api.deleteAnimal(animal.id).then(() => {
            const newAnimals = [];

            animals.value.forEach(item => {
                if (Number(item.id) !== Number(animal.id)) {
                    newAnimals.push(item);
                }
            });

            animals.value = newAnimals;
        }).catch(error => errors.value.push(error));
    }

    function addHerd(herd) {
        return api.createHerd(herd).then(response => herds.value.push(HerdAssembler.toEntityFromResource(response.data)))
            .catch(error => errors.value.push(error));
    }

    function updateHerd(herd) {
        return api.updateHerd(herd).then(response => {

            const updated = HerdAssembler.toEntityFromResource(response.data);

            let index = -1;

            for (let i = 0; i < herds.value.length; i++) {
                const item = herds.value[i];

                if (Number(item.id) === Number(updated.id)) {
                    index = i;
                }
            }

            if (index !== -1) herds.value[index] = updated;
        }).catch(error => errors.value.push(error));
    }

    function deleteHerd(herd) {
        return api.deleteHerd(herd.id).then(() => {
            const newHerds = [];

            herds.value.forEach(item => {
                if (Number(item.id) !== Number(herd.id)) {
                    newHerds.push(item);
                }
            });

            herds.value = newHerds;
        }).catch(error => errors.value.push(error));
    }

    return { animals, herds, errors, loaded, animalCount, healthyCount, fetchAnimals, fetchHerds, getAnimalById, getHerdName, getRancherById, getAssignedRanchers, getHerdsByOwnerId, getHerdsByVeterinarianId, getAnimalsByHerdIds, getAnimalsByOwnerId, getAnimalsByVeterinarianId, getHerdById, getAnimalCountByHerd, addAnimal, updateAnimal, deleteAnimal, addHerd, updateHerd, deleteHerd };
});

export default useLivestockStore;

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Store de Pinia. Guarda datos del modulo, carga informacion desde la API y contiene funciones para consultar, agregar, actualizar o eliminar datos.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
