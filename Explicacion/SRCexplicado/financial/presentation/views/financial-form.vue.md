# Explicacion de financial/presentation/views/financial-form.vue

## Ubicacion

Archivo original: `anitec-frontend/src/financial/presentation/views/financial-form.vue`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Vista de formulario. Permite crear o editar datos usando campos conectados con v-model.

Pertenece a: Financial, encargado de ingresos, egresos y balance economico.

Capa presentation/views: pantalla que ve el usuario.

## Tecnologias y recursos usados

- `import {computed, onMounted, ref} from "vue";`: Importa funciones de Vue como `ref`, `computed` u `onMounted` para manejar estado y ciclo de vida.
- `import {useI18n} from "vue-i18n";`: Importa i18n para mostrar textos traducidos con `t(...)`.
- `import {useRoute, useRouter} from "vue-router";`: Importa Vue Router para navegar, leer rutas o definir rutas.
- `import {FinancialRecord} from "../../domain/model/financial-record.entity.js";`: Importa una entidad para crear objetos con estructura correcta.
- `import useFinancialStore from "../../application/financial.store.js";`: Importa un store para leer o modificar datos compartidos.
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

  const record = new FinancialRecord({
    id,
    ownerId: form.value.ownerId,
    type: form.value.type,
    category: form.value.category,
    amount: form.value.amount,
    date: form.value.date,
    description: form.value.description
  });
  if (isEdit.value) await store.updateRecord(record); else await store.addRecord(record);
  router.push({name: 'financial-records'});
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
  if (isEdit.value) return t('finance.editTitle');
  return t('finance.newTitle');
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
const store = useFinancialStore();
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
const typeOptions = ['Ingreso', 'Egreso'];
```

Explicacion:

- **Que es:** `typeOptions` es una constante usada en este archivo.
- **Para que sirve:** guarda una lista de opciones, colores, rutas o datos reutilizables.

### Constante: categoryOptions

Bloque de codigo:

```js
const categoryOptions = ['Venta de leche', 'Venta de ganado', 'Alimento', 'Veterinaria', 'Transporte', 'Otros'];
```

Explicacion:

- **Que es:** `categoryOptions` es una constante usada en este archivo.
- **Para que sirve:** guarda una lista de opciones, colores, rutas o datos reutilizables.

### Constante: form

Bloque de codigo:

```js
const form = ref({ownerId: iam.currentUserId, type: 'Ingreso', category: '', amount: 0, date: '', description: ''});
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

Este es el archivo completo para ubicar cada bloque explicado. Tiene 96 lineas.

```vue
<script setup>
import {computed, onMounted, ref} from "vue";
import {useI18n} from "vue-i18n";
import {useRoute, useRouter} from "vue-router";
import {FinancialRecord} from "../../domain/model/financial-record.entity.js";
import useFinancialStore from "../../application/financial.store.js";
import useIamStore from "../../../iam/application/iam.store.js";

const {t} = useI18n();

const route = useRoute();

const router = useRouter();

const store = useFinancialStore();

const iam = useIamStore();

const isEdit = computed(() => {
  if (route.params.id) {
    return true;
  }

  return false;
});

const typeOptions = ['Ingreso', 'Egreso'];

const categoryOptions = ['Venta de leche', 'Venta de ganado', 'Alimento', 'Veterinaria', 'Transporte', 'Otros'];

const form = ref({ownerId: iam.currentUserId, type: 'Ingreso', category: '', amount: 0, date: '', description: ''});

onMounted(async () => {
  if (!store.loaded) await store.fetchRecords();
  if (isEdit.value) {

    const record = store.getRecordById(route.params.id);
    if (record) {
      form.value.ownerId = record.ownerId;
      form.value.type = record.type;
      form.value.category = record.category;
      form.value.amount = record.amount;
      form.value.date = record.date;
      form.value.description = record.description;
    } else {
      router.push({name: 'financial-records'});
    }
  }
});

const save = async () => {

  let id = null;
  if (isEdit.value) id = route.params.id;

  const record = new FinancialRecord({
    id,
    ownerId: form.value.ownerId,
    type: form.value.type,
    category: form.value.category,
    amount: form.value.amount,
    date: form.value.date,
    description: form.value.description
  });
  if (isEdit.value) await store.updateRecord(record); else await store.addRecord(record);
  router.push({name: 'financial-records'});
};

const formTitle = computed(() => {
  if (isEdit.value) return t('finance.editTitle');
  return t('finance.newTitle');
});
</script>

<template>
  <form class="panel form-grid friendly-form" @submit.prevent="save">
    <div class="form-hero full">
      <i class="pi pi-wallet"></i>
      <div>
        <span class="section-chip">Financial BC</span>
        <h2>{{ formTitle }}</h2>
        <p>Registra ingresos o egresos para mantener el balance de la produccion actualizado.</p>
      </div>
    </div>
    <label>{{ t('finance.type') }}<pv-select v-model="form.type" :options="typeOptions"/></label>
    <label>{{ t('finance.category') }}<pv-select v-model="form.category" :options="categoryOptions" editable required/></label>
    <label>{{ t('finance.amount') }}<pv-input-number v-model="form.amount" :min="0" mode="currency" currency="PEN" locale="es-PE"/></label>
    <label>{{ t('finance.date') }}<pv-input-text v-model="form.date" type="date" required/></label>
    <label class="full">{{ t('finance.description') }}<pv-textarea v-model="form.description" rows="4" placeholder="Detalle del movimiento, comprobante o motivo"/></label>
    <div class="form-actions friendly-actions full">
      <pv-button :label="t('common.save')" icon="pi pi-save" type="submit"/>
      <pv-button :label="t('common.cancel')" severity="secondary" outlined @click="router.push({name:'financial-records'})"/>
    </div>
  </form>
</template>

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Vista de formulario. Permite crear o editar datos usando campos conectados con v-model.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
