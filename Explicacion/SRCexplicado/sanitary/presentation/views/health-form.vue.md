# Explicacion de sanitary/presentation/views/health-form.vue

## Ubicacion

Archivo original: `anitec-frontend/src/sanitary/presentation/views/health-form.vue`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Vista de formulario. Permite crear o editar datos usando campos conectados con v-model.

Pertenece a: Sanitary, encargado de eventos sanitarios e historial clinico.

Capa presentation/views: pantalla que ve el usuario.

## Tecnologias y recursos usados

- `import {computed, onMounted, ref} from "vue";`: Importa funciones de Vue como `ref`, `computed` u `onMounted` para manejar estado y ciclo de vida.
- `import {useI18n} from "vue-i18n";`: Importa i18n para mostrar textos traducidos con `t(...)`.
- `import {useRoute, useRouter} from "vue-router";`: Importa Vue Router para navegar, leer rutas o definir rutas.
- `import {HealthEvent} from "../../domain/model/health-event.entity.js";`: Importa una entidad para crear objetos con estructura correcta.
- `import useSanitaryStore from "../../application/sanitary.store.js";`: Importa un store para leer o modificar datos compartidos.
- `import useLivestockStore from "../../../livestock/application/livestock.store.js";`: Importa un store para leer o modificar datos compartidos.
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

  const event = new HealthEvent({
    id,
    animalId: form.value.animalId,
    type: form.value.type,
    date: form.value.date,
    description: form.value.description,
    veterinarian: form.value.veterinarian,
    diagnosis: form.value.diagnosis,
    treatment: form.value.treatment,
    prescription: form.value.prescription,
    followUp: form.value.followUp,
    nextDueDate: form.value.nextDueDate
  });
  if (isEdit.value) await store.updateHealthEvent(event); else await store.addHealthEvent(event);
  router.push({name: 'sanitary-health-events'});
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

### Computed: animalOptions

Bloque de codigo:

```js
const animalOptions = computed(() => {
  if (iam.currentRole === 'veterinarian') return livestock.getAnimalsByVeterinarianId(iam.currentUserId);
  if (iam.currentRole === 'rancher') return livestock.getAnimalsByOwnerId(iam.currentUserId);
  return livestock.animals;
});
```

Explicacion:

- **Que es:** `animalOptions` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: formTitle

Bloque de codigo:

```js
const formTitle = computed(() => {
  if (isEdit.value) return t('health.editTitle');
  return t('health.newTitle');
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

### Constante: typeOptions

Bloque de codigo:

```js
const typeOptions = ['Incidencia', 'Vacuna', 'Tratamiento', 'Diagnostico', 'Revision'];
```

Explicacion:

- **Que es:** `typeOptions` es una constante usada en este archivo.
- **Para que sirve:** guarda una lista de opciones, colores, rutas o datos reutilizables.

### Constante: form

Bloque de codigo:

```js
const form = ref({animalId: null, type: 'Incidencia', date: '', description: '', veterinarian: '', diagnosis: '', treatment: '', prescription: '', followUp: '', nextDueDate: ''});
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

Este es el archivo completo para ubicar cada bloque explicado. Tiene 123 lineas.

```vue
<script setup>
import {computed, onMounted, ref} from "vue";
import {useI18n} from "vue-i18n";
import {useRoute, useRouter} from "vue-router";
import {HealthEvent} from "../../domain/model/health-event.entity.js";
import useSanitaryStore from "../../application/sanitary.store.js";
import useLivestockStore from "../../../livestock/application/livestock.store.js";
import useIamStore from "../../../iam/application/iam.store.js";

const {t} = useI18n();

const route = useRoute();

const router = useRouter();

const store = useSanitaryStore();

const livestock = useLivestockStore();

const iam = useIamStore();

const isEdit = computed(() => {
  if (route.params.id) {
    return true;
  }

  return false;
});

const typeOptions = ['Incidencia', 'Vacuna', 'Tratamiento', 'Diagnostico', 'Revision'];

const form = ref({animalId: null, type: 'Incidencia', date: '', description: '', veterinarian: '', diagnosis: '', treatment: '', prescription: '', followUp: '', nextDueDate: ''});

const animalOptions = computed(() => {
  if (iam.currentRole === 'veterinarian') return livestock.getAnimalsByVeterinarianId(iam.currentUserId);
  if (iam.currentRole === 'rancher') return livestock.getAnimalsByOwnerId(iam.currentUserId);
  return livestock.animals;
});

onMounted(async () => {
  if (!livestock.loaded) await livestock.fetchAnimals();
  if (!store.loaded) await store.fetchHealthEvents();
  if (isEdit.value) {

    const event = store.getHealthEventById(route.params.id);
    if (event) {
      form.value.animalId = event.animalId;
      form.value.type = event.type;
      form.value.date = event.date;
      form.value.description = event.description;
      form.value.veterinarian = event.veterinarian;
      form.value.diagnosis = event.diagnosis;
      form.value.treatment = event.treatment;
      form.value.prescription = event.prescription;
      form.value.followUp = event.followUp;
      form.value.nextDueDate = event.nextDueDate;
    } else {
      router.push({name: 'sanitary-health-events'});
    }
  } else {
    if (animalOptions.value[0]) {
      form.value.animalId = animalOptions.value[0].id;
    } else {
      form.value.animalId = null;
    }
  }
});

const save = async () => {

  let id = null;
  if (isEdit.value) id = route.params.id;

  const event = new HealthEvent({
    id,
    animalId: form.value.animalId,
    type: form.value.type,
    date: form.value.date,
    description: form.value.description,
    veterinarian: form.value.veterinarian,
    diagnosis: form.value.diagnosis,
    treatment: form.value.treatment,
    prescription: form.value.prescription,
    followUp: form.value.followUp,
    nextDueDate: form.value.nextDueDate
  });
  if (isEdit.value) await store.updateHealthEvent(event); else await store.addHealthEvent(event);
  router.push({name: 'sanitary-health-events'});
};

const formTitle = computed(() => {
  if (isEdit.value) return t('health.editTitle');
  return t('health.newTitle');
});
</script>

<template>
  <form class="panel form-grid friendly-form" @submit.prevent="save">
    <div class="form-hero full">
      <i class="pi pi-heart"></i>
      <div>
        <span class="section-chip">Sanitary BC</span>
        <h2>{{ formTitle }}</h2>
        <p>Documenta sintomas, diagnostico, tratamiento y seguimiento sanitario del animal.</p>
      </div>
    </div>
    <label>{{ t('health.animal') }}<pv-select v-model="form.animalId" :options="animalOptions" option-label="name" option-value="id"/></label>
    <label>{{ t('health.type') }}<pv-select v-model="form.type" :options="typeOptions"/></label>
    <label>{{ t('health.date') }}<pv-input-text v-model="form.date" type="date" required/></label>
    <label>{{ t('health.nextDueDate') }}<pv-input-text v-model="form.nextDueDate" type="date"/></label>
    <label>{{ t('health.veterinarian') }}<pv-input-text v-model="form.veterinarian" placeholder="Nombre del responsable" required/></label>
    <label class="full">{{ t('health.description') }}<pv-textarea v-model="form.description" rows="4" placeholder="Describe sintomas, hallazgos u observaciones" required/></label>
    <label class="full">{{ t('health.diagnosis') }}<pv-textarea v-model="form.diagnosis" rows="3"/></label>
    <label class="full">{{ t('health.treatment') }}<pv-textarea v-model="form.treatment" rows="3"/></label>
    <label class="full">{{ t('health.prescription') }}<pv-textarea v-model="form.prescription" rows="3"/></label>
    <label class="full">{{ t('health.followUp') }}<pv-textarea v-model="form.followUp" rows="3"/></label>
    <div class="form-actions friendly-actions full">
      <pv-button :label="t('common.save')" icon="pi pi-save" type="submit"/>
      <pv-button :label="t('common.cancel')" severity="secondary" outlined @click="router.push({name:'sanitary-health-events'})"/>
    </div>
  </form>
</template>

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Vista de formulario. Permite crear o editar datos usando campos conectados con v-model.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
