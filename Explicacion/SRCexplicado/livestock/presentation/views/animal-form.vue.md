# Explicacion de livestock/presentation/views/animal-form.vue

## Ubicacion

Archivo original: `anitec-frontend/src/livestock/presentation/views/animal-form.vue`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Vista de formulario. Permite crear o editar datos usando campos conectados con v-model.

Pertenece a: Livestock, encargado de animales, fincas/hatos y datos productivos.

Capa presentation/views: pantalla que ve el usuario.

## Tecnologias y recursos usados

- `import {computed, onMounted, ref} from "vue";`: Importa funciones de Vue como `ref`, `computed` u `onMounted` para manejar estado y ciclo de vida.
- `import {useI18n} from "vue-i18n";`: Importa i18n para mostrar textos traducidos con `t(...)`.
- `import {useRoute, useRouter} from "vue-router";`: Importa Vue Router para navegar, leer rutas o definir rutas.
- `import {Animal} from "../../domain/model/animal.entity.js";`: Importa una entidad para crear objetos con estructura correcta.
- `import useLivestockStore from "../../application/livestock.store.js";`: Importa un store para leer o modificar datos compartidos.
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

  const animal = new Animal({
    id,
    tag: form.value.tag,
    name: form.value.name,
    species: form.value.species,
    breed: form.value.breed,
    gender: form.value.gender,
    birthDate: form.value.birthDate,
    weight: form.value.weight,
    status: form.value.status,
    herdId: form.value.herdId
  });
  if (isEdit.value) await store.updateAnimal(animal); else await store.addAnimal(animal);
  router.push({name: 'livestock-animals'});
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

### Computed: herdOptions

Bloque de codigo:

```js
const herdOptions = computed(() => {
  if (iam.currentRole === 'rancher') {
    return store.getHerdsByOwnerId(iam.currentUserId);
  }

  return store.herds;
});
```

Explicacion:

- **Que es:** `herdOptions` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: formTitle

Bloque de codigo:

```js
const formTitle = computed(() => {
  if (isEdit.value) return t('animals.editTitle');
  return t('animals.newTitle');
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
const store = useLivestockStore();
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

### Constante: speciesOptions

Bloque de codigo:

```js
const speciesOptions = ['Bovino', 'Ovino', 'Caprino', 'Porcino', 'Equino', 'Pollo', 'Pato', 'Gallina', 'Pavo', 'Cuy', 'Otro'];
```

Explicacion:

- **Que es:** `speciesOptions` es una constante usada en este archivo.
- **Para que sirve:** guarda una lista de opciones, colores, rutas o datos reutilizables.

### Constante: genderOptions

Bloque de codigo:

```js
const genderOptions = ['Hembra', 'Macho', 'Mixto'];
```

Explicacion:

- **Que es:** `genderOptions` es una constante usada en este archivo.
- **Para que sirve:** guarda una lista de opciones, colores, rutas o datos reutilizables.

### Constante: statusOptions

Bloque de codigo:

```js
const statusOptions = ['Saludable', 'Observacion', 'En tratamiento'];
```

Explicacion:

- **Que es:** `statusOptions` es una constante usada en este archivo.
- **Para que sirve:** guarda una lista de opciones, colores, rutas o datos reutilizables.

### Constante: form

Bloque de codigo:

```js
const form = ref({tag: '', name: '', species: 'Bovino', breed: '', gender: 'Hembra', birthDate: '', weight: 0, status: 'Saludable', herdId: null});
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
import {Animal} from "../../domain/model/animal.entity.js";
import useLivestockStore from "../../application/livestock.store.js";
import useIamStore from "../../../iam/application/iam.store.js";

const {t} = useI18n();

const route = useRoute();

const router = useRouter();

const store = useLivestockStore();

const iam = useIamStore();

const isEdit = computed(() => {
  if (route.params.id) {
    return true;
  }

  return false;
});

const speciesOptions = ['Bovino', 'Ovino', 'Caprino', 'Porcino', 'Equino', 'Pollo', 'Pato', 'Gallina', 'Pavo', 'Cuy', 'Otro'];

const genderOptions = ['Hembra', 'Macho', 'Mixto'];

const statusOptions = ['Saludable', 'Observacion', 'En tratamiento'];

const form = ref({tag: '', name: '', species: 'Bovino', breed: '', gender: 'Hembra', birthDate: '', weight: 0, status: 'Saludable', herdId: null});

const herdOptions = computed(() => {
  if (iam.currentRole === 'rancher') {
    return store.getHerdsByOwnerId(iam.currentUserId);
  }

  return store.herds;
});

onMounted(async () => {
  if (!store.herds.length) await store.fetchHerds();
  if (!store.loaded) await store.fetchAnimals();
  if (isEdit.value) {

    const animal = store.getAnimalById(route.params.id);
    if (animal) {
      form.value.tag = animal.tag;
      form.value.name = animal.name;
      form.value.species = animal.species;
      form.value.breed = animal.breed;
      form.value.gender = animal.gender;
      form.value.birthDate = animal.birthDate;
      form.value.weight = animal.weight;
      form.value.status = animal.status;
      form.value.herdId = animal.herdId;
    } else {
      router.push({name: 'livestock-animals'});
    }
  } else {
    if (herdOptions.value[0]) {
      form.value.herdId = herdOptions.value[0].id;
    } else {
      form.value.herdId = null;
    }
  }
});

const save = async () => {

  let id = null;
  if (isEdit.value) id = route.params.id;

  const animal = new Animal({
    id,
    tag: form.value.tag,
    name: form.value.name,
    species: form.value.species,
    breed: form.value.breed,
    gender: form.value.gender,
    birthDate: form.value.birthDate,
    weight: form.value.weight,
    status: form.value.status,
    herdId: form.value.herdId
  });
  if (isEdit.value) await store.updateAnimal(animal); else await store.addAnimal(animal);
  router.push({name: 'livestock-animals'});
};

const formTitle = computed(() => {
  if (isEdit.value) return t('animals.editTitle');
  return t('animals.newTitle');
});
</script>

<template>
  <form class="panel form-grid friendly-form" @submit.prevent="save">
    <div class="form-hero full">
      <i class="pi pi-id-card"></i>
      <div>
        <span class="section-chip">Livestock BC</span>
        <h2>{{ formTitle }}</h2>
        <p>Completa la ficha basica para identificar al animal dentro de su finca o hato.</p>
      </div>
    </div>
    <label>{{ t('animals.tag') }}<pv-input-text v-model="form.tag" placeholder="Ej. BOV-2026-034" required/></label>
    <label>{{ t('animals.name') }}<pv-input-text v-model="form.name" placeholder="Nombre o identificador corto" required/></label>
    <label>{{ t('animals.species') }}<pv-select v-model="form.species" :options="speciesOptions" editable required/></label>
    <label>{{ t('animals.breed') }}<pv-input-text v-model="form.breed" placeholder="Ej. Holstein, Pekin, Hampshire" required/></label>
    <label>{{ t('animals.gender') }}<pv-select v-model="form.gender" :options="genderOptions"/></label>
    <label>{{ t('animals.birthDate') }}<pv-input-text v-model="form.birthDate" type="date"/></label>
    <label>{{ t('animals.weight') }}<pv-input-number v-model="form.weight" :min="0"/></label>
    <label>{{ t('animals.status') }}<pv-select v-model="form.status" :options="statusOptions"/></label>
    <label>{{ t('animals.herd') }}<pv-select v-model="form.herdId" :options="herdOptions" option-label="name" option-value="id"/></label>
    <div class="form-actions friendly-actions full">
      <pv-button :label="t('common.save')" icon="pi pi-save" type="submit"/>
      <pv-button :label="t('common.cancel')" severity="secondary" outlined @click="router.push({name: 'livestock-animals'})"/>
    </div>
  </form>
</template>

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Vista de formulario. Permite crear o editar datos usando campos conectados con v-model.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
