# Explicacion de shared/presentation/views/page-not-found.vue

## Ubicacion

Archivo original: `anitec-frontend/src/shared/presentation/views/page-not-found.vue`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Componente Vue usado en la interfaz. Combina logica en script setup y estructura visual en template.

Pertenece a: Shared, codigo compartido por varias partes de la aplicacion.

Capa presentation/views: pantalla que ve el usuario.

## Tecnologias y recursos usados

- `import {useRouter} from "vue-router";`: Importa Vue Router para navegar, leer rutas o definir rutas.
- `import {useI18n} from "vue-i18n";`: Importa i18n para mostrar textos traducidos con `t(...)`.

## Elementos de Vue usados

- `<script setup>`: contiene imports, variables reactivas, stores, computed y funciones de la pantalla.
- `<template>`: contiene la interfaz que se renderiza en el navegador.

## Explicacion detallada de funciones, clases, constructores y constantes

### Constante: router

Bloque de codigo:

```js
const router = useRouter();
```

Explicacion:

- **Que es:** `router` es una constante usada en este archivo.
- **Para que sirve:** guarda una herramienta, store o router para usarlo despues.

## Flujo general del archivo

1. Primero se preparan imports, variables o configuraciones iniciales.
2. En el script se definen datos reactivos, funciones y valores calculados.
3. En el template se muestran esos datos al usuario.
4. Cuando hay botones o formularios, estos llaman funciones del script para navegar, guardar o eliminar.

## Codigo completo del archivo

Este es el archivo completo para ubicar cada bloque explicado. Tiene 21 lineas.

```vue
<script setup>
import {useRouter} from "vue-router";
import {useI18n} from "vue-i18n";

const router = useRouter();

const unavailableRoute = router.currentRoute.value.fullPath;
const { t } = useI18n();
</script>

<template>
  <div class="align-content-start justify-content-start m-4">
    <h1>{{ t('page-not-found.title')}}</h1>
    <p>{{ t('page-not-found.content', { 'unavailable-route': unavailableRoute })}}</p>
    <router-link to="/home">{{ t('page-not-found.go-home') }}</router-link>
  </div>
</template>

<style scoped>

</style>
```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Componente Vue usado en la interfaz. Combina logica en script setup y estructura visual en template.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
