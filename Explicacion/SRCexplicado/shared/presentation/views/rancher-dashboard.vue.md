# Explicacion de shared/presentation/views/rancher-dashboard.vue

## Ubicacion

Archivo original: `anitec-frontend/src/shared/presentation/views/rancher-dashboard.vue`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Vista tipo dashboard. Resume informacion importante en metricas, tarjetas y tablas/graficas.

Pertenece a: Shared, codigo compartido por varias partes de la aplicacion.

Capa presentation/views: pantalla que ve el usuario.

## Tecnologias y recursos usados

- `import {computed, onMounted, ref} from "vue";`: Importa funciones de Vue como `ref`, `computed` u `onMounted` para manejar estado y ciclo de vida.
- `import {useI18n} from "vue-i18n";`: Importa i18n para mostrar textos traducidos con `t(...)`.
- `import {useRouter} from "vue-router";`: Importa Vue Router para navegar, leer rutas o definir rutas.
- `import useLivestockStore from "../../../livestock/application/livestock.store.js";`: Importa un store para leer o modificar datos compartidos.
- `import useSanitaryStore from "../../../sanitary/application/sanitary.store.js";`: Importa un store para leer o modificar datos compartidos.
- `import useFinancialStore from "../../../financial/application/financial.store.js";`: Importa un store para leer o modificar datos compartidos.
- `import useEventsStore from "../../../events/application/events.store.js";`: Importa un store para leer o modificar datos compartidos.
- `import useIamStore from "../../../iam/application/iam.store.js";`: Importa un store para leer o modificar datos compartidos.

## Elementos de Vue usados

- `<script setup>`: contiene imports, variables reactivas, stores, computed y funciones de la pantalla.
- `<template>`: contiene la interfaz que se renderiza en el navegador.
- Usa `v-for` para repetir elementos de listas.
- Usa `v-if` para mostrar u ocultar contenido.
- Usa `v-model` para conectar campos con variables.
- Usa `@click` para ejecutar acciones de botones.

## Explicacion detallada de funciones, clases, constructores y constantes

### Funcion flecha: animalName

Bloque de codigo:

```js
const animalName = (id) => {
  let name = 'Animal';

  livestock.animals.forEach(animal => {
    if (Number(animal.id) === Number(id)) {
      name = animal.name;
    }
  });

  return name;
};
```

Explicacion:

- **Que es:** `animalName` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** devuelve texto listo para mostrar en pantalla.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion flecha: healthEventLabel

Bloque de codigo:

```js
const healthEventLabel = (event) => {
  if (event.nextDueDate) return 'Seguimiento';
  return 'Cerrado';
};
```

Explicacion:

- **Que es:** `healthEventLabel` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** separa una parte de la logica para que el archivo sea mas ordenado.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion flecha: healthEventSeverity

Bloque de codigo:

```js
const healthEventSeverity = (event) => {
  if (event.nextDueDate) return 'warn';
  return 'success';
};
```

Explicacion:

- **Que es:** `healthEventSeverity` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** decide la severidad o color visual de una etiqueta.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion flecha: eventSeverity

Bloque de codigo:

```js
const eventSeverity = (priority) => {
  if (priority === 'Alta') return 'danger';
  return 'info';
};
```

Explicacion:

- **Que es:** `eventSeverity` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** decide la severidad o color visual de una etiqueta.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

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

### Computed: herdOptions

Bloque de codigo:

```js
const herdOptions = computed(() => {
  const options = [{id: 'all', name: t('herds.all')}];

  livestock.getHerdsByOwnerId(iam.currentUserId).forEach(herd => {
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

### Computed: rancherHerd

Bloque de codigo:

```js
const rancherHerd = computed(() => {
  let selectedHerd = null;

  rancherHerds.value.forEach(herd => {
    if (Number(herd.id) === Number(selectedHerdId.value)) {
      selectedHerd = herd;
    }
  });

  return selectedHerd;
});
```

Explicacion:

- **Que es:** `rancherHerd` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: rancherAnimals

Bloque de codigo:

```js
const rancherAnimals = computed(() => {
  if (selectedHerdId.value === 'all') return livestock.getAnimalsByOwnerId(iam.currentUserId);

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

- **Que es:** `rancherAnimals` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Como funciona:** arma un arreglo y agrega datos que cumplen una condicion.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: animalsAtRisk

Bloque de codigo:

```js
const animalsAtRisk = computed(() => {
  const animals = [];

  rancherAnimals.value.forEach(animal => {
    if (animal.status !== 'Saludable') {
      animals.push(animal);
    }
  });

  return animals;
});
```

Explicacion:

- **Que es:** `animalsAtRisk` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Como funciona:** arma un arreglo y agrega datos que cumplen una condicion.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: rancherHealthEvents

Bloque de codigo:

```js
const rancherHealthEvents = computed(() => {
  const healthEvents = [];

  sanitary.healthEvents.forEach(event => {
    rancherAnimals.value.forEach(animal => {
      if (Number(animal.id) === Number(event.animalId)) {
        healthEvents.push(event);
      }
    });
  });

  return healthEvents;
});
```

Explicacion:

- **Que es:** `rancherHealthEvents` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Como funciona:** arma un arreglo y agrega datos que cumplen una condicion.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: upcomingEvents

Bloque de codigo:

```js
const upcomingEvents = computed(() => {
  const list = events.events.slice();
  list.sort((firstEvent, secondEvent) => firstEvent.date.localeCompare(secondEvent.date));
  return list.slice(0, 4);
});
```

Explicacion:

- **Que es:** `upcomingEvents` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: recentHealthEvents

Bloque de codigo:

```js
const recentHealthEvents = computed(() => {
  const list = rancherHealthEvents.value.slice();
  list.sort((firstEvent, secondEvent) => secondEvent.date.localeCompare(firstEvent.date));
  return list.slice(0, 4);
});
```

Explicacion:

- **Que es:** `recentHealthEvents` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: selectedHerdName

Bloque de codigo:

```js
const selectedHerdName = computed(() => {
  if (selectedHerdId.value === 'all') return t('herds.all');
  if (rancherHerd.value) return rancherHerd.value.name;
  return '';
});
```

Explicacion:

- **Que es:** `selectedHerdName` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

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

### Constante: financial

Bloque de codigo:

```js
const financial = useFinancialStore();
```

Explicacion:

- **Que es:** `financial` es una constante usada en este archivo.
- **Para que sirve:** guarda una herramienta, store o router para usarlo despues.

### Constante: events

Bloque de codigo:

```js
const events = useEventsStore();
```

Explicacion:

- **Que es:** `events` es una constante usada en este archivo.
- **Para que sirve:** guarda una herramienta, store o router para usarlo despues.

### Constante: iam

Bloque de codigo:

```js
const iam = useIamStore();
```

Explicacion:

- **Que es:** `iam` es una constante usada en este archivo.
- **Para que sirve:** guarda una herramienta, store o router para usarlo despues.

### Constante: selectedHerdId

Bloque de codigo:

```js
const selectedHerdId = ref('all');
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

Este es el archivo completo para ubicar cada bloque explicado. Tiene 262 lineas.

```vue
<script setup>
import {computed, onMounted, ref} from "vue";
import {useI18n} from "vue-i18n";
import {useRouter} from "vue-router";
import useLivestockStore from "../../../livestock/application/livestock.store.js";
import useSanitaryStore from "../../../sanitary/application/sanitary.store.js";
import useFinancialStore from "../../../financial/application/financial.store.js";
import useEventsStore from "../../../events/application/events.store.js";
import useIamStore from "../../../iam/application/iam.store.js";

const {t} = useI18n();

const router = useRouter();

const livestock = useLivestockStore();

const sanitary = useSanitaryStore();

const financial = useFinancialStore();

const events = useEventsStore();

const iam = useIamStore();

const selectedHerdId = ref('all');

onMounted(() => {
  if (!livestock.loaded) livestock.fetchAnimals();
  if (!livestock.herds.length) livestock.fetchHerds();
  if (!sanitary.loaded) sanitary.fetchHealthEvents();
  if (!financial.loaded) financial.fetchRecords();
  if (!events.loaded) events.fetchEvents();
});

const herdOptions = computed(() => {
  const options = [{id: 'all', name: t('herds.all')}];

  livestock.getHerdsByOwnerId(iam.currentUserId).forEach(herd => {
    options.push(herd);
  });

  return options;
});

const rancherHerds = computed(() => livestock.getHerdsByOwnerId(iam.currentUserId));

const rancherHerd = computed(() => {
  let selectedHerd = null;

  rancherHerds.value.forEach(herd => {
    if (Number(herd.id) === Number(selectedHerdId.value)) {
      selectedHerd = herd;
    }
  });

  return selectedHerd;
});

const rancherAnimals = computed(() => {
  if (selectedHerdId.value === 'all') return livestock.getAnimalsByOwnerId(iam.currentUserId);

  const animals = [];

  livestock.animals.forEach(animal => {
    if (Number(animal.herdId) === Number(selectedHerdId.value)) {
      animals.push(animal);
    }
  });

  return animals;
});

const animalsAtRisk = computed(() => {
  const animals = [];

  rancherAnimals.value.forEach(animal => {
    if (animal.status !== 'Saludable') {
      animals.push(animal);
    }
  });

  return animals;
});

const rancherHealthEvents = computed(() => {
  const healthEvents = [];

  sanitary.healthEvents.forEach(event => {
    rancherAnimals.value.forEach(animal => {
      if (Number(animal.id) === Number(event.animalId)) {
        healthEvents.push(event);
      }
    });
  });

  return healthEvents;
});

const upcomingEvents = computed(() => {
  const list = events.events.slice();
  list.sort((firstEvent, secondEvent) => firstEvent.date.localeCompare(secondEvent.date));
  return list.slice(0, 4);
});

const recentHealthEvents = computed(() => {
  const list = rancherHealthEvents.value.slice();
  list.sort((firstEvent, secondEvent) => secondEvent.date.localeCompare(firstEvent.date));
  return list.slice(0, 4);
});

const animalName = (id) => {
  let name = 'Animal';

  livestock.animals.forEach(animal => {
    if (Number(animal.id) === Number(id)) {
      name = animal.name;
    }
  });

  return name;
};

const selectedHerdName = computed(() => {
  if (selectedHerdId.value === 'all') return t('herds.all');
  if (rancherHerd.value) return rancherHerd.value.name;
  return '';
});

const healthEventLabel = (event) => {
  if (event.nextDueDate) return 'Seguimiento';
  return 'Cerrado';
};

const healthEventSeverity = (event) => {
  if (event.nextDueDate) return 'warn';
  return 'success';
};

const eventSeverity = (priority) => {
  if (priority === 'Alta') return 'danger';
  return 'info';
};

const animalSeverity = (status) => {
  if (status === 'Saludable') return 'success';
  return 'warn';
};
</script>

<template>
  <div class="dashboard">
    <section class="role-hero rancher-hero">
      <div>
        <span class="section-chip">Rancher Workspace</span>
        <h2>{{ t('dashboards.rancherTitle') }}</h2>
        <p>{{ t('dashboards.rancherSubtitle') }}</p>
      </div>
      <div class="hero-actions">
        <pv-button :label="t('dashboards.registerAnimal')" icon="pi pi-plus" @click="router.push('/livestock/animals/new')"/>
        <pv-button :label="t('dashboards.recordHealthIssue')" icon="pi pi-heart" severity="secondary" outlined @click="router.push('/sanitary/health-events/new')"/>
        <pv-button :label="t('dashboards.scheduleVisit')" icon="pi pi-calendar-plus" severity="secondary" outlined @click="router.push('/events/calendar/new')"/>
      </div>
    </section>

    <section class="panel herd-control-panel">
      <div>
        <span class="section-chip">{{ t('herds.myFarms') }}</span>
        <h3>{{ t('herds.title') }}</h3>
      </div>
      <div class="herd-control-actions">
        <pv-select v-model="selectedHerdId" :options="herdOptions" option-label="name" option-value="id"/>
        <pv-button :label="t('herds.new')" icon="pi pi-plus" @click="router.push('/livestock/herds/new')"/>
      </div>
    </section>

    <section class="metric-grid">
      <article class="metric-card">
        <i class="pi pi-warehouse"></i>
        <span>{{ t('herds.animalsInSelection') }}</span>
        <strong>{{ rancherAnimals.length }}</strong>
        <small>{{ selectedHerdName }}</small>
      </article>
      <article class="metric-card">
        <i class="pi pi-exclamation-triangle"></i>
        <span>{{ t('dashboards.animalsAtRisk') }}</span>
        <strong>{{ animalsAtRisk.length }}</strong>
        <small>Observacion o tratamiento</small>
      </article>
      <article class="metric-card">
        <i class="pi pi-wallet"></i>
        <span>{{ t('dashboards.monthlyBalance') }}</span>
        <strong>S/ {{ financial.balance }}</strong>
        <small>Ingresos: S/ {{ financial.incomeTotal }}</small>
      </article>
      <article class="metric-card">
        <i class="pi pi-calendar-clock"></i>
        <span>{{ t('dashboards.upcomingTasks') }}</span>
        <strong>{{ upcomingEvents.length }}</strong>
        <small>Próximas actividades</small>
      </article>
    </section>

    <section class="split-grid">
      <article class="panel">
        <div class="panel-header">
          <div>
            <span class="section-chip">Sanidad</span>
            <h3>{{ t('dashboards.healthAlerts') }}</h3>
          </div>
          <router-link to="/sanitary/health-events">Ver sanidad</router-link>
        </div>
        <div class="compact-list">
          <div v-for="event in recentHealthEvents" :key="event.id" class="compact-row">
            <span>{{ event.date }}</span>
            <strong>{{ animalName(event.animalId) }} - {{ event.type }}</strong>
            <pv-tag :value="healthEventLabel(event)" :severity="healthEventSeverity(event)"/>
          </div>
        </div>
        <p v-if="!recentHealthEvents.length" class="empty-state">No hay atenciones sanitarias registradas para este hato.</p>
      </article>

      <article class="panel">
        <div class="panel-header">
          <div>
            <span class="section-chip">Calendario</span>
            <h3>{{ t('dashboards.upcomingTasks') }}</h3>
          </div>
          <router-link to="/events/calendar">Abrir calendario</router-link>
        </div>
        <div class="timeline-list small">
          <article v-for="event in upcomingEvents" :key="event.id" class="timeline-item">
            <time>{{ event.date }}</time>
            <div>
              <strong>{{ event.title }}</strong>
              <span>{{ event.type }} - {{ event.status }}</span>
            </div>
            <pv-tag :value="event.priority" :severity="eventSeverity(event.priority)"/>
          </article>
        </div>
      </article>
    </section>

    <section class="panel">
      <div class="panel-header">
        <div>
          <span class="section-chip">Inventario animal</span>
          <h3>{{ selectedHerdName }}</h3>
        </div>
        <router-link to="/livestock/animals">Gestionar animales</router-link>
      </div>
      <div class="animal-card-grid">
        <article v-for="animal in rancherAnimals" :key="animal.id" class="animal-card">
          <span>{{ animal.tag }}</span>
          <strong>{{ animal.name }}</strong>
          <small>{{ animal.species }} - {{ animal.breed }} - {{ animal.weight }} kg</small>
          <pv-tag :value="animal.status" :severity="animalSeverity(animal.status)"/>
        </article>
      </div>
    </section>
  </div>
</template>

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Vista tipo dashboard. Resume informacion importante en metricas, tarjetas y tablas/graficas.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
