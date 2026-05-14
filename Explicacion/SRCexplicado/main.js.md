# Explicacion de main.js

## Ubicacion

Archivo original: `anitec-frontend/src/main.js`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Es el punto de entrada. Aqui se crea la aplicacion Vue, se conectan plugins como router, Pinia, PrimeVue, i18n y se monta el proyecto en el elemento HTML principal.

Pertenece a: Raiz del frontend, donde se conecta la aplicacion principal.

Archivo general de configuracion o soporte del frontend.

## Tecnologias y recursos usados

- `import { createApp } from 'vue'`: Importa funciones de Vue como `ref`, `computed` u `onMounted` para manejar estado y ciclo de vida.
- `import './style.css'`: Importa codigo necesario para este archivo.
- `import App from './app.vue'`: Importa un componente o vista Vue.
- `import PrimeVue from 'primevue/config';`: Importa codigo necesario para este archivo.
- `import Material from '@primeuix/themes/material';`: Importa codigo necesario para este archivo.
- `import 'primeflex/primeflex.css';`: Importa codigo necesario para este archivo.
- `import 'primeicons/primeicons.css';`: Importa codigo necesario para este archivo.
- `import {`: Importa codigo necesario para este archivo.
- `import Chart from "primevue/chart";`: Importa codigo necesario para este archivo.
- `import i18n from "./i18n.js";`: Importa codigo necesario para este archivo.
- `import router from "./router.js";`: Importa codigo necesario para este archivo.
- `import pinia from "./pinia.js";`: Importa codigo necesario para este archivo.

## Explicacion detallada de funciones, clases, constructores y constantes

Este archivo no tiene funciones, clases, constructores o constantes complejas detectadas. Su contenido se explica mejor revisando el codigo completo de abajo.

## Flujo general del archivo

1. Primero se preparan imports, variables o configuraciones iniciales.
2. Luego se define la configuracion, datos o estructura principal del archivo.
3. Otros archivos importan este contenido cuando lo necesitan.
4. Esto ayuda a mantener separadas las responsabilidades del frontend.

## Codigo completo del archivo

Este es el archivo completo para ubicar cada bloque explicado. Tiene 58 lineas.

```js
import { createApp } from 'vue'
import './style.css'
import App from './app.vue'
import PrimeVue from 'primevue/config';
import Material from '@primeuix/themes/material';
import 'primeflex/primeflex.css';
import 'primeicons/primeicons.css';
import {
    Button,
    Card,
    Checkbox,
    Column,
    ConfirmationService,
    ConfirmDialog, DataTable, Dialog,
    DialogService, Drawer, FileUpload, FloatLabel, IconField, InputIcon, InputNumber, InputText, Menu,
    Rating, Row, Select, SelectButton, Tag, Textarea, Toast,
    ToastService, Toolbar, Tooltip
} from "primevue";
import Chart from "primevue/chart";
import i18n from "./i18n.js";
import router from "./router.js";
import pinia from "./pinia.js";

createApp(App)
    .use(pinia)
    .use(router)
    .use(i18n)
    .use(PrimeVue, { theme: { preset: Material}, ripple: true})
    .use(ConfirmationService)
    .use(DialogService)
    .use(ToastService)
    .component('pv-button', Button)
    .component('pv-card', Card)
    .component('pv-chart', Chart)
    .component('pv-column', Column)
    .component('pv-confirm-dialog', ConfirmDialog)
    .component('pv-checkbox', Checkbox)
    .component('pv-data-table', DataTable)
    .component('pv-dialog', Dialog)
    .component('pv-drawer', Drawer)
    .component('pv-file-upload', FileUpload)
    .component('pv-float-label', FloatLabel)
    .component('pv-icon-field', IconField)
    .component('pv-input-icon', InputIcon)
    .component('pv-input-number', InputNumber)
    .component('pv-input-text', InputText)
    .component('pv-menu', Menu)
    .component('pv-rating', Rating)
    .component('pv-row', Row)
    .component('pv-select', Select)
    .component('pv-select-button', SelectButton)
    .component('pv-tag', Tag)
    .component('pv-textarea', Textarea)
    .component('pv-toast', Toast)
    .component('pv-toolbar', Toolbar)
    .directive('tooltip', Tooltip)
    .mount('#app')

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Es el punto de entrada. Aqui se crea la aplicacion Vue, se conectan plugins como router, Pinia, PrimeVue, i18n y se monta el proyecto en el elemento HTML principal.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
