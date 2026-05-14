# Explicacion de shared/infrastructure/base-api.js

## Ubicacion

Archivo original: `anitec-frontend/src/shared/infrastructure/base-api.js`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Clase de API. Usa BaseApi y BaseEndpoint para llamar endpoints del backend o servidor demo.

Pertenece a: Shared, codigo compartido por varias partes de la aplicacion.

Capa infrastructure: conecta con endpoints, axios o convierte respuestas externas.

## Tecnologias y recursos usados

- `import axios from "axios";`: Importa Axios para hacer peticiones HTTP.

## Explicacion detallada de funciones, clases, constructores y constantes

### Clase: BaseApi

Bloque de codigo:

```js
export class BaseApi {
    #http;

    constructor() {
        this.#http = axios.create({
            baseURL: platformApi,
            headers: { 'Content-Type': 'application/json'}
        });
        this.#http.interceptors.request.use((config) => {

            const token = localStorage.getItem('token');
            if (token) config.headers.Authorization = `Bearer ${token}`;
            return config;
        });
    }

    get http() {
        return this.#http;
    }
}
```

Explicacion:

- **Que es:** `BaseApi` es una clase que agrupa datos o metodos relacionados.
- **Para que sirve:** permite crear objetos o servicios con una estructura clara para que otros archivos los usen.

### Constructor: constructor

Bloque de codigo:

```js
constructor() {
        this.#http = axios.create({
            baseURL: platformApi,
            headers: { 'Content-Type': 'application/json'}
        });
        this.#http.interceptors.request.use((config) => {

            const token = localStorage.getItem('token');
            if (token) config.headers.Authorization = `Bearer ${token}`;
            return config;
        });
    }
```

Explicacion:

- **Que es:** este bloque es el constructor de la clase. Se ejecuta automaticamente cuando se crea un objeto nuevo con `new`.
- **Para que sirve:** recibe los datos iniciales y los copia dentro del objeto usando `this`, para que despues el resto de la aplicacion pueda usar esos valores.
- **Validaciones:** usa `if` para decidir si guarda un valor real o un valor vacio como `null`.
- **`this`:** indica que el dato queda guardado dentro del objeto que se esta creando.

## Flujo general del archivo

1. Primero se preparan imports, variables o configuraciones iniciales.
2. La infraestructura prepara comunicacion con endpoints o transforma respuestas.
3. Los stores usan estas clases para trabajar con datos ya ordenados.
4. Asi las vistas no dependen directamente de Axios ni de la respuesta cruda.

## Codigo completo del archivo

Este es el archivo completo para ubicar cada bloque explicado. Tiene 25 lineas.

```js
import axios from "axios";

const platformApi = import.meta.env.VITE_ANITEC_API_URL;

export class BaseApi {
    #http;

    constructor() {
        this.#http = axios.create({
            baseURL: platformApi,
            headers: { 'Content-Type': 'application/json'}
        });
        this.#http.interceptors.request.use((config) => {

            const token = localStorage.getItem('token');
            if (token) config.headers.Authorization = `Bearer ${token}`;
            return config;
        });
    }

    get http() {
        return this.#http;
    }
}

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Clase de API. Usa BaseApi y BaseEndpoint para llamar endpoints del backend o servidor demo.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
