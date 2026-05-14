# Explicacion de events/presentation/views/event-form.vue

## Ubicacion

Archivo original: `anitec-frontend/src/events/presentation/views/event-form.vue`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Vista de formulario. Permite crear o editar datos usando campos conectados con v-model.

Pertenece a: Events, encargado del calendario y actividades programadas.

Capa presentation/views: pantalla que ve el usuario.

## Tecnologias y recursos usados

- `import {computed, onMounted, ref} from "vue";`: Importa funciones de Vue como `ref`, `computed` u `onMounted` para manejar estado y ciclo de vida.
- `import {useI18n} from "vue-i18n";`: Importa i18n para mostrar textos traducidos con `t(...)`.
- `import {useRoute, useRouter} from "vue-router";`: Importa Vue Router para navegar, leer rutas o definir rutas.
- `import {FarmEvent} from "../../domain/model/farm-event.entity.js";`: Importa una entidad para crear objetos con estructura correcta.
- `import useEventsStore from "../../application/events.store.js";`: Importa un store para leer o modificar datos compartidos.
- `import useIamStore from "../../../iam/application/iam.store.js";`: Importa un store para leer o modificar datos compartidos.

## Elementos de Vue usados

- `<script setup>`: contiene imports, variables reactivas, stores, computed y funciones de la pantalla.
- `<template>`: contiene la interfaz que se renderiza en el navegador.
- Usa `v-model` para conectar campos con variables.
- Usa `@click` para ejecutar acciones de botones.
- Usa `@submit.prevent` para guardar formularios sin recargar.

## Explicacion detallada de funciones, clases, constructores y constantes

### Funcion flecha: save

Bloque de codigo:

```js
const save = async () => {

  let id = null;
  if (isEdit.value) id = route.params.id;

  const event = new FarmEvent({
    id,
    ownerId: form.value.ownerId,
    veterinarianId: form.value.veterinarianId,
    title: form.value.title,
    type: form.value.type,
    date: form.value.date,
    priority: form.value.priority,
    status: form.value.status
  });
  if (isEdit.value) await store.updateEvent(event); else await store.addEvent(event);
  router.push({name: 'events-calendar'});
};
```

Explicacion:

- **Que es:** `save` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** separa una parte de la logica para que el archivo sea mas ordenado.
- **Navegacion:** cambia de pantalla con `router.push`.

### Computed: isEdit

Bloque de codigo:

```js
const isEdit = computed(() => {
  if (route.params.id) {
    return true;
  }

  return false;
});
```

Explicacion:

- **Que es:** `isEdit` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: formTitle

Bloque de codigo:

```js
const formTitle = computed(() => {
  if (isEdit.value) return t('events.editTitle');
  return t('events.newTitle');
});
```

Explicacion:

- **Que es:** `formTitle` es un valor calculado de Vue.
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

### Constante: store

Bloque de codigo:

```js
const store = useEventsStore();
```

Explicacion:

- **Que es:** `store` es una constante usada en este archivo.
- **Para que sirve:** guarda una herramienta, store o router para usarlo despues.

### Constante: iam

Bloque de codigo:

```js
const iam = useIamStore();
```

Explicacion:

- **Que es:** `iam` es una constante usada en este archivo.
- **Para que sirve:** guarda una herramienta, store o router para usarlo despues.

### Constante: typeOptions

Bloque de codigo:

```js
const typeOptions = ['Sanitario', 'Visita veterinaria', 'Productivo', 'Financiero', 'Reproductivo'];
```

Explicacion:

- **Que es:** `typeOptions` es una constante usada en este archivo.
- **Para que sirve:** guarda una lista de opciones, colores, rutas o datos reutilizables.

### Constante: priorityOptions

Bloque de codigo:

```js
const priorityOptions = ['Alta', 'Media', 'Baja'];
```

Explicacion:

- **Que es:** `priorityOptions` es una constante usada en este archivo.
- **Para que sirve:** guarda una lista de opciones, colores, rutas o datos reutilizables.

### Constante: statusOptions

Bloque de codigo:

```js
const statusOptions = ['Pendiente', 'Programado', 'Completado'];
```

Explicacion:

- **Que es:** `statusOptions` es una constante usada en este archivo.
- **Para que sirve:** guarda una lista de opciones, colores, rutas o datos reutilizables.

### Constante: form

Bloque de codigo:

```js
const form = ref({ownerId, veterinarianId, title: '', type: 'Sanitario', date: '', priority: 'Media', status: 'Pendiente'});
```

Explicacion:

- **Que es:** `form` es una constante usada en este archivo.
- **Para que sirve:** guarda un dato reactivo que puede actualizar la interfaz.

## Flujo general del archivo

1. Primero se preparan imports, variables o configuraciones iniciales.
2. En el script se definen datos reactivos, funciones y valores calculados.
3. En el template se muestran esos datos al usuario.
4. Cuando hay botones o formularios, estos llaman funciones del script para navegar, guardar o eliminar.

## Codigo completo del archivo

Este es el archivo completo para ubicar cada bloque explicado. Tiene 106 lineas.

```vue
<script setup>
import {computed, onMounted, ref} from "vue";
import {useI18n} from "vue-i18n";
import {useRoute, useRouter} from "vue-router";
import {FarmEvent} from "../../domain/model/farm-event.entity.js";
import useEventsStore from "../../application/events.store.js";
import useIamStore from "../../../iam/application/iam.store.js";

const {t} = useI18n();

const route = useRoute();

const router = useRouter();

const store = useEventsStore();

const iam = useIamStore();

const isEdit = computed(() => {
  if (route.params.id) {
    return true;
  }

  return false;
});

const typeOptions = ['Sanitario', 'Visita veterinaria', 'Productivo', 'Financiero', 'Reproductivo'];

const priorityOptions = ['Alta', 'Media', 'Baja'];

const statusOptions = ['Pendiente', 'Programado', 'Completado'];

let ownerId = null;
let veterinarianId = null;

if (iam.currentRole === 'rancher') ownerId = iam.currentUserId;
if (iam.currentRole === 'veterinarian') veterinarianId = iam.currentUserId;

const form = ref({ownerId, veterinarianId, title: '', type: 'Sanitario', date: '', priority: 'Media', status: 'Pendiente'});

onMounted(async () => {
  if (!store.loaded) await store.fetchEvents();
  if (isEdit.value) {

    const event = store.getEventById(route.params.id);
    if (event) {
      form.value.ownerId = event.ownerId;
      form.value.veterinarianId = event.veterinarianId;
      form.value.title = event.title;
      form.value.type = event.type;
      form.value.date = event.date;
      form.value.priority = event.priority;
      form.value.status = event.status;
    } else {
      router.push({name: 'events-calendar'});
    }
  }
});

const save = async () => {

  let id = null;
  if (isEdit.value) id = route.params.id;

  const event = new FarmEvent({
    id,
    ownerId: form.value.ownerId,
    veterinarianId: form.value.veterinarianId,
    title: form.value.title,
    type: form.value.type,
    date: form.value.date,
    priority: form.value.priority,
    status: form.value.status
  });
  if (isEdit.value) await store.updateEvent(event); else await store.addEvent(event);
  router.push({name: 'events-calendar'});
};

const formTitle = computed(() => {
  if (isEdit.value) return t('events.editTitle');
  return t('events.newTitle');
});
</script>

<template>
  <form class="panel form-grid friendly-form" @submit.prevent="save">
    <div class="form-hero full">
      <i class="pi pi-calendar-plus"></i>
      <div>
        <span class="section-chip">Events BC</span>
        <h2>{{ formTitle }}</h2>
        <p>Programa actividades, visitas, controles productivos o recordatorios importantes.</p>
      </div>
    </div>
    <label class="full">{{ t('events.eventTitle') }}<pv-input-text v-model="form.title" placeholder="Ej. Vacunacion del lote principal" required/></label>
    <label>{{ t('events.type') }}<pv-select v-model="form.type" :options="typeOptions"/></label>
    <label>{{ t('events.date') }}<pv-input-text v-model="form.date" type="date" required/></label>
    <label>{{ t('events.priority') }}<pv-select v-model="form.priority" :options="priorityOptions"/></label>
    <label>{{ t('events.status') }}<pv-select v-model="form.status" :options="statusOptions"/></label>
    <div class="form-actions friendly-actions full">
      <pv-button :label="t('common.save')" icon="pi pi-save" type="submit"/>
      <pv-button :label="t('common.cancel')" severity="secondary" outlined @click="router.push({name:'events-calendar'})"/>
    </div>
  </form>
</template>

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Vista de formulario. Permite crear o editar datos usando campos conectados con v-model.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
