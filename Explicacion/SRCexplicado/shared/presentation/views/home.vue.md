# Explicacion de shared/presentation/views/home.vue

## Ubicacion

Archivo original: `anitec-frontend/src/shared/presentation/views/home.vue`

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
- `import useFinancialStore from "../../../financial/application/financial.store.js";`: Importa un store para leer o modificar datos compartidos.
- `import useEventsStore from "../../../events/application/events.store.js";`: Importa un store para leer o modificar datos compartidos.

## Elementos de Vue usados

- `<script setup>`: contiene imports, variables reactivas, stores, computed y funciones de la pantalla.
- `<template>`: contiene la interfaz que se renderiza en el navegador.
- Usa `v-for` para repetir elementos de listas.
- Usa `@click` para ejecutar acciones de botones.

## Explicacion detallada de funciones, clases, constructores y constantes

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

### Computed: recentAnimals

Bloque de codigo:

```js
const recentAnimals = computed(() => {
  const list = [];

  livestock.animals.forEach(animal => {
    if (list.length < 4) {
      list.push(animal);
    }
  });

  return list;
});
```

Explicacion:

- **Que es:** `recentAnimals` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Como funciona:** arma un arreglo y agrega datos que cumplen una condicion.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: recentEvents

Bloque de codigo:

```js
const recentEvents = computed(() => {
  const list = [];

  events.events.forEach(event => {
    if (list.length < 4) {
      list.push(event);
    }
  });

  return list;
});
```

Explicacion:

- **Que es:** `recentEvents` es un valor calculado de Vue.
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

## Flujo general del archivo

1. Primero se preparan imports, variables o configuraciones iniciales.
2. En el script se definen datos reactivos, funciones y valores calculados.
3. En el template se muestran esos datos al usuario.
4. Cuando hay botones o formularios, estos llaman funciones del script para navegar, guardar o eliminar.

## Codigo completo del archivo

Este es el archivo completo para ubicar cada bloque explicado. Tiene 136 lineas.

```vue
<script setup>
import {computed, onMounted} from "vue";
import {useI18n} from "vue-i18n";
import {useRouter} from "vue-router";
import useLivestockStore from "../../../livestock/application/livestock.store.js";
import useSanitaryStore from "../../../sanitary/application/sanitary.store.js";
import useFinancialStore from "../../../financial/application/financial.store.js";
import useEventsStore from "../../../events/application/events.store.js";

const {t} = useI18n();

const router = useRouter();

const livestock = useLivestockStore();

const sanitary = useSanitaryStore();

const financial = useFinancialStore();

const events = useEventsStore();

onMounted(() => {
  if (!livestock.loaded) livestock.fetchAnimals();
  if (!sanitary.loaded) sanitary.fetchHealthEvents();
  if (!financial.loaded) financial.fetchRecords();
  if (!events.loaded) events.fetchEvents();
});

const animalSeverity = (status) => {
  if (status === 'Saludable') return 'success';
  return 'warn';
};

const eventSeverity = (priority) => {
  if (priority === 'Alta') return 'danger';
  return 'info';
};

const recentAnimals = computed(() => {
  const list = [];

  livestock.animals.forEach(animal => {
    if (list.length < 4) {
      list.push(animal);
    }
  });

  return list;
});

const recentEvents = computed(() => {
  const list = [];

  events.events.forEach(event => {
    if (list.length < 4) {
      list.push(event);
    }
  });

  return list;
});
</script>

<template>
  <div class="dashboard">
    <section class="hero-panel">
      <div>
        <span class="section-chip">Control rural</span>
        <h2>{{ t('home.title') }}</h2>
        <p>{{ t('home.content') }}</p>
      </div>
      <div class="hero-actions">
        <pv-button :label="t('home.primaryAction')" icon="pi pi-plus" @click="router.push('/livestock/animals/new')"/>
        <pv-button :label="t('home.secondaryAction')" icon="pi pi-chart-line" severity="secondary" outlined @click="router.push('/reports/dashboard')"/>
      </div>
    </section>

    <section class="metric-grid">
      <article class="metric-card">
        <i class="pi pi-id-card"></i>
        <span>Animales</span>
        <strong>{{ livestock.animalCount }}</strong>
        <small>{{ livestock.healthyCount }} saludables</small>
      </article>
      <article class="metric-card">
        <i class="pi pi-heart"></i>
        <span>Alertas sanitarias</span>
        <strong>{{ sanitary.pendingAlerts }}</strong>
        <small>Seguimientos activos</small>
      </article>
      <article class="metric-card">
        <i class="pi pi-wallet"></i>
        <span>Balance mensual</span>
        <strong>S/ {{ financial.balance }}</strong>
        <small>Ingresos menos egresos</small>
      </article>
      <article class="metric-card">
        <i class="pi pi-calendar"></i>
        <span>Prioridad alta</span>
        <strong>{{ events.highPriorityCount }}</strong>
        <small>Eventos proximos</small>
      </article>
    </section>

    <section class="split-grid">
      <article class="panel">
        <div class="panel-header">
          <h3>Animales recientes</h3>
          <router-link to="/livestock/animals">Ver todos</router-link>
        </div>
        <div class="compact-list">
          <div v-for="animal in recentAnimals" :key="animal.id" class="compact-row">
            <span>{{ animal.tag }}</span>
            <strong>{{ animal.name }}</strong>
            <pv-tag :value="animal.status" :severity="animalSeverity(animal.status)"/>
          </div>
        </div>
      </article>

      <article class="panel">
        <div class="panel-header">
          <h3>Proximas actividades</h3>
          <router-link to="/events/calendar">Abrir calendario</router-link>
        </div>
        <div class="compact-list">
          <div v-for="event in recentEvents" :key="event.id" class="compact-row">
            <span>{{ event.date }}</span>
            <strong>{{ event.title }}</strong>
            <pv-tag :value="event.priority" :severity="eventSeverity(event.priority)"/>
          </div>
        </div>
      </article>
    </section>
  </div>
</template>

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Componente Vue usado en la interfaz. Combina logica en script setup y estructura visual en template.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
