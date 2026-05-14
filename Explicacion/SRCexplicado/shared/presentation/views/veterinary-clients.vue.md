# Explicacion de shared/presentation/views/veterinary-clients.vue

## Ubicacion

Archivo original: `anitec-frontend/src/shared/presentation/views/veterinary-clients.vue`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Componente Vue usado en la interfaz. Combina logica en script setup y estructura visual en template.

Pertenece a: Shared, codigo compartido por varias partes de la aplicacion.

Capa presentation/views: pantalla que ve el usuario.

## Tecnologias y recursos usados

- `import {computed, onMounted} from "vue";`: Importa funciones de Vue como `ref`, `computed` u `onMounted` para manejar estado y ciclo de vida.
- `import {useI18n} from "vue-i18n";`: Importa i18n para mostrar textos traducidos con `t(...)`.
- `import {useRouter} from "vue-router";`: Importa Vue Router para navegar, leer rutas o definir rutas.
- `import useLivestockStore from "../../../livestock/application/livestock.store.js";`: Importa un store para leer o modificar datos compartidos.
- `import useSanitaryStore from "../../../sanitary/application/sanitary.store.js";`: Importa un store para leer o modificar datos compartidos.
- `import useIamStore from "../../../iam/application/iam.store.js";`: Importa un store para leer o modificar datos compartidos.

## Elementos de Vue usados

- `<script setup>`: contiene imports, variables reactivas, stores, computed y funciones de la pantalla.
- `<template>`: contiene la interfaz que se renderiza en el navegador.
- Usa `v-for` para repetir elementos de listas.
- Usa `v-if` para mostrar u ocultar contenido.
- Usa `@click` para ejecutar acciones de botones.

## Explicacion detallada de funciones, clases, constructores y constantes

### Funcion flecha: healthEventsByClient

Bloque de codigo:

```js
const healthEventsByClient = (clientId) => {
  const animalIds = [];

  animalsByClient(clientId).forEach(animal => {
    animalIds.push(Number(animal.id));
  });

  const clientEvents = [];

  sanitary.healthEvents.forEach(event => {
    if (animalIds.includes(Number(event.animalId))) {
      clientEvents.push(event);
    }
  });

  return clientEvents;
};
```

Explicacion:

- **Que es:** `healthEventsByClient` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** separa una parte de la logica para que el archivo sea mas ordenado.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion flecha: alertsByClient

Bloque de codigo:

```js
const alertsByClient = (clientId) => {
  let total = 0;

  healthEventsByClient(clientId).forEach(event => {
    if (event.nextDueDate) {
      total++;
    }
  });

  return total;
};
```

Explicacion:

- **Que es:** `alertsByClient` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** separa una parte de la logica para que el archivo sea mas ordenado.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion flecha: speciesByClient

Bloque de codigo:

```js
const speciesByClient = (clientId) => {
  const species = [];

  animalsByClient(clientId).forEach(animal => {
    let name = 'Sin clasificar';

    if (animal.species) {
      name = animal.species;
    }

    if (!species.includes(name)) {
      species.push(name);
    }
  });

  return species.length;
};
```

Explicacion:

- **Que es:** `speciesByClient` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** separa una parte de la logica para que el archivo sea mas ordenado.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion flecha: locationsByClient

Bloque de codigo:

```js
const locationsByClient = (clientId) => {
  const locations = [];

  herdsByClient(clientId).forEach(herd => {
    if (herd.location && !locations.includes(herd.location)) {
      locations.push(herd.location);
    }
  });

  if (locations.length) {
    return locations.join(', ');
  }

  return 'Sin ubicacion';
};
```

Explicacion:

- **Que es:** `locationsByClient` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** separa una parte de la logica para que el archivo sea mas ordenado.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion flecha: herdNamesByClient

Bloque de codigo:

```js
const herdNamesByClient = (clientId) => {
  const names = [];

  herdsByClient(clientId).forEach(herd => {
    names.push(herd.name);
  });

  if (names.length) {
    return names.join(', ');
  }

  return 'Sin fincas';
};
```

Explicacion:

- **Que es:** `herdNamesByClient` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** devuelve texto listo para mostrar en pantalla.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion flecha: removeClient

Bloque de codigo:

```js
const removeClient = (client) => {
  iam.unassignRancherFromVeterinarian(client.id);
};
```

Explicacion:

- **Que es:** `removeClient` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** elimina o desasigna un registro.

### Funcion flecha: alertSeverity

Bloque de codigo:

```js
const alertSeverity = (clientId) => {
  if (alertsByClient(clientId)) return 'warn';
  return 'success';
};
```

Explicacion:

- **Que es:** `alertSeverity` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** decide la severidad o color visual de una etiqueta.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Constante: router

Bloque de codigo:

```js
const router = useRouter();
```

Explicacion:

- **Que es:** `router` es una constante usada en este archivo.
- **Para que sirve:** guarda una herramienta, store o router para usarlo despues.

### Constante: livestock

Bloque de codigo:

```js
const livestock = useLivestockStore();
```

Explicacion:

- **Que es:** `livestock` es una constante usada en este archivo.
- **Para que sirve:** guarda una herramienta, store o router para usarlo despues.

### Constante: sanitary

Bloque de codigo:

```js
const sanitary = useSanitaryStore();
```

Explicacion:

- **Que es:** `sanitary` es una constante usada en este archivo.
- **Para que sirve:** guarda una herramienta, store o router para usarlo despues.

### Constante: iam

Bloque de codigo:

```js
const iam = useIamStore();
```

Explicacion:

- **Que es:** `iam` es una constante usada en este archivo.
- **Para que sirve:** guarda una herramienta, store o router para usarlo despues.

## Flujo general del archivo

1. Primero se preparan imports, variables o configuraciones iniciales.
2. En el script se definen datos reactivos, funciones y valores calculados.
3. En el template se muestran esos datos al usuario.
4. Cuando hay botones o formularios, estos llaman funciones del script para navegar, guardar o eliminar.

## Codigo completo del archivo

Este es el archivo completo para ubicar cada bloque explicado. Tiene 169 lineas.

```vue
<script setup>
import {computed, onMounted} from "vue";
import {useI18n} from "vue-i18n";
import {useRouter} from "vue-router";
import useLivestockStore from "../../../livestock/application/livestock.store.js";
import useSanitaryStore from "../../../sanitary/application/sanitary.store.js";
import useIamStore from "../../../iam/application/iam.store.js";

const {t} = useI18n();

const router = useRouter();

const livestock = useLivestockStore();

const sanitary = useSanitaryStore();

const iam = useIamStore();

onMounted(() => {
  if (!livestock.herds.length) livestock.fetchHerds();
  if (!livestock.loaded) livestock.fetchAnimals();
  if (!sanitary.loaded) sanitary.fetchHealthEvents();
});

const clients = computed(() => livestock.getAssignedRanchers());

const herdsByClient = (clientId) => livestock.getHerdsByOwnerId(clientId);

const animalsByClient = (clientId) => livestock.getAnimalsByOwnerId(clientId);

const healthEventsByClient = (clientId) => {
  const animalIds = [];

  animalsByClient(clientId).forEach(animal => {
    animalIds.push(Number(animal.id));
  });

  const clientEvents = [];

  sanitary.healthEvents.forEach(event => {
    if (animalIds.includes(Number(event.animalId))) {
      clientEvents.push(event);
    }
  });

  return clientEvents;
};

const alertsByClient = (clientId) => {
  let total = 0;

  healthEventsByClient(clientId).forEach(event => {
    if (event.nextDueDate) {
      total++;
    }
  });

  return total;
};

const speciesByClient = (clientId) => {
  const species = [];

  animalsByClient(clientId).forEach(animal => {
    let name = 'Sin clasificar';

    if (animal.species) {
      name = animal.species;
    }

    if (!species.includes(name)) {
      species.push(name);
    }
  });

  return species.length;
};

const locationsByClient = (clientId) => {
  const locations = [];

  herdsByClient(clientId).forEach(herd => {
    if (herd.location && !locations.includes(herd.location)) {
      locations.push(herd.location);
    }
  });

  if (locations.length) {
    return locations.join(', ');
  }

  return 'Sin ubicacion';
};

const herdNamesByClient = (clientId) => {
  const names = [];

  herdsByClient(clientId).forEach(herd => {
    names.push(herd.name);
  });

  if (names.length) {
    return names.join(', ');
  }

  return 'Sin fincas';
};

const removeClient = (client) => {
  iam.unassignRancherFromVeterinarian(client.id);
};

const alertSeverity = (clientId) => {
  if (alertsByClient(clientId)) return 'warn';
  return 'success';
};
</script>

<template>
  <section class="panel">
    <div class="panel-header">
      <div>
        <span class="section-chip">Veterinary Workspace</span>
        <h2>{{ t('veterinary.clientsTitle') }}</h2>
        <p>{{ t('veterinary.clientsSubtitle') }}</p>
      </div>
      <pv-button label="Agregar cliente" icon="pi pi-user-plus" @click="router.push('/veterinary/add-client')"/>
    </div>

    <div class="assigned-client-grid">
      <article v-for="client in clients" :key="client.id" class="assigned-client-card">
        <header>
          <div>
            <span>Ganadero</span>
            <h3>{{ client.fullName }}</h3>
          </div>
          <pv-tag :value="`${alertsByClient(client.id)} alertas`" :severity="alertSeverity(client.id)"/>
        </header>

        <dl>
          <div><dt>Fincas</dt><dd>{{ herdNamesByClient(client.id) }}</dd></div>
          <div><dt>Ubicacion</dt><dd>{{ locationsByClient(client.id) }}</dd></div>
          <div><dt>Animales</dt><dd>{{ animalsByClient(client.id).length }} registrados</dd></div>
          <div><dt>Tipos</dt><dd>{{ speciesByClient(client.id) }} especies</dd></div>
          <div><dt>Sanidad</dt><dd>{{ healthEventsByClient(client.id).length }} registros sanitarios</dd></div>
        </dl>

        <footer>
          <pv-button
            :label="t('veterinary.viewPatients')"
            icon="pi pi-id-card"
            outlined
            @click="router.push({path: '/veterinary/patients', query: {clientId: client.id}})"
          />
          <pv-button
            label="Eliminar cliente"
            icon="pi pi-trash"
            severity="danger"
            outlined
            @click="removeClient(client)"
          />
        </footer>
      </article>
    </div>

    <p v-if="!clients.length" class="empty-state">No tienes clientes ganaderos asignados.</p>
  </section>
</template>

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Componente Vue usado en la interfaz. Combina logica en script setup y estructura visual en template.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
