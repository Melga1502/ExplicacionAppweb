# Explicacion de shared/presentation/components/layout.vue

## Ubicacion

Archivo original: `anitec-frontend/src/shared/presentation/components/layout.vue`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Componente Vue usado en la interfaz. Combina logica en script setup y estructura visual en template.

Pertenece a: Shared, codigo compartido por varias partes de la aplicacion.

Capa presentation/components: componente visual reutilizable.

## Tecnologias y recursos usados

- `import {computed, ref} from "vue";`: Importa funciones de Vue como `ref`, `computed` u `onMounted` para manejar estado y ciclo de vida.
- `import {useRoute} from "vue-router";`: Importa Vue Router para navegar, leer rutas o definir rutas.
- `import {useI18n} from "vue-i18n";`: Importa i18n para mostrar textos traducidos con `t(...)`.
- `import LanguageSwitcher from "./language-switcher.vue";`: Importa un componente o vista Vue.
- `import AuthenticationSection from "../../../iam/presentation/components/authentication-section.vue";`: Importa un componente o vista Vue.
- `import useIamStore from "../../../iam/application/iam.store.js";`: Importa un store para leer o modificar datos compartidos.

## Elementos de Vue usados

- `<script setup>`: contiene imports, variables reactivas, stores, computed y funciones de la pantalla.
- `<template>`: contiene la interfaz que se renderiza en el navegador.
- Usa `v-for` para repetir elementos de listas.
- Usa `v-if` para mostrar u ocultar contenido.
- Usa `v-model` para conectar campos con variables.
- Usa `@click` para ejecutar acciones de botones.

## Explicacion detallada de funciones, clases, constructores y constantes

### Funcion flecha: isActive

Bloque de codigo:

```js
const isActive = (to) => {
  if (route.path === to) {
    return true;
  }

  if (route.path.startsWith(`${to}/`)) {
    return true;
  }

  return false;
};
```

Explicacion:

- **Que es:** `isActive` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** separa una parte de la logica para que el archivo sea mas ordenado.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Computed: navItems

Bloque de codigo:

```js
const navItems = computed(() => {
  if (iamStore.currentRole === 'rancher') return rancherItems;
  if (iamStore.currentRole === 'veterinarian') return veterinarianItems;
  return [];
});
```

Explicacion:

- **Que es:** `navItems` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: activeTitle

Bloque de codigo:

```js
const activeTitle = computed(() => {
  if (route.meta.title) {
    return route.meta.title;
  }

  return 'AniTec';
});
```

Explicacion:

- **Que es:** `activeTitle` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: homePath

Bloque de codigo:

```js
const homePath = computed(() => {
  if (iamStore.currentRole === 'veterinarian') return '/veterinarian/dashboard';
  return '/rancher/dashboard';
});
```

Explicacion:

- **Que es:** `homePath` es un valor calculado de Vue.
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

### Constante: drawer

Bloque de codigo:

```js
const drawer = ref(false);
```

Explicacion:

- **Que es:** `drawer` es una constante usada en este archivo.
- **Para que sirve:** guarda un dato reactivo que puede actualizar la interfaz.

### Constante: iamStore

Bloque de codigo:

```js
const iamStore = useIamStore();
```

Explicacion:

- **Que es:** `iamStore` es una constante usada en este archivo.
- **Para que sirve:** guarda una herramienta, store o router para usarlo despues.

## Flujo general del archivo

1. Primero se preparan imports, variables o configuraciones iniciales.
2. En el script se definen datos reactivos, funciones y valores calculados.
3. En el template se muestran esos datos al usuario.
4. Cuando hay botones o formularios, estos llaman funciones del script para navegar, guardar o eliminar.

## Codigo completo del archivo

Este es el archivo completo para ubicar cada bloque explicado. Tiene 129 lineas.

```vue
<script setup>
import {computed, ref} from "vue";
import {useRoute} from "vue-router";
import {useI18n} from "vue-i18n";
import LanguageSwitcher from "./language-switcher.vue";
import AuthenticationSection from "../../../iam/presentation/components/authentication-section.vue";
import useIamStore from "../../../iam/application/iam.store.js";

const {t} = useI18n();

const route = useRoute();

const drawer = ref(false);

const iamStore = useIamStore();

const rancherItems = [
  {label: 'option.rancherDashboard', to: '/rancher/dashboard', icon: 'pi pi-warehouse'},
  {label: 'option.herds', to: '/livestock/herds', icon: 'pi pi-map-marker'},
  {label: 'option.animals', to: '/livestock/animals', icon: 'pi pi-id-card'},
  {label: 'option.health', to: '/sanitary/health-events', icon: 'pi pi-heart'},
  {label: 'option.events', to: '/events/calendar', icon: 'pi pi-calendar'},
  {label: 'option.finance', to: '/financial/records', icon: 'pi pi-wallet'},
  {label: 'option.reports', to: '/reports/dashboard', icon: 'pi pi-chart-line'}
];

const veterinarianItems = [
  {label: 'option.veterinarianDashboard', to: '/veterinarian/dashboard', icon: 'pi pi-briefcase'},
  {label: 'option.clients', to: '/veterinary/clients', icon: 'pi pi-users'},
  {label: 'option.patients', to: '/veterinary/patients', icon: 'pi pi-id-card'},
  {label: 'option.health', to: '/sanitary/health-events', icon: 'pi pi-heart'},
  {label: 'option.events', to: '/events/calendar', icon: 'pi pi-calendar'},
  {label: 'option.reports', to: '/reports/dashboard', icon: 'pi pi-chart-line'}
];

const navItems = computed(() => {
  if (iamStore.currentRole === 'rancher') return rancherItems;
  if (iamStore.currentRole === 'veterinarian') return veterinarianItems;
  return [];
});

const activeTitle = computed(() => {
  if (route.meta.title) {
    return route.meta.title;
  }

  return 'AniTec';
});

const isActive = (to) => {
  if (route.path === to) {
    return true;
  }

  if (route.path.startsWith(`${to}/`)) {
    return true;
  }

  return false;
};

const showShell = computed(() => !route.path.startsWith('/iam'));

const homePath = computed(() => {
  if (iamStore.currentRole === 'veterinarian') return '/veterinarian/dashboard';
  return '/rancher/dashboard';
});
</script>

<template>
  <pv-toast/>
  <pv-confirm-dialog/>
  <router-view v-if="!showShell"/>
  <div v-else class="app-shell">
    <aside class="sidebar">
      <router-link :to="homePath" class="brand">
        <span class="brand-mark">A</span>
        <span>
          <strong>{{ t('app.name') }}</strong>
          <small>{{ t('app.tagline') }}</small>
        </span>
      </router-link>

      <nav class="side-nav">
        <router-link
          v-for="item in navItems"
          :key="item.to"
          :to="item.to"
          :class="['nav-link', {active: isActive(item.to)}]">
          <i :class="item.icon"></i>
          <span>{{ t(item.label) }}</span>
        </router-link>
      </nav>
    </aside>

    <main class="workspace">
      <header class="topbar">
        <div>
          <p class="eyebrow">AniTec Web App</p>
          <h1>{{ activeTitle }}</h1>
        </div>
        <div class="topbar-actions">
          <language-switcher/>
          <authentication-section/>
          <pv-button icon="pi pi-bars" rounded text class="mobile-menu-button" @click="drawer = true"/>
        </div>
      </header>

      <section class="content-surface">
        <router-view/>
      </section>
    </main>

    <pv-drawer v-model:visible="drawer" header="AniTec">
      <nav class="drawer-nav">
        <router-link
          v-for="item in navItems"
          :key="item.to"
          :to="item.to"
          class="nav-link"
          @click="drawer = false">
          <i :class="item.icon"></i>
          <span>{{ t(item.label) }}</span>
        </router-link>
      </nav>
    </pv-drawer>
  </div>
</template>

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Componente Vue usado en la interfaz. Combina logica en script setup y estructura visual en template.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
