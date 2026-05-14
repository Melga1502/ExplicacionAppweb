# Explicacion de livestock/presentation/livestock-routes.js

## Ubicacion

Archivo original: `anitec-frontend/src/livestock/presentation/livestock-routes.js`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Define las rutas internas de este modulo, indicando que componente se abre para cada pantalla.

Pertenece a: Livestock, encargado de animales, fincas/hatos y datos productivos.

Capa presentation: rutas o elementos visuales del modulo.

## Tecnologias y recursos usados

- Este archivo no importa otros archivos o librerias directamente.

## Explicacion detallada de funciones, clases, constructores y constantes

Este archivo no tiene funciones, clases, constructores o constantes complejas detectadas. Su contenido se explica mejor revisando el codigo completo de abajo.

## Flujo general del archivo

1. Primero se preparan imports, variables o configuraciones iniciales.
2. Luego se define la configuracion, datos o estructura principal del archivo.
3. Otros archivos importan este contenido cuando lo necesitan.
4. Esto ayuda a mantener separadas las responsabilidades del frontend.

## Codigo completo del archivo

Este es el archivo completo para ubicar cada bloque explicado. Tiene 20 lineas.

```js

const animalList = () => import('./views/animal-list.vue');

const animalForm = () => import('./views/animal-form.vue');

const herdList = () => import('./views/herd-list.vue');

const herdForm = () => import('./views/herd-form.vue');

const livestockRoutes = [
    { path: 'herds', name: 'livestock-herds', component: herdList, meta: { title: 'Fincas', roles: ['rancher'] } },
    { path: 'herds/new', name: 'livestock-herd-new', component: herdForm, meta: { title: 'Nueva finca', roles: ['rancher'] } },
    { path: 'herds/:id/edit', name: 'livestock-herd-edit', component: herdForm, meta: { title: 'Editar finca', roles: ['rancher'] } },
    { path: 'animals', name: 'livestock-animals', component: animalList, meta: { title: 'Animales', roles: ['rancher', 'veterinarian'] } },
    { path: 'animals/new', name: 'livestock-animal-new', component: animalForm, meta: { title: 'Registrar animal', roles: ['rancher'] } },
    { path: 'animals/:id/edit', name: 'livestock-animal-edit', component: animalForm, meta: { title: 'Editar animal', roles: ['rancher'] } }
];

export default livestockRoutes;

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Define las rutas internas de este modulo, indicando que componente se abre para cada pantalla.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
