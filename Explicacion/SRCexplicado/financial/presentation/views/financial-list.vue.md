# Explicacion de financial/presentation/views/financial-list.vue

## Ubicacion

Archivo original: `anitec-frontend/src/financial/presentation/views/financial-list.vue`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Vista de listado. Muestra registros del modulo y permite acciones como editar o eliminar.

Pertenece a: Financial, encargado de ingresos, egresos y balance economico.

Capa presentation/views: pantalla que ve el usuario.

## Tecnologias y recursos usados

- `import {onMounted, toRefs} from "vue";`: Importa funciones de Vue como `ref`, `computed` u `onMounted` para manejar estado y ciclo de vida.
- `import {useConfirm} from "primevue";`: Importa codigo necesario para este archivo.
- `import {useI18n} from "vue-i18n";`: Importa i18n para mostrar textos traducidos con `t(...)`.
- `import {useRouter} from "vue-router";`: Importa Vue Router para navegar, leer rutas o definir rutas.
- `import useFinancialStore from "../../application/financial.store.js";`: Importa un store para leer o modificar datos compartidos.

## Elementos de Vue usados

- `<script setup>`: contiene imports, variables reactivas, stores, computed y funciones de la pantalla.
- `<template>`: contiene la interfaz que se renderiza en el navegador.
- Usa `v-if` para mostrar u ocultar contenido.
- Usa `@click` para ejecutar acciones de botones.

## Explicacion detallada de funciones, clases, constructores y constantes

### Funcion flecha: severityFor

Bloque de codigo:

```js
const severityFor = (type) => {
  if (type === 'Ingreso') return 'success';
  return 'danger';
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
const store = useFinancialStore();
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

Este es el archivo completo para ubicar cada bloque explicado. Tiene 59 lineas.

```vue
<script setup>
import {onMounted, toRefs} from "vue";
import {useConfirm} from "primevue";
import {useI18n} from "vue-i18n";
import {useRouter} from "vue-router";
import useFinancialStore from "../../application/financial.store.js";

const {t} = useI18n();

const router = useRouter();

const confirm = useConfirm();

const store = useFinancialStore();
const {records, loaded, errors} = toRefs(store);

onMounted(() => { if (!store.loaded) store.fetchRecords(); });

const severityFor = (type) => {
  if (type === 'Ingreso') return 'success';
  return 'danger';
};

const confirmDelete = (record) => confirm.require({
  message: t('finance.confirmDelete'),
  header: t('common.confirmDelete'),
  icon: 'pi pi-exclamation-triangle',
  accept: () => store.deleteRecord(record)
});
</script>

<template>
  <div class="panel">
    <div class="panel-header">
      <div><span class="section-chip">Financial BC</span><h2>{{ t('finance.title') }}</h2></div>
      <pv-button :label="t('finance.new')" icon="pi pi-plus" @click="router.push({name:'financial-record-new'})"/>
    </div>
    <section class="metric-grid compact">
      <article class="metric-card"><span>Ingresos</span><strong>S/ {{ store.incomeTotal }}</strong></article>
      <article class="metric-card"><span>Egresos</span><strong>S/ {{ store.expenseTotal }}</strong></article>
      <article class="metric-card"><span>Balance</span><strong>S/ {{ store.balance }}</strong></article>
    </section>
    <pv-data-table :value="records" :loading="!loaded" paginator :rows="8" striped-rows>
      <pv-column field="type" :header="t('finance.type')"><template #body="slotProps"><pv-tag :value="slotProps.data.type" :severity="severityFor(slotProps.data.type)"/></template></pv-column>
      <pv-column field="category" :header="t('finance.category')" sortable/>
      <pv-column field="amount" :header="t('finance.amount')" sortable><template #body="slotProps">S/ {{ slotProps.data.amount }}</template></pv-column>
      <pv-column field="date" :header="t('finance.date')" sortable/>
      <pv-column field="description" :header="t('finance.description')"/>
      <pv-column :header="t('common.actions')">
        <template #body="slotProps">
          <pv-button icon="pi pi-pencil" rounded text @click="router.push({name:'financial-record-edit', params:{id: slotProps.data.id}})"/>
          <pv-button icon="pi pi-trash" rounded text severity="danger" @click="confirmDelete(slotProps.data)"/>
        </template>
      </pv-column>
    </pv-data-table>
    <p v-if="errors.length" class="error-text">{{ t('common.errors') }}</p>
  </div>
</template>

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Vista de listado. Muestra registros del modulo y permite acciones como editar o eliminar.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
