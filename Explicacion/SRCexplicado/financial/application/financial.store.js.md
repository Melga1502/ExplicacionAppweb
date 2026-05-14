# Explicacion de financial/application/financial.store.js

## Ubicacion

Archivo original: `anitec-frontend/src/financial/application/financial.store.js`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Store de Pinia. Guarda datos del modulo, carga informacion desde la API y contiene funciones para consultar, agregar, actualizar o eliminar datos.

Pertenece a: Financial, encargado de ingresos, egresos y balance economico.

Capa application: guarda estado, funciones principales y comunicacion entre vistas y datos.

## Tecnologias y recursos usados

- `import {defineStore} from "pinia";`: Importa Pinia para crear stores de estado.
- `import {computed, ref} from "vue";`: Importa funciones de Vue como `ref`, `computed` u `onMounted` para manejar estado y ciclo de vida.
- `import {FinancialApi} from "../infrastructure/financial-api.js";`: Importa una clase de API para comunicarse con endpoints.
- `import {FinancialRecordAssembler} from "../infrastructure/financial-record.assembler.js";`: Importa un assembler para convertir respuestas de API a entidades.

## Explicacion detallada de funciones, clases, constructores y constantes

### Funcion: fetchRecords

Bloque de codigo:

```js
function fetchRecords() {
        return api.getRecords().then(response => {
            records.value = FinancialRecordAssembler.toEntitiesFromResponse(response);
            loaded.value = true;
        }).catch(error => errors.value.push(error));
    }
```

Explicacion:

- **Que es:** `fetchRecords` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** carga datos desde la API y actualiza el estado local.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: getRecordById

Bloque de codigo:

```js
function getRecordById(id) {
        let selectedRecord = null;

        for (let i = 0; i < records.value.length; i++) {
            const record = records.value[i];

            if (Number(record.id) === Number(id)) {
                selectedRecord = record;
            }
        }

        return selectedRecord;
    }
```

Explicacion:

- **Que es:** `getRecordById` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** busca y devuelve informacion especifica.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: addRecord

Bloque de codigo:

```js
function addRecord(record) {
        return api.createRecord(record).then(response => records.value.push(FinancialRecordAssembler.toEntityFromResource(response.data)))
            .catch(error => errors.value.push(error));
    }
```

Explicacion:

- **Que es:** `addRecord` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** agrega un registro nuevo.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: updateRecord

Bloque de codigo:

```js
function updateRecord(record) {
        return api.updateRecord(record).then(response => {

            const updated = FinancialRecordAssembler.toEntityFromResource(response.data);

            let index = -1;

            for (let i = 0; i < records.value.length; i++) {
                const item = records.value[i];

                if (Number(item.id) === Number(updated.id)) {
                    index = i;
                }
            }

            if (index !== -1) records.value[index] = updated;
        }).catch(error => errors.value.push(error));
    }
```

Explicacion:

- **Que es:** `updateRecord` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** actualiza un registro existente.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: deleteRecord

Bloque de codigo:

```js
function deleteRecord(record) {
        return api.deleteRecord(record.id).then(() => {
            const newRecords = [];

            records.value.forEach(item => {
                if (Number(item.id) !== Number(record.id)) {
                    newRecords.push(item);
                }
            });

            records.value = newRecords;
        }).catch(error => errors.value.push(error));
    }
```

Explicacion:

- **Que es:** `deleteRecord` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** elimina o desasigna un registro.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Computed: incomeTotal

Bloque de codigo:

```js
const incomeTotal = computed(() => {
        let total = 0;

        records.value.forEach(record => {
            if (record.type === 'Ingreso') {
                total = total + Number(record.amount);
            }
        });

        return total;
    });
```

Explicacion:

- **Que es:** `incomeTotal` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: expenseTotal

Bloque de codigo:

```js
const expenseTotal = computed(() => {
        let total = 0;

        records.value.forEach(record => {
            if (record.type === 'Egreso') {
                total = total + Number(record.amount);
            }
        });

        return total;
    });
```

Explicacion:

- **Que es:** `expenseTotal` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Constante: records

Bloque de codigo:

```js
const records = ref([]);
```

Explicacion:

- **Que es:** `records` es una constante usada en este archivo.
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

Este es el archivo completo para ubicar cada bloque explicado. Tiene 105 lineas.

```js
import {defineStore} from "pinia";
import {computed, ref} from "vue";
import {FinancialApi} from "../infrastructure/financial-api.js";
import {FinancialRecordAssembler} from "../infrastructure/financial-record.assembler.js";

const api = new FinancialApi();

const useFinancialStore = defineStore('financial', () => {

    const records = ref([]);

    const errors = ref([]);

    const loaded = ref(false);

    const incomeTotal = computed(() => {
        let total = 0;

        records.value.forEach(record => {
            if (record.type === 'Ingreso') {
                total = total + Number(record.amount);
            }
        });

        return total;
    });

    const expenseTotal = computed(() => {
        let total = 0;

        records.value.forEach(record => {
            if (record.type === 'Egreso') {
                total = total + Number(record.amount);
            }
        });

        return total;
    });

    const balance = computed(() => incomeTotal.value - expenseTotal.value);

    function fetchRecords() {
        return api.getRecords().then(response => {
            records.value = FinancialRecordAssembler.toEntitiesFromResponse(response);
            loaded.value = true;
        }).catch(error => errors.value.push(error));
    }

    function getRecordById(id) {
        let selectedRecord = null;

        for (let i = 0; i < records.value.length; i++) {
            const record = records.value[i];

            if (Number(record.id) === Number(id)) {
                selectedRecord = record;
            }
        }

        return selectedRecord;
    }

    function addRecord(record) {
        return api.createRecord(record).then(response => records.value.push(FinancialRecordAssembler.toEntityFromResource(response.data)))
            .catch(error => errors.value.push(error));
    }

    function updateRecord(record) {
        return api.updateRecord(record).then(response => {

            const updated = FinancialRecordAssembler.toEntityFromResource(response.data);

            let index = -1;

            for (let i = 0; i < records.value.length; i++) {
                const item = records.value[i];

                if (Number(item.id) === Number(updated.id)) {
                    index = i;
                }
            }

            if (index !== -1) records.value[index] = updated;
        }).catch(error => errors.value.push(error));
    }

    function deleteRecord(record) {
        return api.deleteRecord(record.id).then(() => {
            const newRecords = [];

            records.value.forEach(item => {
                if (Number(item.id) !== Number(record.id)) {
                    newRecords.push(item);
                }
            });

            records.value = newRecords;
        }).catch(error => errors.value.push(error));
    }

    return { records, errors, loaded, incomeTotal, expenseTotal, balance, fetchRecords, getRecordById, addRecord, updateRecord, deleteRecord };
});

export default useFinancialStore;

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Store de Pinia. Guarda datos del modulo, carga informacion desde la API y contiene funciones para consultar, agregar, actualizar o eliminar datos.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
