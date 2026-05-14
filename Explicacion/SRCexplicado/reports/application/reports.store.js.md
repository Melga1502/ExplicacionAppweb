# Explicacion de reports/application/reports.store.js

## Ubicacion

Archivo original: `anitec-frontend/src/reports/application/reports.store.js`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Store de Pinia. Guarda datos del modulo, carga informacion desde la API y contiene funciones para consultar, agregar, actualizar o eliminar datos.

Pertenece a: Reports, encargado de graficas, metricas y resumenes.

Capa application: guarda estado, funciones principales y comunicacion entre vistas y datos.

## Tecnologias y recursos usados

- `import {defineStore} from "pinia";`: Importa Pinia para crear stores de estado.
- `import {ref} from "vue";`: Importa funciones de Vue como `ref`, `computed` u `onMounted` para manejar estado y ciclo de vida.
- `import {ReportsApi} from "../infrastructure/reports-api.js";`: Importa una clase de API para comunicarse con endpoints.
- `import {ReportMetricAssembler} from "../infrastructure/report-metric.assembler.js";`: Importa un assembler para convertir respuestas de API a entidades.

## Explicacion detallada de funciones, clases, constructores y constantes

### Funcion: fetchMetrics

Bloque de codigo:

```js
function fetchMetrics() {
        return api.getMetrics().then(response => {
            metrics.value = ReportMetricAssembler.toEntitiesFromResponse(response);
            loaded.value = true;
        }).catch(error => errors.value.push(error));
    }
```

Explicacion:

- **Que es:** `fetchMetrics` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** carga datos desde la API y actualiza el estado local.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Constante: metrics

Bloque de codigo:

```js
const metrics = ref([]);
```

Explicacion:

- **Que es:** `metrics` es una constante usada en este archivo.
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

Este es el archivo completo para ubicar cada bloque explicado. Tiene 27 lineas.

```js
import {defineStore} from "pinia";
import {ref} from "vue";
import {ReportsApi} from "../infrastructure/reports-api.js";
import {ReportMetricAssembler} from "../infrastructure/report-metric.assembler.js";

const api = new ReportsApi();

const useReportsStore = defineStore('reports', () => {

    const metrics = ref([]);

    const errors = ref([]);

    const loaded = ref(false);

    function fetchMetrics() {
        return api.getMetrics().then(response => {
            metrics.value = ReportMetricAssembler.toEntitiesFromResponse(response);
            loaded.value = true;
        }).catch(error => errors.value.push(error));
    }

    return { metrics, errors, loaded, fetchMetrics };
});

export default useReportsStore;

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Store de Pinia. Guarda datos del modulo, carga informacion desde la API y contiene funciones para consultar, agregar, actualizar o eliminar datos.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
