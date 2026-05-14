# Explicacion de livestock/presentation/views/animal-list.vue

## Ubicacion

Archivo original: `anitec-frontend/src/livestock/presentation/views/animal-list.vue`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Vista de listado. Muestra registros del modulo y permite acciones como editar o eliminar.

Pertenece a: Livestock, encargado de animales, fincas/hatos y datos productivos.

Capa presentation/views: pantalla que ve el usuario.

## Tecnologias y recursos usados

- `import {computed, onMounted, ref, toRefs} from "vue";`: Importa funciones de Vue como `ref`, `computed` u `onMounted` para manejar estado y ciclo de vida.
- `import {useConfirm} from "primevue";`: Importa codigo necesario para este archivo.
- `import {useI18n} from "vue-i18n";`: Importa i18n para mostrar textos traducidos con `t(...)`.
- `import {useRouter} from "vue-router";`: Importa Vue Router para navegar, leer rutas o definir rutas.
- `import useLivestockStore from "../../application/livestock.store.js";`: Importa un store para leer o modificar datos compartidos.
- `import useIamStore from "../../../iam/application/iam.store.js";`: Importa un store para leer o modificar datos compartidos.

## Elementos de Vue usados

- `<script setup>`: contiene imports, variables reactivas, stores, computed y funciones de la pantalla.
- `<template>`: contiene la interfaz que se renderiza en el navegador.
- Usa `v-for` para repetir elementos de listas.
- Usa `v-if` para mostrar u ocultar contenido.
- Usa `v-model` para conectar campos con variables.
- Usa `@click` para ejecutar acciones de botones.

## Explicacion detallada de funciones, clases, constructores y constantes

### Funcion flecha: confirmDelete

Bloque de codigo:

```js
const confirmDelete = (animal) => {
  confirm.require({
    message: t('animals.confirmDelete', {name: animal.name}),
    header: t('common.confirmDelete'),
    icon: 'pi pi-exclamation-triangle',
    accept: () => store.deleteAnimal(animal)
  });
};
```

Explicacion:

- **Que es:** `confirmDelete` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** elimina o desasigna un registro.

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

### Computed: visibleAnimals

Bloque de codigo:

```js
const visibleAnimals = computed(() => {
  if (iam.currentRole === 'rancher') return store.getAnimalsByOwnerId(iam.currentUserId);
  if (iam.currentRole === 'veterinarian') return store.getAnimalsByVeterinarianId(iam.currentUserId);
  return animals.value;
});
```

Explicacion:

- **Que es:** `visibleAnimals` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: filteredAnimals

Bloque de codigo:

```js
const filteredAnimals = computed(() => {

  const term = searchTerm.value.trim().toLowerCase();
  if (!term) return visibleAnimals.value;

  const animalsFound = [];

  visibleAnimals.value.forEach(animal => {

    const herdName = store.getHerdName(animal.herdId);

    let tag = '';
    let name = '';
    let species = '';
    let breed = '';
    let gender = '';
    let status = '';
    let weight = '';
    let birthDate = '';
    let herd = '';

    if (animal.tag) tag = String(animal.tag).toLowerCase();
    if (animal.name) name = String(animal.name).toLowerCase();
    if (animal.species) species = String(animal.species).toLowerCase();
    if (animal.breed) breed = String(animal.breed).toLowerCase();
    if (animal.gender) gender = String(animal.gender).toLowerCase();
    if (animal.status) status = String(animal.status).toLowerCase();
    if (animal.weight) weight = String(animal.weight).toLowerCase();
    if (animal.birthDate) birthDate = String(animal.birthDate).toLowerCase();
    if (herdName) herd = String(herdName).toLowerCase();

    let matches = false;

    if (tag.includes(term)) matches = true;
    if (name.includes(term)) matches = true;
    if (species.includes(term)) matches = true;
    if (breed.includes(term)) matches = true;
    if (gender.includes(term)) matches = true;
    if (status.includes(term)) matches = true;
    if (weight.includes(term)) matches = true;
    if (birthDate.includes(term)) matches = true;
    if (herd.includes(term)) matches = true;

    if (matches) {
      animalsFound.push(animal);
    }
  });

  return animalsFound;
});
```

Explicacion:

- **Que es:** `filteredAnimals` es un valor calculado de Vue.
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

### Constante: searchTerm

Bloque de codigo:

```js
const searchTerm = ref('');
```

Explicacion:

- **Que es:** `searchTerm` es una constante usada en este archivo.
- **Para que sirve:** guarda un dato reactivo que puede actualizar la interfaz.

## Flujo general del archivo

1. Primero se preparan imports, variables o configuraciones iniciales.
2. En el script se definen datos reactivos, funciones y valores calculados.
3. En el template se muestran esos datos al usuario.
4. Cuando hay botones o formularios, estos llaman funciones del script para navegar, guardar o eliminar.

## Codigo completo del archivo

Este es el archivo completo para ubicar cada bloque explicado. Tiene 161 lineas.

```vue
<script setup>
import {computed, onMounted, ref, toRefs} from "vue";
import {useConfirm} from "primevue";
import {useI18n} from "vue-i18n";
import {useRouter} from "vue-router";
import useLivestockStore from "../../application/livestock.store.js";
import useIamStore from "../../../iam/application/iam.store.js";

const {t} = useI18n();

const router = useRouter();

const confirm = useConfirm();

const store = useLivestockStore();

const iam = useIamStore();
const {animals, loaded, errors} = toRefs(store);

const searchTerm = ref('');

const visibleAnimals = computed(() => {
  if (iam.currentRole === 'rancher') return store.getAnimalsByOwnerId(iam.currentUserId);
  if (iam.currentRole === 'veterinarian') return store.getAnimalsByVeterinarianId(iam.currentUserId);
  return animals.value;
});

const filteredAnimals = computed(() => {

  const term = searchTerm.value.trim().toLowerCase();
  if (!term) return visibleAnimals.value;

  const animalsFound = [];

  visibleAnimals.value.forEach(animal => {

    const herdName = store.getHerdName(animal.herdId);

    let tag = '';
    let name = '';
    let species = '';
    let breed = '';
    let gender = '';
    let status = '';
    let weight = '';
    let birthDate = '';
    let herd = '';

    if (animal.tag) tag = String(animal.tag).toLowerCase();
    if (animal.name) name = String(animal.name).toLowerCase();
    if (animal.species) species = String(animal.species).toLowerCase();
    if (animal.breed) breed = String(animal.breed).toLowerCase();
    if (animal.gender) gender = String(animal.gender).toLowerCase();
    if (animal.status) status = String(animal.status).toLowerCase();
    if (animal.weight) weight = String(animal.weight).toLowerCase();
    if (animal.birthDate) birthDate = String(animal.birthDate).toLowerCase();
    if (herdName) herd = String(herdName).toLowerCase();

    let matches = false;

    if (tag.includes(term)) matches = true;
    if (name.includes(term)) matches = true;
    if (species.includes(term)) matches = true;
    if (breed.includes(term)) matches = true;
    if (gender.includes(term)) matches = true;
    if (status.includes(term)) matches = true;
    if (weight.includes(term)) matches = true;
    if (birthDate.includes(term)) matches = true;
    if (herd.includes(term)) matches = true;

    if (matches) {
      animalsFound.push(animal);
    }
  });

  return animalsFound;
});

onMounted(() => {
  if (!store.loaded) store.fetchAnimals();
  if (!store.herds.length) store.fetchHerds();
});

const confirmDelete = (animal) => {
  confirm.require({
    message: t('animals.confirmDelete', {name: animal.name}),
    header: t('common.confirmDelete'),
    icon: 'pi pi-exclamation-triangle',
    accept: () => store.deleteAnimal(animal)
  });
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
  <div class="panel">
    <div class="panel-header">
      <div>
        <span class="section-chip">Livestock BC</span>
        <h2>{{ t('animals.title') }}</h2>
      </div>
      <pv-button :label="t('animals.new')" icon="pi pi-plus" @click="router.push({name: 'livestock-animal-new'})"/>
    </div>

    <div class="animal-searchbar">
      <span class="p-input-icon-left">
        <i class="pi pi-search"></i>
        <pv-input-text
          v-model="searchTerm"
          placeholder="Buscar por codigo, nombre, animal, raza, finca o estado"
          aria-label="Buscar animal"
        />
      </span>
      <small>{{ filteredAnimals.length }} de {{ visibleAnimals.length }} animales</small>
    </div>

    <div v-if="!loaded" class="empty-state">Cargando animales...</div>

    <div v-else class="animal-directory-grid">
      <article v-for="animal in filteredAnimals" :key="animal.id" class="animal-directory-card">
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
          <div><dt>{{ t('animals.herd') }}</dt><dd>{{ store.getHerdName(animal.herdId) }}</dd></div>
        </dl>

        <footer>
          <pv-button :label="t('common.edit')" icon="pi pi-pencil" outlined @click="router.push({name:'livestock-animal-edit', params:{id: animal.id}})"/>
          <pv-button :label="t('common.delete')" icon="pi pi-trash" severity="danger" text @click="confirmDelete(animal)"/>
        </footer>
      </article>
    </div>

    <p v-if="loaded && !filteredAnimals.length" class="empty-state">No se encontraron animales con esa busqueda.</p>
    <p v-if="errors.length" class="error-text">{{ t('common.errors') }}</p>
  </div>
</template>

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Vista de listado. Muestra registros del modulo y permite acciones como editar o eliminar.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
