# Explicacion de router.js

## Ubicacion

Archivo original: `anitec-frontend/src/router.js`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Define las rutas principales de la aplicacion y valida si el usuario puede entrar segun su sesion y rol.

Pertenece a: Raiz del frontend, donde se conecta la aplicacion principal.

Archivo general de configuracion o soporte del frontend.

## Tecnologias y recursos usados

- `import {createRouter, createWebHistory} from "vue-router";`: Importa Vue Router para navegar, leer rutas o definir rutas.
- `import Home from "./shared/presentation/views/home.vue";`: Importa un componente o vista Vue.
- `import livestockRoutes from "./livestock/presentation/livestock-routes.js";`: Importa codigo necesario para este archivo.
- `import sanitaryRoutes from "./sanitary/presentation/sanitary-routes.js";`: Importa codigo necesario para este archivo.
- `import financialRoutes from "./financial/presentation/financial-routes.js";`: Importa codigo necesario para este archivo.
- `import eventsRoutes from "./events/presentation/events-routes.js";`: Importa codigo necesario para este archivo.
- `import reportsRoutes from "./reports/presentation/reports-routes.js";`: Importa codigo necesario para este archivo.
- `import iamRoutes from "./iam/presentation/iam-routes.js";`: Importa codigo necesario para este archivo.
- `import useIamStore from "./iam/application/iam.store.js";`: Importa un store para leer o modificar datos compartidos.

## Explicacion detallada de funciones, clases, constructores y constantes

### Funcion flecha: dashboardByRole

Bloque de codigo:

```js
const dashboardByRole = (role) => {
    if (role === 'rancher') return 'rancher-dashboard';
    return 'veterinarian-dashboard';
};
```

Explicacion:

- **Que es:** `dashboardByRole` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** separa una parte de la logica para que el archivo sea mas ordenado.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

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
2. Luego se define la configuracion, datos o estructura principal del archivo.
3. Otros archivos importan este contenido cuando lo necesitan.
4. Esto ayuda a mantener separadas las responsabilidades del frontend.

## Codigo completo del archivo

Este es el archivo completo para ubicar cada bloque explicado. Tiene 84 lineas.

```js
import {createRouter, createWebHistory} from "vue-router";
import Home from "./shared/presentation/views/home.vue";
import livestockRoutes from "./livestock/presentation/livestock-routes.js";
import sanitaryRoutes from "./sanitary/presentation/sanitary-routes.js";
import financialRoutes from "./financial/presentation/financial-routes.js";
import eventsRoutes from "./events/presentation/events-routes.js";
import reportsRoutes from "./reports/presentation/reports-routes.js";
import iamRoutes from "./iam/presentation/iam-routes.js";
import useIamStore from "./iam/application/iam.store.js";

const about = () => import('./shared/presentation/views/about.vue');

const rancherDashboard = () => import('./shared/presentation/views/rancher-dashboard.vue');

const veterinarianDashboard = () => import('./shared/presentation/views/veterinarian-dashboard.vue');

const veterinaryClients = () => import('./shared/presentation/views/veterinary-clients.vue');

const veterinaryAddClient = () => import('./shared/presentation/views/veterinary-add-client.vue');

const veterinaryPatients = () => import('./shared/presentation/views/veterinary-patients.vue');

const animalClinicalHistory = () => import('./shared/presentation/views/animal-clinical-history.vue');

const pageNotFound = () => import('./shared/presentation/views/page-not-found.vue');

const routes = [
    { path: '/iam', name: 'iam', children: iamRoutes, meta: { public: true } },
    { path: '/home', name: 'home', component: Home, meta: { title: 'Inicio' } },
    { path: '/rancher/dashboard', name: 'rancher-dashboard', component: rancherDashboard, meta: { title: 'Dashboard Ganadero', roles: ['rancher'] } },
    { path: '/veterinarian/dashboard', name: 'veterinarian-dashboard', component: veterinarianDashboard, meta: { title: 'Dashboard Veterinario', roles: ['veterinarian'] } },
    { path: '/veterinary/clients', name: 'veterinary-clients', component: veterinaryClients, meta: { title: 'Clientes asignados', roles: ['veterinarian'] } },
    { path: '/veterinary/add-client', name: 'veterinary-add-client', component: veterinaryAddClient, meta: { title: 'Agregar cliente', roles: ['veterinarian'] } },
    { path: '/veterinary/patients', name: 'veterinary-patients', component: veterinaryPatients, meta: { title: 'Pacientes por ganadero', roles: ['veterinarian'] } },
    { path: '/veterinary/animals/:id/clinical-history', name: 'animal-clinical-history', component: animalClinicalHistory, meta: { title: 'Historial clinico', roles: ['veterinarian'] } },
    { path: '/livestock', name: 'livestock', children: livestockRoutes, meta: { roles: ['rancher', 'veterinarian'] } },
    { path: '/sanitary', name: 'sanitary', children: sanitaryRoutes, meta: { roles: ['rancher', 'veterinarian'] } },
    { path: '/financial', name: 'financial', children: financialRoutes, meta: { roles: ['rancher'] } },
    { path: '/events', name: 'events', children: eventsRoutes, meta: { roles: ['rancher', 'veterinarian'] } },
    { path: '/reports', name: 'reports', children: reportsRoutes, meta: { roles: ['rancher', 'veterinarian'] } },
    { path: '/about', name: 'about', component: about, meta: { title: 'Acerca de' } },
    { path: '/', redirect: '/iam/sign-in' },
    { path: '/:pathMatch(.*)*', name: 'not-found', component: pageNotFound, meta: { title: 'Pagina no encontrada', public: true } }
];

const router = createRouter({
    history: createWebHistory(import.meta.env.BASE_URL),
    routes
});

const dashboardByRole = (role) => {
    if (role === 'rancher') return 'rancher-dashboard';
    return 'veterinarian-dashboard';
};

router.beforeEach((to, from, next) => {
    const iamStore = useIamStore();
    const isPublic = to.meta.public;
    const allowedRoles = to.meta.roles;

    if (to.name === 'iam-sign-in' && iamStore.isSignedIn) {
        return next({name: dashboardByRole(iamStore.currentRole)});
    }

    if (!isPublic && !iamStore.isSignedIn) {
        return next({name: 'iam-sign-in'});
    }

    if (allowedRoles && !allowedRoles.includes(iamStore.currentRole)) {
        return next({name: dashboardByRole(iamStore.currentRole)});
    }

    let pageTitle = 'Web App';

    if (to.meta['title']) {
        pageTitle = to.meta['title'];
    }

    document.title = `AniTec - ${pageTitle}`;
    return next();
});

export default router;

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Define las rutas principales de la aplicacion y valida si el usuario puede entrar segun su sesion y rol.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
