# Explicacion de shared/presentation/views/veterinary-add-client.vue

## Ubicacion

Archivo original: `anitec-frontend/src/shared/presentation/views/veterinary-add-client.vue`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Componente Vue usado en la interfaz. Combina logica en script setup y estructura visual en template.

Pertenece a: Shared, codigo compartido por varias partes de la aplicacion.

Capa presentation/views: pantalla que ve el usuario.

## Tecnologias y recursos usados

- `import {computed, onMounted, ref} from "vue";`: Importa funciones de Vue como `ref`, `computed` u `onMounted` para manejar estado y ciclo de vida.
- `import {useRouter} from "vue-router";`: Importa Vue Router para navegar, leer rutas o definir rutas.
- `import useIamStore from "../../../iam/application/iam.store.js";`: Importa un store para leer o modificar datos compartidos.
- `import useLivestockStore from "../../../livestock/application/livestock.store.js";`: Importa un store para leer o modificar datos compartidos.

## Elementos de Vue usados

- `<script setup>`: contiene imports, variables reactivas, stores, computed y funciones de la pantalla.
- `<template>`: contiene la interfaz que se renderiza en el navegador.
- Usa `v-for` para repetir elementos de listas.
- Usa `v-if` para mostrar u ocultar contenido.
- Usa `v-model` para conectar campos con variables.
- Usa `@click` para ejecutar acciones de botones.

## Explicacion detallada de funciones, clases, constructores y constantes

### Funcion flecha: initials

Bloque de codigo:

```js
const initials = (name) => {
  const parts = name.split(' ');
  let result = '';
  let usedParts = 0;

  parts.forEach(part => {
    if (part && usedParts < 2) {
      result = result + part[0];
      usedParts++;
    }
  });

  return result.toUpperCase();
};
```

Explicacion:

- **Que es:** `initials` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** separa una parte de la logica para que el archivo sea mas ordenado.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion flecha: sendRequest

Bloque de codigo:

```js
const sendRequest = (rancher) => {
  iam.assignRancherToVeterinarian(rancher.id);
};
```

Explicacion:

- **Que es:** `sendRequest` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** separa una parte de la logica para que el archivo sea mas ordenado.

### Computed: ranchers

Bloque de codigo:

```js
const ranchers = computed(() => {
  const rancherUsers = [];

  iam.demoUsers.forEach(user => {
    if (user.role === 'rancher') {
      rancherUsers.push(user);
    }
  });

  return rancherUsers;
});
```

Explicacion:

- **Que es:** `ranchers` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Como funciona:** arma un arreglo y agrega datos que cumplen una condicion.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: filteredRanchers

Bloque de codigo:

```js
const filteredRanchers = computed(() => {

  const term = search.value.trim().toLowerCase();
  if (!term) return ranchers.value;

  const results = [];

  ranchers.value.forEach(rancher => {
    const herdNames = [];

    livestock.getHerdsByOwnerId(rancher.id).forEach(herd => {
      herdNames.push(herd.name);
    });

    const text = `${rancher.fullName} ${herdNames.join(' ')}`.toLowerCase();

    if (text.includes(term)) {
      results.push(rancher);
    }
  });

  return results;
});
```

Explicacion:

- **Que es:** `filteredRanchers` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Como funciona:** arma un arreglo y agrega datos que cumplen una condicion.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Constante: router

Bloque de codigo:

```js
const router = useRouter();
```

Explicacion:

- **Que es:** `router` es una constante usada en este archivo.
- **Para que sirve:** guarda una herramienta, store o router para usarlo despues.

### Constante: iam

Bloque de codigo:

```js
const iam = useIamStore();
```

Explicacion:

- **Que es:** `iam` es una constante usada en este archivo.
- **Para que sirve:** guarda una herramienta, store o router para usarlo despues.

### Constante: livestock

Bloque de codigo:

```js
const livestock = useLivestockStore();
```

Explicacion:

- **Que es:** `livestock` es una constante usada en este archivo.
- **Para que sirve:** guarda una herramienta, store o router para usarlo despues.

### Constante: search

Bloque de codigo:

```js
const search = ref('');
```

Explicacion:

- **Que es:** `search` es una constante usada en este archivo.
- **Para que sirve:** guarda un dato reactivo que puede actualizar la interfaz.

## Flujo general del archivo

1. Primero se preparan imports, variables o configuraciones iniciales.
2. En el script se definen datos reactivos, funciones y valores calculados.
3. En el template se muestran esos datos al usuario.
4. Cuando hay botones o formularios, estos llaman funciones del script para navegar, guardar o eliminar.

## Codigo completo del archivo

Este es el archivo completo para ubicar cada bloque explicado. Tiene 135 lineas.

```vue
<script setup>
import {computed, onMounted, ref} from "vue";
import {useRouter} from "vue-router";
import useIamStore from "../../../iam/application/iam.store.js";
import useLivestockStore from "../../../livestock/application/livestock.store.js";

const router = useRouter();

const iam = useIamStore();

const livestock = useLivestockStore();

const search = ref('');

onMounted(async () => {
  if (!livestock.herds.length) await livestock.fetchHerds();
  if (!livestock.loaded) await livestock.fetchAnimals();
});

const ranchers = computed(() => {
  const rancherUsers = [];

  iam.demoUsers.forEach(user => {
    if (user.role === 'rancher') {
      rancherUsers.push(user);
    }
  });

  return rancherUsers;
});

const filteredRanchers = computed(() => {

  const term = search.value.trim().toLowerCase();
  if (!term) return ranchers.value;

  const results = [];

  ranchers.value.forEach(rancher => {
    const herdNames = [];

    livestock.getHerdsByOwnerId(rancher.id).forEach(herd => {
      herdNames.push(herd.name);
    });

    const text = `${rancher.fullName} ${herdNames.join(' ')}`.toLowerCase();

    if (text.includes(term)) {
      results.push(rancher);
    }
  });

  return results;
});

const initials = (name) => {
  const parts = name.split(' ');
  let result = '';
  let usedParts = 0;

  parts.forEach(part => {
    if (part && usedParts < 2) {
      result = result + part[0];
      usedParts++;
    }
  });

  return result.toUpperCase();
};

const isAssignedToCurrentVet = (rancher) => Number(rancher.veterinarianId) === Number(iam.currentUserId);

const herdsByRancher = (rancherId) => livestock.getHerdsByOwnerId(rancherId);

const animalCountByRancher = (rancherId) => livestock.getAnimalsByOwnerId(rancherId).length;

const sendRequest = (rancher) => {
  iam.assignRancherToVeterinarian(rancher.id);
};
</script>

<template>
  <section class="panel client-discovery-panel">
    <div class="panel-header">
      <div>
        <span class="section-chip">Clientes ganaderos</span>
        <h2>Agregar cliente</h2>
        <p>Busca ganaderos registrados y envia una peticion para acceder a sus datos productivos y sanitarios.</p>
      </div>
      <pv-button label="Volver a clientes" icon="pi pi-arrow-left" severity="secondary" outlined @click="router.push('/veterinary/clients')"/>
    </div>

    <div class="client-discovery-toolbar">
      <span class="p-input-icon-left">
        <i class="pi pi-search"></i>
        <pv-input-text v-model="search" placeholder="Buscar por nombre del ganadero o finca"/>
      </span>
      <small>{{ filteredRanchers.length }} ganaderos encontrados</small>
    </div>

    <div class="client-discovery-grid">
      <article v-for="rancher in filteredRanchers" :key="rancher.id" class="client-discovery-card">
        <div class="client-profile">
          <div class="client-avatar" aria-hidden="true">{{ initials(rancher.fullName) }}</div>
          <div>
            <h3>{{ rancher.fullName }}</h3>
            <span>{{ herdsByRancher(rancher.id).length }} fincas - {{ animalCountByRancher(rancher.id) }} animales</span>
          </div>
        </div>

        <div class="farm-chip-list">
          <span v-for="herd in herdsByRancher(rancher.id)" :key="herd.id">{{ herd.name }}</span>
          <span v-if="!herdsByRancher(rancher.id).length">Sin fincas registradas</span>
        </div>

        <footer>
          <pv-tag
            v-if="isAssignedToCurrentVet(rancher)"
            value="Cliente agregado"
            severity="success"
          />
          <pv-button
            v-else
            label="Enviar peticion"
            icon="pi pi-send"
            @click="sendRequest(rancher)"
          />
        </footer>
      </article>
    </div>

    <p v-if="!filteredRanchers.length" class="empty-state">No se encontraron ganaderos con ese criterio.</p>
  </section>
</template>

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Componente Vue usado en la interfaz. Combina logica en script setup y estructura visual en template.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
