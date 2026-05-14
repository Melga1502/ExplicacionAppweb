# Explicacion de sanitary/presentation/views/health-list.vue

## Ubicacion

Archivo original: `anitec-frontend/src/sanitary/presentation/views/health-list.vue`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Vista de listado. Muestra registros del modulo y permite acciones como editar o eliminar.

Pertenece a: Sanitary, encargado de eventos sanitarios e historial clinico.

Capa presentation/views: pantalla que ve el usuario.

## Tecnologias y recursos usados

- `import {computed, onMounted, toRefs} from "vue";`: Importa funciones de Vue como `ref`, `computed` u `onMounted` para manejar estado y ciclo de vida.
- `import {useConfirm} from "primevue";`: Importa codigo necesario para este archivo.
- `import {useI18n} from "vue-i18n";`: Importa i18n para mostrar textos traducidos con `t(...)`.
- `import {useRouter} from "vue-router";`: Importa Vue Router para navegar, leer rutas o definir rutas.
- `import useSanitaryStore from "../../application/sanitary.store.js";`: Importa un store para leer o modificar datos compartidos.
- `import useLivestockStore from "../../../livestock/application/livestock.store.js";`: Importa un store para leer o modificar datos compartidos.
- `import useIamStore from "../../../iam/application/iam.store.js";`: Importa un store para leer o modificar datos compartidos.

## Elementos de Vue usados

- `<script setup>`: contiene imports, variables reactivas, stores, computed y funciones de la pantalla.
- `<template>`: contiene la interfaz que se renderiza en el navegador.
- Usa `v-for` para repetir elementos de listas.
- Usa `v-if` para mostrar u ocultar contenido.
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

### Funcion flecha: textOrDefault

Bloque de codigo:

```js
const textOrDefault = (value, defaultText) => {
  if (value) {
    return value;
  }

  return defaultText;
};
```

Explicacion:

- **Que es:** `textOrDefault` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** devuelve texto listo para mostrar en pantalla.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Computed: visibleHealthEvents

Bloque de codigo:

```js
const visibleHealthEvents = computed(() => {
  let visibleAnimals = livestock.animals;

  if (iam.currentRole === 'veterinarian') {
    visibleAnimals = livestock.getAnimalsByVeterinarianId(iam.currentUserId);
  }

  if (iam.currentRole === 'rancher') {
    visibleAnimals = livestock.getAnimalsByOwnerId(iam.currentUserId);
  }

  const visibleAnimalIds = [];

  visibleAnimals.forEach(animal => {
    visibleAnimalIds.push(Number(animal.id));
  });

  const visibleEvents = [];

  healthEvents.value.forEach(event => {
    if (visibleAnimalIds.includes(Number(event.animalId))) {
      visibleEvents.push(event);
    }
  });

  return visibleEvents;
});
```

Explicacion:

- **Que es:** `visibleHealthEvents` es un valor calculado de Vue.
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

### Constante: confirm

Bloque de codigo:

```js
const confirm = useConfirm();
```

Explicacion:

- **Que es:** `confirm` es una constante usada en este archivo.
- **Para que sirve:** guarda una herramienta, store o router para usarlo despues.

### Constante: store

Bloque de codigo:

```js
const store = useSanitaryStore();
```

Explicacion:

- **Que es:** `store` es una constante usada en este archivo.
- **Para que sirve:** guarda una herramienta, store o router para usarlo despues.

### Constante: livestock

Bloque de codigo:

```js
const livestock = useLivestockStore();
```

Explicacion:

- **Que es:** `livestock` es una constante usada en este archivo.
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

Este es el archivo completo para ubicar cada bloque explicado. Tiene 127 lineas.

```vue
<script setup>
import {computed, onMounted, toRefs} from "vue";
import {useConfirm} from "primevue";
import {useI18n} from "vue-i18n";
import {useRouter} from "vue-router";
import useSanitaryStore from "../../application/sanitary.store.js";
import useLivestockStore from "../../../livestock/application/livestock.store.js";
import useIamStore from "../../../iam/application/iam.store.js";

const {t} = useI18n();

const router = useRouter();

const confirm = useConfirm();

const store = useSanitaryStore();

const livestock = useLivestockStore();

const iam = useIamStore();
const {healthEvents, loaded, errors} = toRefs(store);

const visibleHealthEvents = computed(() => {
  let visibleAnimals = livestock.animals;

  if (iam.currentRole === 'veterinarian') {
    visibleAnimals = livestock.getAnimalsByVeterinarianId(iam.currentUserId);
  }

  if (iam.currentRole === 'rancher') {
    visibleAnimals = livestock.getAnimalsByOwnerId(iam.currentUserId);
  }

  const visibleAnimalIds = [];

  visibleAnimals.forEach(animal => {
    visibleAnimalIds.push(Number(animal.id));
  });

  const visibleEvents = [];

  healthEvents.value.forEach(event => {
    if (visibleAnimalIds.includes(Number(event.animalId))) {
      visibleEvents.push(event);
    }
  });

  return visibleEvents;
});

onMounted(() => {
  if (!store.loaded) store.fetchHealthEvents();
  if (!livestock.loaded) livestock.fetchAnimals();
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

const textOrDefault = (value, defaultText) => {
  if (value) {
    return value;
  }

  return defaultText;
};

const confirmDelete = (event) => confirm.require({
  message: t('health.confirmDelete'),
  header: t('common.confirmDelete'),
  icon: 'pi pi-exclamation-triangle',
  accept: () => store.deleteHealthEvent(event)
});
</script>

<template>
  <div class="panel">
    <div class="panel-header">
      <div><span class="section-chip">Sanitary BC</span><h2>{{ t('health.title') }}</h2></div>
      <pv-button :label="t('health.new')" icon="pi pi-plus" @click="router.push({name:'sanitary-health-event-new'})"/>
    </div>
    <div v-if="!loaded" class="empty-state">Cargando eventos sanitarios...</div>

    <div v-else class="record-card-grid health-card-grid">
      <article v-for="event in visibleHealthEvents" :key="event.id" class="record-card health-record-card">
        <header>
          <div>
            <span>{{ event.date }}</span>
            <h3>{{ animalName(event.animalId) }}</h3>
          </div>
          <pv-tag :value="event.type" severity="info"/>
        </header>

        <p>{{ event.description }}</p>

        <dl>
          <div><dt>{{ t('health.animal') }}</dt><dd>{{ animalName(event.animalId) }}</dd></div>
          <div><dt>{{ t('health.type') }}</dt><dd>{{ event.type }}</dd></div>
          <div><dt>{{ t('health.date') }}</dt><dd>{{ event.date }}</dd></div>
          <div><dt>{{ t('health.veterinarian') }}</dt><dd>{{ textOrDefault(event.veterinarian, 'Sin asignar') }}</dd></div>
          <div><dt>{{ t('health.diagnosis') }}</dt><dd>{{ textOrDefault(event.diagnosis, 'Sin diagnostico') }}</dd></div>
          <div><dt>{{ t('health.treatment') }}</dt><dd>{{ textOrDefault(event.treatment, 'Sin tratamiento') }}</dd></div>
          <div><dt>{{ t('health.prescription') }}</dt><dd>{{ textOrDefault(event.prescription, 'Sin receta') }}</dd></div>
          <div><dt>{{ t('health.followUp') }}</dt><dd>{{ textOrDefault(event.followUp, 'Sin seguimiento') }}</dd></div>
          <div><dt>{{ t('health.nextDueDate') }}</dt><dd>{{ textOrDefault(event.nextDueDate, 'Sin fecha') }}</dd></div>
        </dl>

        <footer>
          <pv-button :label="t('common.edit')" icon="pi pi-pencil" outlined @click="router.push({name:'sanitary-health-event-edit', params:{id: event.id}})"/>
          <pv-button :label="t('common.delete')" icon="pi pi-trash" severity="danger" text @click="confirmDelete(event)"/>
        </footer>
      </article>
    </div>

    <p v-if="loaded && !visibleHealthEvents.length" class="empty-state">No hay eventos sanitarios registrados.</p>
    <p v-if="errors.length" class="error-text">{{ t('common.errors') }}</p>
  </div>
</template>

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Vista de listado. Muestra registros del modulo y permite acciones como editar o eliminar.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
