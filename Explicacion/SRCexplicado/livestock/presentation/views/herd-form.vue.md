# Explicacion de livestock/presentation/views/herd-form.vue

## Ubicacion

Archivo original: `anitec-frontend/src/livestock/presentation/views/herd-form.vue`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Vista de formulario. Permite crear o editar datos usando campos conectados con v-model.

Pertenece a: Livestock, encargado de animales, fincas/hatos y datos productivos.

Capa presentation/views: pantalla que ve el usuario.

## Tecnologias y recursos usados

- `import {computed, onMounted, ref} from "vue";`: Importa funciones de Vue como `ref`, `computed` u `onMounted` para manejar estado y ciclo de vida.
- `import {useI18n} from "vue-i18n";`: Importa i18n para mostrar textos traducidos con `t(...)`.
- `import {useRoute, useRouter} from "vue-router";`: Importa Vue Router para navegar, leer rutas o definir rutas.
- `import {Herd} from "../../domain/model/herd.entity.js";`: Importa una entidad para crear objetos con estructura correcta.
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

  const herd = new Herd({
    id,
    name: form.value.name,
    location: form.value.location,
    owner: form.value.owner,
    ownerId: form.value.ownerId,
    veterinarianId: form.value.veterinarianId,
    mainType: form.value.mainType
  });
  if (isEdit.value) await store.updateHerd(herd); else await store.addHerd(herd);
  router.push({name: 'livestock-herds'});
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
  if (isEdit.value) return t('herds.editTitle');
  return t('herds.newTitle');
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

### Constante: mainTypeOptions

Bloque de codigo:

```js
const mainTypeOptions = ['Bovino', 'Ovino', 'Caprino', 'Porcino', 'Aves', 'Mixto', 'Otro'];
```

Explicacion:

- **Que es:** `mainTypeOptions` es una constante usada en este archivo.
- **Para que sirve:** guarda una lista de opciones, colores, rutas o datos reutilizables.

### Constante: form

Bloque de codigo:

```js
const form = ref({name: '', location: '', owner, ownerId, veterinarianId, mainType: 'Mixto'});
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

Este es el archivo completo para ubicar cada bloque explicado. Tiene 101 lineas.

```vue
<script setup>
import {computed, onMounted, ref} from "vue";
import {useI18n} from "vue-i18n";
import {useRoute, useRouter} from "vue-router";
import {Herd} from "../../domain/model/herd.entity.js";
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

const mainTypeOptions = ['Bovino', 'Ovino', 'Caprino', 'Porcino', 'Aves', 'Mixto', 'Otro'];

let owner = '';
let ownerId = null;
let veterinarianId = null;

if (iam.currentFullName) owner = iam.currentFullName;
if (iam.currentUserId) ownerId = iam.currentUserId;
if (iam.currentUser) veterinarianId = iam.currentUser.veterinarianId;

const form = ref({name: '', location: '', owner, ownerId, veterinarianId, mainType: 'Mixto'});

onMounted(async () => {
  if (!store.herds.length) await store.fetchHerds();
  if (isEdit.value) {

    const herd = store.getHerdById(route.params.id);
    if (herd) {
      form.value.name = herd.name;
      form.value.location = herd.location;
      form.value.owner = herd.owner;
      form.value.ownerId = herd.ownerId;
      form.value.veterinarianId = herd.veterinarianId;
      form.value.mainType = herd.mainType;
    } else {
      router.push({name: 'livestock-herds'});
    }
  }
});

const save = async () => {

  let id = null;
  if (isEdit.value) id = route.params.id;

  const herd = new Herd({
    id,
    name: form.value.name,
    location: form.value.location,
    owner: form.value.owner,
    ownerId: form.value.ownerId,
    veterinarianId: form.value.veterinarianId,
    mainType: form.value.mainType
  });
  if (isEdit.value) await store.updateHerd(herd); else await store.addHerd(herd);
  router.push({name: 'livestock-herds'});
};

const formTitle = computed(() => {
  if (isEdit.value) return t('herds.editTitle');
  return t('herds.newTitle');
});
</script>

<template>
  <form class="panel form-grid friendly-form" @submit.prevent="save">
    <div class="form-hero full">
      <i class="pi pi-map-marker"></i>
      <div>
        <span class="section-chip">Livestock BC</span>
        <h2>{{ formTitle }}</h2>
        <p>Registra la finca para separar animales, eventos sanitarios y reportes por ubicacion.</p>
      </div>
    </div>
    <label>{{ t('herds.name') }}<pv-input-text v-model="form.name" placeholder="Ej. Finca Santa Rosa" required/></label>
    <label>{{ t('herds.location') }}<pv-input-text v-model="form.location" placeholder="Distrito, provincia o referencia" required/></label>
    <label>{{ t('herds.mainType') }}<pv-select v-model="form.mainType" :options="mainTypeOptions" editable required/></label>
    <label>{{ t('herds.owner') }}<pv-input-text v-model="form.owner" placeholder="Responsable principal" required/></label>
    <div class="form-actions friendly-actions full">
      <pv-button :label="t('common.save')" icon="pi pi-save" type="submit"/>
      <pv-button :label="t('common.cancel')" severity="secondary" outlined @click="router.push({name: 'livestock-herds'})"/>
    </div>
  </form>
</template>

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Vista de formulario. Permite crear o editar datos usando campos conectados con v-model.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
