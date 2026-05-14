# Explicacion de livestock/presentation/views/herd-list.vue

## Ubicacion

Archivo original: `anitec-frontend/src/livestock/presentation/views/herd-list.vue`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Vista de listado. Muestra registros del modulo y permite acciones como editar o eliminar.

Pertenece a: Livestock, encargado de animales, fincas/hatos y datos productivos.

Capa presentation/views: pantalla que ve el usuario.

## Tecnologias y recursos usados

- `import {computed, onMounted, toRefs} from "vue";`: Importa funciones de Vue como `ref`, `computed` u `onMounted` para manejar estado y ciclo de vida.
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
- Usa `@click` para ejecutar acciones de botones.

## Explicacion detallada de funciones, clases, constructores y constantes

### Funcion flecha: confirmDelete

Bloque de codigo:

```js
const confirmDelete = (herd) => {
  confirm.require({
    message: t('herds.confirmDelete', {name: herd.name}),
    header: t('common.confirmDelete'),
    icon: 'pi pi-exclamation-triangle',
    accept: () => store.deleteHerd(herd)
  });
};
```

Explicacion:

- **Que es:** `confirmDelete` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** elimina o desasigna un registro.

### Computed: userHerds

Bloque de codigo:

```js
const userHerds = computed(() => {
  if (iam.currentRole === 'rancher') {
    return store.getHerdsByOwnerId(iam.currentUserId);
  }

  return herds.value;
});
```

Explicacion:

- **Que es:** `userHerds` es un valor calculado de Vue.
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

## Flujo general del archivo

1. Primero se preparan imports, variables o configuraciones iniciales.
2. En el script se definen datos reactivos, funciones y valores calculados.
3. En el template se muestran esos datos al usuario.
4. Cuando hay botones o formularios, estos llaman funciones del script para navegar, guardar o eliminar.

## Codigo completo del archivo

Este es el archivo completo para ubicar cada bloque explicado. Tiene 82 lineas.

```vue
<script setup>
import {computed, onMounted, toRefs} from "vue";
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
const {herds, errors} = toRefs(store);

const userHerds = computed(() => {
  if (iam.currentRole === 'rancher') {
    return store.getHerdsByOwnerId(iam.currentUserId);
  }

  return herds.value;
});

onMounted(() => {
  if (!store.herds.length) store.fetchHerds();
  if (!store.loaded) store.fetchAnimals();
});

const confirmDelete = (herd) => {
  confirm.require({
    message: t('herds.confirmDelete', {name: herd.name}),
    header: t('common.confirmDelete'),
    icon: 'pi pi-exclamation-triangle',
    accept: () => store.deleteHerd(herd)
  });
};
</script>

<template>
  <section class="panel">
    <div class="panel-header">
      <div>
        <span class="section-chip">Livestock BC</span>
        <h2>{{ t('herds.title') }}</h2>
        <p>{{ t('herds.subtitle') }}</p>
      </div>
      <pv-button :label="t('herds.new')" icon="pi pi-plus" @click="router.push({name: 'livestock-herd-new'})"/>
    </div>

    <div class="record-card-grid">
      <article v-for="herd in userHerds" :key="herd.id" class="record-card">
        <header>
          <div>
            <span>{{ herd.mainType }}</span>
            <h3>{{ herd.name }}</h3>
          </div>
          <strong>{{ store.getAnimalCountByHerd(herd.id) }} animales</strong>
        </header>

        <dl>
          <div><dt>{{ t('herds.location') }}</dt><dd>{{ herd.location }}</dd></div>
          <div><dt>{{ t('herds.mainType') }}</dt><dd>{{ herd.mainType }}</dd></div>
          <div><dt>{{ t('herds.owner') }}</dt><dd>{{ herd.owner }}</dd></div>
          <div><dt>{{ t('herds.animalCount') }}</dt><dd>{{ store.getAnimalCountByHerd(herd.id) }}</dd></div>
        </dl>

        <footer>
          <pv-button :label="t('common.edit')" icon="pi pi-pencil" outlined @click="router.push({name:'livestock-herd-edit', params:{id: herd.id}})"/>
          <pv-button :label="t('common.delete')" icon="pi pi-trash" severity="danger" text @click="confirmDelete(herd)"/>
        </footer>
      </article>
    </div>

    <p v-if="!userHerds.length" class="empty-state">No hay fincas registradas.</p>
    <p v-if="errors.length" class="error-text">{{ t('common.errors') }}</p>
  </section>
</template>

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Vista de listado. Muestra registros del modulo y permite acciones como editar o eliminar.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
