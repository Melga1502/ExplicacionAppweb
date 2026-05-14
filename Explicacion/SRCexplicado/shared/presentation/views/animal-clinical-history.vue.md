# Explicacion de shared/presentation/views/animal-clinical-history.vue

## Ubicacion

Archivo original: `anitec-frontend/src/shared/presentation/views/animal-clinical-history.vue`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Componente Vue usado en la interfaz. Combina logica en script setup y estructura visual en template.

Pertenece a: Shared, codigo compartido por varias partes de la aplicacion.

Capa presentation/views: pantalla que ve el usuario.

## Tecnologias y recursos usados

- `import {computed, onMounted} from "vue";`: Importa funciones de Vue como `ref`, `computed` u `onMounted` para manejar estado y ciclo de vida.
- `import {useI18n} from "vue-i18n";`: Importa i18n para mostrar textos traducidos con `t(...)`.
- `import {useRoute, useRouter} from "vue-router";`: Importa Vue Router para navegar, leer rutas o definir rutas.
- `import useLivestockStore from "../../../livestock/application/livestock.store.js";`: Importa un store para leer o modificar datos compartidos.
- `import useSanitaryStore from "../../../sanitary/application/sanitary.store.js";`: Importa un store para leer o modificar datos compartidos.

## Elementos de Vue usados

- `<script setup>`: contiene imports, variables reactivas, stores, computed y funciones de la pantalla.
- `<template>`: contiene la interfaz que se renderiza en el navegador.
- Usa `v-for` para repetir elementos de listas.
- Usa `v-if` para mostrar u ocultar contenido.
- Usa `@click` para ejecutar acciones de botones.

## Explicacion detallada de funciones, clases, constructores y constantes

### Funcion flecha: recordLabel

Bloque de codigo:

```js
const recordLabel = (record) => {
  if (record.nextDueDate) return 'Seguimiento';
  return 'Cerrado';
};
```

Explicacion:

- **Que es:** `recordLabel` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** separa una parte de la logica para que el archivo sea mas ordenado.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion flecha: recordSeverity

Bloque de codigo:

```js
const recordSeverity = (record) => {
  if (record.nextDueDate) return 'warn';
  return 'success';
};
```

Explicacion:

- **Que es:** `recordSeverity` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** decide la severidad o color visual de una etiqueta.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion flecha: pendingText

Bloque de codigo:

```js
const pendingText = (value) => {
  if (value) return value;
  return 'Pendiente';
};
```

Explicacion:

- **Que es:** `pendingText` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** devuelve texto listo para mostrar en pantalla.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion flecha: followUpText

Bloque de codigo:

```js
const followUpText = (value) => {
  if (value) return value;
  return 'Sin seguimiento registrado';
};
```

Explicacion:

- **Que es:** `followUpText` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** devuelve texto listo para mostrar en pantalla.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Computed: records

Bloque de codigo:

```js
const records = computed(() => {
  const animalRecords = [];

  sanitary.healthEvents.forEach(event => {
    if (Number(event.animalId) === Number(route.params.id)) {
      animalRecords.push(event);
    }
  });

  return animalRecords;
});
```

Explicacion:

- **Que es:** `records` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Como funciona:** arma un arreglo y agrega datos que cumplen una condicion.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: herdName

Bloque de codigo:

```js
const herdName = computed(() => {
  if (animal.value) {
    return livestock.getHerdName(animal.value.herdId);
  }

  return 'Sin hato';
});
```

Explicacion:

- **Que es:** `herdName` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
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

### Constante: sanitary

Bloque de codigo:

```js
const sanitary = useSanitaryStore();
```

Explicacion:

- **Que es:** `sanitary` es una constante usada en este archivo.
- **Para que sirve:** guarda una herramienta, store o router para usarlo despues.

## Flujo general del archivo

1. Primero se preparan imports, variables o configuraciones iniciales.
2. En el script se definen datos reactivos, funciones y valores calculados.
3. En el template se muestran esos datos al usuario.
4. Cuando hay botones o formularios, estos llaman funciones del script para navegar, guardar o eliminar.

## Codigo completo del archivo

Este es el archivo completo para ubicar cada bloque explicado. Tiene 111 lineas.

```vue
<script setup>
import {computed, onMounted} from "vue";
import {useI18n} from "vue-i18n";
import {useRoute, useRouter} from "vue-router";
import useLivestockStore from "../../../livestock/application/livestock.store.js";
import useSanitaryStore from "../../../sanitary/application/sanitary.store.js";

const {t} = useI18n();

const route = useRoute();

const router = useRouter();

const livestock = useLivestockStore();

const sanitary = useSanitaryStore();

onMounted(() => {
  if (!livestock.loaded) livestock.fetchAnimals();
  if (!livestock.herds.length) livestock.fetchHerds();
  if (!sanitary.loaded) sanitary.fetchHealthEvents();
});

const animal = computed(() => livestock.getAnimalById(route.params.id));

const records = computed(() => {
  const animalRecords = [];

  sanitary.healthEvents.forEach(event => {
    if (Number(event.animalId) === Number(route.params.id)) {
      animalRecords.push(event);
    }
  });

  return animalRecords;
});

const herdName = computed(() => {
  if (animal.value) {
    return livestock.getHerdName(animal.value.herdId);
  }

  return 'Sin hato';
});

const recordLabel = (record) => {
  if (record.nextDueDate) return 'Seguimiento';
  return 'Cerrado';
};

const recordSeverity = (record) => {
  if (record.nextDueDate) return 'warn';
  return 'success';
};

const pendingText = (value) => {
  if (value) return value;
  return 'Pendiente';
};

const followUpText = (value) => {
  if (value) return value;
  return 'Sin seguimiento registrado';
};
</script>

<template>
  <div class="dashboard">
    <section class="role-hero veterinarian-hero">
      <div>
        <span class="section-chip">Clinical Record</span>
        <h2>{{ t('veterinary.clinicalHistoryTitle') }}</h2>
        <p>{{ t('veterinary.clinicalHistorySubtitle') }}</p>
      </div>
      <pv-button :label="t('health.new')" icon="pi pi-plus" @click="router.push('/sanitary/health-events/new')"/>
    </section>

    <section v-if="animal" class="metric-grid compact">
      <article class="metric-card"><span>{{ t('animals.name') }}</span><strong>{{ animal.name }}</strong><small>{{ animal.tag }}</small></article>
      <article class="metric-card"><span>{{ t('animals.herd') }}</span><strong>{{ herdName }}</strong><small>{{ animal.species }} - {{ animal.breed }}</small></article>
      <article class="metric-card"><span>{{ t('animals.status') }}</span><strong>{{ animal.status }}</strong><small>{{ animal.weight }} kg</small></article>
    </section>

    <section class="panel">
      <div class="panel-header">
        <div>
          <span class="section-chip">Sanitary BC</span>
          <h3>{{ t('dashboards.recentHealthEvents') }}</h3>
        </div>
      </div>
      <div class="clinical-record-list">
        <article v-for="record in records" :key="record.id" class="clinical-record-card">
          <header>
            <div>
              <strong>{{ record.type }}</strong>
              <span>{{ record.date }} - {{ record.veterinarian }}</span>
            </div>
            <pv-tag :value="recordLabel(record)" :severity="recordSeverity(record)"/>
          </header>
          <p><b>{{ t('health.description') }}:</b> {{ record.description }}</p>
          <p><b>{{ t('health.diagnosis') }}:</b> {{ pendingText(record.diagnosis) }}</p>
          <p><b>{{ t('health.treatment') }}:</b> {{ pendingText(record.treatment) }}</p>
          <p><b>{{ t('health.prescription') }}:</b> {{ pendingText(record.prescription) }}</p>
          <p><b>{{ t('health.followUp') }}:</b> {{ followUpText(record.followUp) }}</p>
        </article>
      </div>
      <p v-if="!records.length" class="empty-state">Este animal aun no tiene registros sanitarios.</p>
    </section>
  </div>
</template>

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Componente Vue usado en la interfaz. Combina logica en script setup y estructura visual en template.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
