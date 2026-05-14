# Explicacion de sanitary/infrastructure/sanitary-api.js

## Ubicacion

Archivo original: `anitec-frontend/src/sanitary/infrastructure/sanitary-api.js`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Clase de API. Usa BaseApi y BaseEndpoint para llamar endpoints del backend o servidor demo.

Pertenece a: Sanitary, encargado de eventos sanitarios e historial clinico.

Capa infrastructure: conecta con endpoints, axios o convierte respuestas externas.

## Tecnologias y recursos usados

- `import {BaseApi} from "../../shared/infrastructure/base-api.js";`: Importa una clase de API para comunicarse con endpoints.
- `import {BaseEndpoint} from "../../shared/infrastructure/base-endpoint.js";`: Importa codigo necesario para este archivo.

## Explicacion detallada de funciones, clases, constructores y constantes

### Clase: SanitaryApi

Bloque de codigo:

```js
export class SanitaryApi extends BaseApi {
    #healthEventsEndpoint;

    constructor() {
        super();
        this.#healthEventsEndpoint = new BaseEndpoint(this, healthEventsEndpointPath);
    }

    getHealthEvents() { return this.#healthEventsEndpoint.getAll(); }

    createHealthEvent(resource) { return this.#healthEventsEndpoint.create(resource); }

    updateHealthEvent(resource) { return this.#healthEventsEndpoint.update(resource.id, resource); }

    deleteHealthEvent(id) { return this.#healthEventsEndpoint.delete(id); }
}
```

Explicacion:

- **Que es:** `SanitaryApi` es una clase que agrupa datos o metodos relacionados.
- **Para que sirve:** permite crear objetos o servicios con una estructura clara para que otros archivos los usen.
- **Detalle:** hereda de `BaseApi`, asi reutiliza la configuracion HTTP.
- **Detalle:** crea endpoints para no repetir codigo de peticiones.

### Constructor: constructor

Bloque de codigo:

```js
constructor() {
        super();
        this.#healthEventsEndpoint = new BaseEndpoint(this, healthEventsEndpointPath);
    }
```

Explicacion:

- **Que es:** este bloque es el constructor de la clase. Se ejecuta automaticamente cuando se crea un objeto nuevo con `new`.
- **Para que sirve:** recibe los datos iniciales y los copia dentro del objeto usando `this`, para que despues el resto de la aplicacion pueda usar esos valores.
- **`super()`:** llama al constructor de la clase padre. En las APIs sirve para usar la configuracion base de `BaseApi`.
- **Endpoints:** crea objetos `BaseEndpoint` para reutilizar funciones como `getAll`, `create`, `update` y `delete`.
- **`this`:** indica que el dato queda guardado dentro del objeto que se esta creando.

## Flujo general del archivo

1. Primero se preparan imports, variables o configuraciones iniciales.
2. La infraestructura prepara comunicacion con endpoints o transforma respuestas.
3. Los stores usan estas clases para trabajar con datos ya ordenados.
4. Asi las vistas no dependen directamente de Axios ni de la respuesta cruda.

## Codigo completo del archivo

Este es el archivo completo para ubicar cada bloque explicado. Tiene 22 lineas.

```js
import {BaseApi} from "../../shared/infrastructure/base-api.js";
import {BaseEndpoint} from "../../shared/infrastructure/base-endpoint.js";

const healthEventsEndpointPath = import.meta.env.VITE_HEALTH_EVENTS_ENDPOINT_PATH;

export class SanitaryApi extends BaseApi {
    #healthEventsEndpoint;

    constructor() {
        super();
        this.#healthEventsEndpoint = new BaseEndpoint(this, healthEventsEndpointPath);
    }

    getHealthEvents() { return this.#healthEventsEndpoint.getAll(); }

    createHealthEvent(resource) { return this.#healthEventsEndpoint.create(resource); }

    updateHealthEvent(resource) { return this.#healthEventsEndpoint.update(resource.id, resource); }

    deleteHealthEvent(id) { return this.#healthEventsEndpoint.delete(id); }
}

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Clase de API. Usa BaseApi y BaseEndpoint para llamar endpoints del backend o servidor demo.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
