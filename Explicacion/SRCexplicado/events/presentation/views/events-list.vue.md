# Explicacion de events/presentation/views/events-list.vue

## Ubicacion

Archivo original: `anitec-frontend/src/events/presentation/views/events-list.vue`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Vista de listado. Muestra registros del modulo y permite acciones como editar o eliminar.

Pertenece a: Events, encargado del calendario y actividades programadas.

Capa presentation/views: pantalla que ve el usuario.

## Tecnologias y recursos usados

- `import {onMounted, toRefs} from "vue";`: Importa funciones de Vue como `ref`, `computed` u `onMounted` para manejar estado y ciclo de vida.
- `import {useConfirm} from "primevue";`: Importa codigo necesario para este archivo.
- `import {useI18n} from "vue-i18n";`: Importa i18n para mostrar textos traducidos con `t(...)`.
- `import {useRouter} from "vue-router";`: Importa Vue Router para navegar, leer rutas o definir rutas.
- `import useEventsStore from "../../application/events.store.js";`: Importa un store para leer o modificar datos compartidos.

## Elementos de Vue usados

- `<script setup>`: contiene imports, variables reactivas, stores, computed y funciones de la pantalla.
- `<template>`: contiene la interfaz que se renderiza en el navegador.
- Usa `v-for` para repetir elementos de listas.
- Usa `v-if` para mostrar u ocultar contenido.
- Usa `@click` para ejecutar acciones de botones.

## Explicacion detallada de funciones, clases, constructores y constantes

### Funcion flecha: severityFor

Bloque de codigo:

```js
const severityFor = (priority) => {
  if (priority === 'Alta') return 'danger';
  if (priority === 'Media') return 'warn';
  return 'info';
};
```

Explicacion:

- **Que es:** `severityFor` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** decide la severidad o color visual de una etiqueta.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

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
const store = useEventsStore();
```

Explicacion:

- **Que es:** `store` es una constante usada en este archivo.
- **Para que sirve:** guarda una herramienta, store o router para usarlo despues.

## Flujo general del archivo

1. Primero se preparan imports, variables o configuraciones iniciales.
2. En el script se definen datos reactivos, funciones y valores calculados.
3. En el template se muestran esos datos al usuario.
4. Cuando hay botones o formularios, estos llaman funciones del script para navegar, guardar o eliminar.

## Codigo completo del archivo

Este es el archivo completo para ubicar cada bloque explicado. Tiene 57 lineas.

```vue
<script setup>
import {onMounted, toRefs} from "vue";
import {useConfirm} from "primevue";
import {useI18n} from "vue-i18n";
import {useRouter} from "vue-router";
import useEventsStore from "../../application/events.store.js";

const {t} = useI18n();

const router = useRouter();

const confirm = useConfirm();

const store = useEventsStore();
const {events, loaded, errors} = toRefs(store);

onMounted(() => { if (!store.loaded) store.fetchEvents(); });

const severityFor = (priority) => {
  if (priority === 'Alta') return 'danger';
  if (priority === 'Media') return 'warn';
  return 'info';
};

const confirmDelete = (event) => confirm.require({
  message: t('events.confirmDelete', {title: event.title}),
  header: t('common.confirmDelete'),
  icon: 'pi pi-exclamation-triangle',
  accept: () => store.deleteEvent(event)
});
</script>

<template>
  <div class="panel">
    <div class="panel-header">
      <div><span class="section-chip">Events BC</span><h2>{{ t('events.title') }}</h2></div>
      <pv-button :label="t('events.new')" icon="pi pi-plus" @click="router.push({name:'event-new'})"/>
    </div>
    <div class="timeline-list">
      <article v-for="event in events" :key="event.id" class="timeline-item">
        <time>{{ event.date }}</time>
        <div>
          <strong>{{ event.title }}</strong>
          <span>{{ event.type }} - {{ event.status }}</span>
        </div>
        <pv-tag :value="event.priority" :severity="severityFor(event.priority)"/>
        <div class="row-actions">
          <pv-button icon="pi pi-pencil" rounded text @click="router.push({name:'event-edit', params:{id:event.id}})"/>
          <pv-button icon="pi pi-trash" rounded text severity="danger" @click="confirmDelete(event)"/>
        </div>
      </article>
    </div>
    <p v-if="!events.length && loaded" class="empty-state">No hay eventos programados.</p>
    <p v-if="errors.length" class="error-text">{{ t('common.errors') }}</p>
  </div>
</template>

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Vista de listado. Muestra registros del modulo y permite acciones como editar o eliminar.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
