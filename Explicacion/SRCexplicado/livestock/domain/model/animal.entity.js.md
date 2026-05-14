# Explicacion de livestock/domain/model/animal.entity.js

## Ubicacion

Archivo original: `anitec-frontend/src/livestock/domain/model/animal.entity.js`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Entidad del dominio. Representa un dato importante de la aplicacion y normaliza valores en su constructor.

Pertenece a: Livestock, encargado de animales, fincas/hatos y datos productivos.

Capa domain: define modelos/entidades que representan datos del negocio.

## Tecnologias y recursos usados

- Este archivo no importa otros archivos o librerias directamente.

## Explicacion detallada de funciones, clases, constructores y constantes

### Clase: Animal

Bloque de codigo:

```js
export class Animal {

    constructor({ id = null, tag = '', name = '', species = 'Bovino', breed = '', gender = '', birthDate = '', weight = 0, status = 'Saludable', herdId = null }) {
        this.id = id;
        this.tag = tag;
        this.name = name;
        this.species = species;
        this.breed = breed;
        this.gender = gender;
        this.birthDate = birthDate;
        this.weight = Number(weight);
        this.status = status;

        if (herdId) {
            this.herdId = Number(herdId);
        } else {
            this.herdId = null;
        }
    }
}
```

Explicacion:

- **Que es:** `Animal` es una clase que agrupa datos o metodos relacionados.
- **Para que sirve:** permite crear objetos o servicios con una estructura clara para que otros archivos los usen.

### Constructor: constructor

Bloque de codigo:

```js
constructor({ id = null, tag = '', name = '', species = 'Bovino', breed = '', gender = '', birthDate = '', weight = 0, status = 'Saludable', herdId = null }) {
        this.id = id;
        this.tag = tag;
        this.name = name;
        this.species = species;
        this.breed = breed;
        this.gender = gender;
        this.birthDate = birthDate;
        this.weight = Number(weight);
        this.status = status;

        if (herdId) {
            this.herdId = Number(herdId);
        } else {
            this.herdId = null;
        }
    }
```

Explicacion:

- **Que es:** este bloque es el constructor de la clase. Se ejecuta automaticamente cuando se crea un objeto nuevo con `new`.
- **Para que sirve:** recibe los datos iniciales y los copia dentro del objeto usando `this`, para que despues el resto de la aplicacion pueda usar esos valores.
- **Conversion de datos:** usa `Number(...)` para convertir ids o cantidades a numero antes de guardarlos.
- **Validaciones:** usa `if` para decidir si guarda un valor real o un valor vacio como `null`.
- **`this`:** indica que el dato queda guardado dentro del objeto que se esta creando.

## Flujo general del archivo

1. Primero se preparan imports, variables o configuraciones iniciales.
2. Luego se define la configuracion, datos o estructura principal del archivo.
3. Otros archivos importan este contenido cuando lo necesitan.
4. Esto ayuda a mantener separadas las responsabilidades del frontend.

## Codigo completo del archivo

Este es el archivo completo para ubicar cada bloque explicado. Tiene 22 lineas.

```js

export class Animal {

    constructor({ id = null, tag = '', name = '', species = 'Bovino', breed = '', gender = '', birthDate = '', weight = 0, status = 'Saludable', herdId = null }) {
        this.id = id;
        this.tag = tag;
        this.name = name;
        this.species = species;
        this.breed = breed;
        this.gender = gender;
        this.birthDate = birthDate;
        this.weight = Number(weight);
        this.status = status;

        if (herdId) {
            this.herdId = Number(herdId);
        } else {
            this.herdId = null;
        }
    }
}

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Entidad del dominio. Representa un dato importante de la aplicacion y normaliza valores en su constructor.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
