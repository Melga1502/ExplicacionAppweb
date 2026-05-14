# Explicacion de iam/presentation/views/sign-in-form.vue

## Ubicacion

Archivo original: `anitec-frontend/src/iam/presentation/views/sign-in-form.vue`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Vista de formulario. Permite crear o editar datos usando campos conectados con v-model.

Pertenece a: IAM, encargado del acceso, sesion y datos demo de usuarios.

Capa presentation/views: pantalla que ve el usuario.

## Tecnologias y recursos usados

- `import {reactive} from "vue";`: Importa funciones de Vue como `ref`, `computed` u `onMounted` para manejar estado y ciclo de vida.
- `import {useRouter} from "vue-router";`: Importa Vue Router para navegar, leer rutas o definir rutas.
- `import useIamStore from "../../application/iam.store.js";`: Importa un store para leer o modificar datos compartidos.

## Elementos de Vue usados

- `<script setup>`: contiene imports, variables reactivas, stores, computed y funciones de la pantalla.
- `<template>`: contiene la interfaz que se renderiza en el navegador.
- Usa `v-if` para mostrar u ocultar contenido.
- Usa `v-model` para conectar campos con variables.
- Usa `@click` para ejecutar acciones de botones.
- Usa `@submit.prevent` para guardar formularios sin recargar.

## Explicacion detallada de funciones, clases, constructores y constantes

### Funcion flecha: fillDemoUser

Bloque de codigo:

```js
const fillDemoUser = (username) => {
  form.username = username;
  form.password = 'anitec123';
};
```

Explicacion:

- **Que es:** `fillDemoUser` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** separa una parte de la logica para que el archivo sea mas ordenado.

### Funcion flecha: performSignIn

Bloque de codigo:

```js
const performSignIn = () => {
  store.signIn(form, router);
};
```

Explicacion:

- **Que es:** `performSignIn` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** separa una parte de la logica para que el archivo sea mas ordenado.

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
const store = useIamStore();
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

Este es el archivo completo para ubicar cada bloque explicado. Tiene 95 lineas.

```vue
<script setup>
import {reactive} from "vue";
import {useRouter} from "vue-router";
import useIamStore from "../../application/iam.store.js";

const router = useRouter();

const store = useIamStore();

const form = reactive({
  username: '',
  password: ''
});

const fillDemoUser = (username) => {
  form.username = username;
  form.password = 'anitec123';
};

const performSignIn = () => {
  store.signIn(form, router);
};
</script>

<template>
  <main class="login-page">
    <section class="login-hero">
      <div>
        <span class="section-chip">AniTec Web App</span>
        <h1>Gestion ganadera inteligente</h1>
        <p>Ingresa como ganadero o veterinario para ver una experiencia adaptada a tus responsabilidades.</p>
      </div>
    </section>

    <section class="login-card">
      <div>
        <span class="section-chip">Acceso</span>
        <h2>Iniciar sesion</h2>
        <p>Usuarios de prueba:</p>
      </div>

      <div class="demo-users">
        <button type="button" @click="fillDemoUser('ganadero')">
          <strong>Carlos Mendoza</strong>
          <span>usuario: ganadero</span>
          <small>clave: anitec123</small>
        </button>
        <button type="button" @click="fillDemoUser('maria')">
          <strong>Maria Gonzales</strong>
          <span>usuario: maria</span>
          <small>clave: anitec123</small>
        </button>
        <button type="button" @click="fillDemoUser('jose')">
          <strong>Jose Quispe</strong>
          <span>usuario: jose</span>
          <small>clave: anitec123</small>
        </button>
        <button type="button" @click="fillDemoUser('rosa')">
          <strong>Rosa Huaman</strong>
          <span>usuario: rosa</span>
          <small>clave: anitec123</small>
        </button>
        <button type="button" @click="fillDemoUser('veterinaria')">
          <strong>Dra. Ana Lopez</strong>
          <span>usuario: veterinaria</span>
          <small>clave: anitec123</small>
        </button>
        <button type="button" @click="fillDemoUser('vetpedro')">
          <strong>Dr. Pedro Ramirez</strong>
          <span>usuario: vetpedro</span>
          <small>clave: anitec123</small>
        </button>
        <button type="button" @click="fillDemoUser('vetlucia')">
          <strong>Dra. Lucia Torres</strong>
          <span>usuario: vetlucia</span>
          <small>clave: anitec123</small>
        </button>
      </div>

      <form class="login-form" @submit.prevent="performSignIn">
        <label>
          Usuario
          <pv-input-text v-model="form.username" autocomplete="username" required/>
        </label>
        <label>
          Contrasena
          <pv-input-text v-model="form.password" autocomplete="current-password" type="password" required/>
        </label>
        <p v-if="store.errors.length" class="error-text">{{ store.errors[0].message }}</p>
        <pv-button label="Entrar a AniTec" icon="pi pi-sign-in" type="submit"/>
      </form>
    </section>
  </main>
</template>

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Vista de formulario. Permite crear o editar datos usando campos conectados con v-model.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
