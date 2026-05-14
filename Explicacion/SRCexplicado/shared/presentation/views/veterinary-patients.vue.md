# Explicacion de shared/presentation/views/veterinary-patients.vue

## Ubicacion

Archivo original: `anitec-frontend/src/shared/presentation/views/veterinary-patients.vue`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Componente Vue usado en la interfaz. Combina logica en script setup y estructura visual en template.

Pertenece a: Shared, codigo compartido por varias partes de la aplicacion.

Capa presentation/views: pantalla que ve el usuario.

## Tecnologias y recursos usados

- `import {computed, onMounted, ref} from "vue";`: Importa funciones de Vue como `ref`, `computed` u `onMounted` para manejar estado y ciclo de vida.
- `import {useI18n} from "vue-i18n";`: Importa i18n para mostrar textos traducidos con `t(...)`.
- `import {useRoute, useRouter} from "vue-router";`: Importa Vue Router para navegar, leer rutas o definir rutas.
- `import useLivestockStore from "../../../livestock/application/livestock.store.js";`: Importa un store para leer o modificar datos compartidos.

## Elementos de Vue usados

- `<script setup>`: contiene imports, variables reactivas, stores, computed y funciones de la pantalla.
- `<template>`: contiene la interfaz que se renderiza en el navegador.
- Usa `v-for` para repetir elementos de listas.
- Usa `v-if` para mostrar u ocultar contenido.
- Usa `v-model` para conectar campos con variables.
- Usa `@click` para ejecutar acciones de botones.

## Explicacion detallada de funciones, clases, constructores y constantes

### Funcion flecha: selectClient

Bloque de codigo:

```js
const selectClient = () => {
  selectedHerdId.value = 'all';
};
```

Explicacion:

- **Que es:** `selectClient` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** separa una parte de la logica para que el archivo sea mas ordenado.

### Funcion flecha: animalSeverity

Bloque de codigo:

```js
const animalSeverity = (status) => {
  if (status === 'Saludable') return 'success';
  return 'warn';
};
```

Explicacion:

- **Que es:** `animalSeverity` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** decide la severidad o color visual de una etiqueta.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion flecha: birthDateText

Bloque de codigo:

```js
const birthDateText = (birthDate) => {
  if (birthDate) {
    return birthDate;
  }

  return 'Sin fecha';
};
```

Explicacion:

- **Que es:** `birthDateText` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** devuelve texto listo para mostrar en pantalla.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Computed: selectedClient

Bloque de codigo:

```js
const selectedClient = computed(() => {
  let clientFound = null;

  assignedClients.value.forEach(client => {
    if (Number(client.id) === Number(selectedClientId.value)) {
      clientFound = client;
    }
  });

  return clientFound;
});
```

Explicacion:

- **Que es:** `selectedClient` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: clientHerds

Bloque de codigo:

```js
const clientHerds = computed(() => {
  if (selectedClientId.value) {
    return livestock.getHerdsByOwnerId(selectedClientId.value);
  }

  return [];
});
```

Explicacion:

- **Que es:** `clientHerds` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: herdOptions

Bloque de codigo:

```js
const herdOptions = computed(() => {
  const options = [];

  options.push({id: 'all', name: 'Todas las fincas'});

  clientHerds.value.forEach(herd => {
    options.push(herd);
  });

  return options;
});
```

Explicacion:

- **Que es:** `herdOptions` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Como funciona:** arma un arreglo y agrega datos que cumplen una condicion.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: filteredAnimals

Bloque de codigo:

```js
const filteredAnimals = computed(() => {
  if (!selectedClientId.value) return [];
  if (selectedHerdId.value === 'all') return livestock.getAnimalsByOwnerId(selectedClientId.value);

  const animals = [];

  livestock.animals.forEach(animal => {
    if (Number(animal.herdId) === Number(selectedHerdId.value)) {
      animals.push(animal);
    }
  });

  return animals;
});
```

Explicacion:

- **Que es:** `filteredAnimals` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Como funciona:** arma un arreglo y agrega datos que cumplen una condicion.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Constante: route

Bloque de codigo:

```js
const route = useRoute();
```

Explicacion:

- **Que es:** `route` es una constante usada en este archivo.
- **Para que sirve:** guarda una herramienta, store o router para usarlo despues.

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

### Constante: selectedClientId

Bloque de codigo:

```js
const selectedClientId = ref(null);
```

Explicacion:

- **Que es:** `selectedClientId` es una constante usada en este archivo.
- **Para que sirve:** guarda un dato reactivo que puede actualizar la interfaz.

### Constante: selectedHerdId

Bloque de codigo:

```js
const selectedHerdId = ref(null);
```

Explicacion:

- **Que es:** `selectedHerdId` es una constante usada en este archivo.
- **Para que sirve:** guarda un dato reactivo que puede actualizar la interfaz.

## Flujo general del archivo

1. Primero se preparan imports, variables o configuraciones iniciales.
2. En el script se definen datos reactivos, funciones y valores calculados.
3. En el template se muestran esos datos al usuario.
4. Cuando hay botones o formularios, estos llaman funciones del script para navegar, guardar o eliminar.

## Codigo completo del archivo

Este es el archivo completo para ubicar cada bloque explicado. Tiene 160 lineas.

```vue
<script setup>
import {computed, onMounted, ref} from "vue";
import {useI18n} from "vue-i18n";
import {useRoute, useRouter} from "vue-router";
import useLivestockStore from "../../../livestock/application/livestock.store.js";

const {t} = useI18n();

const route = useRoute();

const router = useRouter();

const livestock = useLivestockStore();

const selectedClientId = ref(null);

const selectedHerdId = ref(null);

onMounted(async () => {
  if (!livestock.herds.length) await livestock.fetchHerds();
  if (!livestock.loaded) await livestock.fetchAnimals();

  if (route.query.clientId) {
    selectedClientId.value = Number(route.query.clientId);
  } else if (assignedClients.value[0]) {
    selectedClientId.value = assignedClients.value[0].id;
  } else {
    selectedClientId.value = null;
  }

  selectedHerdId.value = 'all';
});

const assignedClients = computed(() => livestock.getAssignedRanchers());

const selectedClient = computed(() => {
  let clientFound = null;

  assignedClients.value.forEach(client => {
    if (Number(client.id) === Number(selectedClientId.value)) {
      clientFound = client;
    }
  });

  return clientFound;
});

const clientHerds = computed(() => {
  if (selectedClientId.value) {
    return livestock.getHerdsByOwnerId(selectedClientId.value);
  }

  return [];
});

const herdOptions = computed(() => {
  const options = [];

  options.push({id: 'all', name: 'Todas las fincas'});

  clientHerds.value.forEach(herd => {
    options.push(herd);
  });

  return options;
});

const filteredAnimals = computed(() => {
  if (!selectedClientId.value) return [];
  if (selectedHerdId.value === 'all') return livestock.getAnimalsByOwnerId(selectedClientId.value);

  const animals = [];

  livestock.animals.forEach(animal => {
    if (Number(animal.herdId) === Number(selectedHerdId.value)) {
      animals.push(animal);
    }
  });

  return animals;
});

const selectClient = () => {
  selectedHerdId.value = 'all';
};

const animalSeverity = (status) => {
  if (status === 'Saludable') return 'success';
  return 'warn';
};

const birthDateText = (birthDate) => {
  if (birthDate) {
    return birthDate;
  }

  return 'Sin fecha';
};
</script>

<template>
  <section class="panel">
    <div class="panel-header">
      <div>
        <span class="section-chip">Veterinary Workspace</span>
        <h2>{{ t('veterinary.patientsTitle') }}</h2>
        <p>{{ t('veterinary.patientsSubtitle') }}</p>
      </div>
      <div class="veterinary-selector-group">
        <pv-select v-model="selectedClientId" :options="assignedClients" option-label="fullName" option-value="id" placeholder="Selecciona cliente" @change="selectClient"/>
        <pv-select v-model="selectedHerdId" :options="herdOptions" option-label="name" option-value="id" placeholder="Selecciona finca"/>
      </div>
    </div>

    <section v-if="selectedClient" class="client-context-panel">
      <div>
        <span class="section-chip">Cliente seleccionado</span>
        <h3>{{ selectedClient.fullName }}</h3>
      </div>
      <div class="client-stats">
        <span>{{ clientHerds.length }} fincas</span>
        <span>{{ filteredAnimals.length }} animales en vista</span>
      </div>
    </section>

    <div class="record-card-grid patient-card-grid">
      <article v-for="animal in filteredAnimals" :key="animal.id" class="record-card patient-card">
        <header>
          <div>
            <span>{{ animal.tag }}</span>
            <h3>{{ animal.name }}</h3>
          </div>
          <pv-tag :value="animal.status" :severity="animalSeverity(animal.status)"/>
        </header>

        <dl>
          <div><dt>{{ t('animals.species') }}</dt><dd>{{ animal.species }}</dd></div>
          <div><dt>{{ t('animals.breed') }}</dt><dd>{{ animal.breed }}</dd></div>
          <div><dt>{{ t('animals.gender') }}</dt><dd>{{ animal.gender }}</dd></div>
          <div><dt>{{ t('animals.birthDate') }}</dt><dd>{{ birthDateText(animal.birthDate) }}</dd></div>
          <div><dt>{{ t('animals.weight') }}</dt><dd>{{ animal.weight }} kg</dd></div>
          <div><dt>{{ t('veterinary.herd') }}</dt><dd>{{ livestock.getHerdName(animal.herdId) }}</dd></div>
        </dl>

        <footer>
          <pv-button
            :label="t('veterinary.viewHistory')"
            icon="pi pi-file-edit"
            outlined
            @click="router.push({name: 'animal-clinical-history', params: {id: animal.id}})"
          />
        </footer>
      </article>
    </div>

    <p v-if="selectedClient && !filteredAnimals.length" class="empty-state">No hay pacientes registrados para este ganadero.</p>
    <p v-if="!selectedClient" class="empty-state">Selecciona un cliente para ver sus fincas y animales.</p>
  </section>
</template>

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Componente Vue usado en la interfaz. Combina logica en script setup y estructura visual en template.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
