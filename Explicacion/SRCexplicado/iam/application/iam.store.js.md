# Explicacion de iam/application/iam.store.js

## Ubicacion

Archivo original: `anitec-frontend/src/iam/application/iam.store.js`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Store de Pinia. Guarda datos del modulo, carga informacion desde la API y contiene funciones para consultar, agregar, actualizar o eliminar datos.

Pertenece a: IAM, encargado del acceso, sesion y datos demo de usuarios.

Capa application: guarda estado, funciones principales y comunicacion entre vistas y datos.

## Tecnologias y recursos usados

- `import {defineStore} from "pinia";`: Importa Pinia para crear stores de estado.
- `import {computed, ref} from "vue";`: Importa funciones de Vue como `ref`, `computed` u `onMounted` para manejar estado y ciclo de vida.

## Explicacion detallada de funciones, clases, constructores y constantes

### Funcion: signIn

Bloque de codigo:

```js
function signIn(credentials, router) {

        let username = '';

        if (credentials.username) {
            username = credentials.username.trim();
        }

        let user = null;

        for (let i = 0; i < demoUsers.value.length; i++) {
            const item = demoUsers.value[i];

            if (item.username === username && item.password === credentials.password) {
                user = item;
            }
        }

        if (!user) {
            errors.value = [new Error('Credenciales invalidas')];
            return false;
        }
        
        let veterinarianId = null;

        if (user.veterinarianId) {
            veterinarianId = user.veterinarianId;
        }

        const session = {
            id: user.id,
            username: user.username,
            role: user.role,
            fullName: user.fullName,
            veterinarianId: veterinarianId
        };

        currentUser.value = session;
        errors.value = [];
        localStorage.setItem(sessionKey, JSON.stringify(session));
        localStorage.setItem('token', `demo-token-${user.role}`);

        if (user.role === 'rancher') router.push({name: 'rancher-dashboard'});
        if (user.role === 'veterinarian') router.push({name: 'veterinarian-dashboard'});
        return true;
    }
```

Explicacion:

- **Que es:** `signIn` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** separa una parte de la logica para que el archivo sea mas ordenado.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Navegacion:** cambia de pantalla con `router.push`.
- **Persistencia:** guarda o lee datos del navegador con `localStorage`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: assignRancherToVeterinarian

Bloque de codigo:

```js
function assignRancherToVeterinarian(rancherId, veterinarianId = currentUserId.value) {

        let rancherIndex = -1;

        for (let i = 0; i < demoUsers.value.length; i++) {
            const user = demoUsers.value[i];

            if (user.role === 'rancher' && Number(user.id) === Number(rancherId)) {
                rancherIndex = i;
            }
        }

        let veterinarian = null;

        for (let i = 0; i < demoUsers.value.length; i++) {
            const user = demoUsers.value[i];

            if (user.role === 'veterinarian' && Number(user.id) === Number(veterinarianId)) {
                veterinarian = user;
            }
        }

        if (rancherIndex === -1) {
            return false;
        }

        if (!veterinarian) {
            return false;
        }

        demoUsers.value[rancherIndex].veterinarianId = veterinarian.id;
        saveDemoUsers(demoUsers.value);
        return true;
    }
```

Explicacion:

- **Que es:** `assignRancherToVeterinarian` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** separa una parte de la logica para que el archivo sea mas ordenado.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: unassignRancherFromVeterinarian

Bloque de codigo:

```js
function unassignRancherFromVeterinarian(rancherId, veterinarianId = currentUserId.value) {

        let rancherIndex = -1;

        for (let i = 0; i < demoUsers.value.length; i++) {
            const user = demoUsers.value[i];

            if (
                user.role === 'rancher' &&
                Number(user.id) === Number(rancherId) &&
                Number(user.veterinarianId) === Number(veterinarianId)
            ) {
                rancherIndex = i;
            }
        }

        if (rancherIndex === -1) return false;

        demoUsers.value[rancherIndex].veterinarianId = null;
        saveDemoUsers(demoUsers.value);
        return true;
    }
```

Explicacion:

- **Que es:** `unassignRancherFromVeterinarian` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** separa una parte de la logica para que el archivo sea mas ordenado.
- **Como funciona:** recorre listas paso a paso y evalua condiciones con `if`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion: signOut

Bloque de codigo:

```js
function signOut(router) {
        currentUser.value = null;
        errors.value = [];
        localStorage.removeItem(sessionKey);
        localStorage.removeItem('token');

        if (router) {
            router.push({name: 'iam-sign-in'});
        }
    }
```

Explicacion:

- **Que es:** `signOut` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** separa una parte de la logica para que el archivo sea mas ordenado.
- **Navegacion:** cambia de pantalla con `router.push`.
- **Persistencia:** guarda o lee datos del navegador con `localStorage`.

### Funcion flecha: readSession

Bloque de codigo:

```js
const readSession = () => {
    try {
        return JSON.parse(localStorage.getItem(sessionKey));
    } catch {
        return null;
    }
};
```

Explicacion:

- **Que es:** `readSession` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** separa una parte de la logica para que el archivo sea mas ordenado.
- **Persistencia:** guarda o lee datos del navegador con `localStorage`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion flecha: readDemoUsers

Bloque de codigo:

```js
const readDemoUsers = () => {
    try {
        const users = JSON.parse(localStorage.getItem(demoUsersKey));

        if (users) {
            return users;
        }

        return defaultDemoUsers;
    } catch {
        return defaultDemoUsers;
    }
};
```

Explicacion:

- **Que es:** `readDemoUsers` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** agrega un registro nuevo.
- **Persistencia:** guarda o lee datos del navegador con `localStorage`.
- **Resultado:** devuelve un valor o corta la ejecucion cuando corresponde.

### Funcion flecha: saveDemoUsers

Bloque de codigo:

```js
const saveDemoUsers = (users) => {
    localStorage.setItem(demoUsersKey, JSON.stringify(users));
};
```

Explicacion:

- **Que es:** `saveDemoUsers` es una funcion que ejecuta una accion concreta.
- **Para que sirve:** separa una parte de la logica para que el archivo sea mas ordenado.
- **Persistencia:** guarda o lee datos del navegador con `localStorage`.

### Computed: isSignedIn

Bloque de codigo:

```js
const isSignedIn = computed(() => {
        if (currentUser.value) {
            return true;
        }

        return false;
    });
```

Explicacion:

- **Que es:** `isSignedIn` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: currentUserId

Bloque de codigo:

```js
const currentUserId = computed(() => {
        if (currentUser.value) {
            return currentUser.value.id;
        }

        return 0;
    });
```

Explicacion:

- **Que es:** `currentUserId` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: currentRole

Bloque de codigo:

```js
const currentRole = computed(() => {
        if (currentUser.value) {
            return currentUser.value.role;
        }

        return null;
    });
```

Explicacion:

- **Que es:** `currentRole` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: currentFullName

Bloque de codigo:

```js
const currentFullName = computed(() => {
        if (currentUser.value) {
            return currentUser.value.fullName;
        }

        return '';
    });
```

Explicacion:

- **Que es:** `currentFullName` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Constante: sessionKey

Bloque de codigo:

```js
const sessionKey = 'anitec-session';
```

Explicacion:

- **Que es:** `sessionKey` es una constante usada en este archivo.
- **Para que sirve:** evita repetir el mismo valor.

### Constante: demoUsersKey

Bloque de codigo:

```js
const demoUsersKey = 'anitec-demo-users';
```

Explicacion:

- **Que es:** `demoUsersKey` es una constante usada en este archivo.
- **Para que sirve:** guarda una herramienta, store o router para usarlo despues.

### Constante: demoUsers

Bloque de codigo:

```js
const demoUsers = ref(readDemoUsers());
```

Explicacion:

- **Que es:** `demoUsers` es una constante usada en este archivo.
- **Para que sirve:** guarda un dato reactivo que puede actualizar la interfaz.

### Constante: currentUser

Bloque de codigo:

```js
const currentUser = ref(savedSession);
```

Explicacion:

- **Que es:** `currentUser` es una constante usada en este archivo.
- **Para que sirve:** guarda un dato reactivo que puede actualizar la interfaz.

### Constante: errors

Bloque de codigo:

```js
const errors = ref([]);
```

Explicacion:

- **Que es:** `errors` es una constante usada en este archivo.
- **Para que sirve:** guarda un dato reactivo que puede actualizar la interfaz.

## Flujo general del archivo

1. Primero se preparan imports, variables o configuraciones iniciales.
2. El store guarda el estado principal del modulo.
3. Las funciones cargan datos, buscan registros, agregan, actualizan o eliminan.
4. Las vistas usan este store para no repetir logica.

## Codigo completo del archivo

Este es el archivo completo para ubicar cada bloque explicado. Tiene 264 lineas.

```js
import {defineStore} from "pinia";
import {computed, ref} from "vue";

const defaultDemoUsers = [
    {
        id: 1,
        username: 'ganadero',
        password: 'anitec123',
        role: 'rancher',
        fullName: 'Carlos Mendoza',
        veterinarianId: 2
    },
    {
        id: 2,
        username: 'veterinaria',
        password: 'anitec123',
        role: 'veterinarian',
        fullName: 'Dra. Ana Lopez'
    },
    {
        id: 3,
        username: 'maria',
        password: 'anitec123',
        role: 'rancher',
        fullName: 'Maria Gonzales',
        veterinarianId: 2
    },
    {
        id: 4,
        username: 'jose',
        password: 'anitec123',
        role: 'rancher',
        fullName: 'Jose Quispe',
        veterinarianId: 5
    },
    {
        id: 5,
        username: 'vetpedro',
        password: 'anitec123',
        role: 'veterinarian',
        fullName: 'Dr. Pedro Ramirez'
    },
    {
        id: 6,
        username: 'rosa',
        password: 'anitec123',
        role: 'rancher',
        fullName: 'Rosa Huaman',
        veterinarianId: 7
    },
    {
        id: 7,
        username: 'vetlucia',
        password: 'anitec123',
        role: 'veterinarian',
        fullName: 'Dra. Lucia Torres'
    }
];

const sessionKey = 'anitec-session';

const demoUsersKey = 'anitec-demo-users';

const readSession = () => {
    try {
        return JSON.parse(localStorage.getItem(sessionKey));
    } catch {
        return null;
    }
};

const readDemoUsers = () => {
    try {
        const users = JSON.parse(localStorage.getItem(demoUsersKey));

        if (users) {
            return users;
        }

        return defaultDemoUsers;
    } catch {
        return defaultDemoUsers;
    }
};

const saveDemoUsers = (users) => {
    localStorage.setItem(demoUsersKey, JSON.stringify(users));
};

const useIamStore = defineStore('iam', () => {

    const savedSession = readSession();

    const demoUsers = ref(readDemoUsers());

    const currentUser = ref(savedSession);

    const errors = ref([]);

    const isSignedIn = computed(() => {
        if (currentUser.value) {
            return true;
        }

        return false;
    });

    const currentUserId = computed(() => {
        if (currentUser.value) {
            return currentUser.value.id;
        }

        return 0;
    });

    const currentRole = computed(() => {
        if (currentUser.value) {
            return currentUser.value.role;
        }

        return null;
    });

    const currentFullName = computed(() => {
        if (currentUser.value) {
            return currentUser.value.fullName;
        }

        return '';
    });

    function signIn(credentials, router) {

        let username = '';

        if (credentials.username) {
            username = credentials.username.trim();
        }

        let user = null;

        for (let i = 0; i < demoUsers.value.length; i++) {
            const item = demoUsers.value[i];

            if (item.username === username && item.password === credentials.password) {
                user = item;
            }
        }

        if (!user) {
            errors.value = [new Error('Credenciales invalidas')];
            return false;
        }
        
        let veterinarianId = null;

        if (user.veterinarianId) {
            veterinarianId = user.veterinarianId;
        }

        const session = {
            id: user.id,
            username: user.username,
            role: user.role,
            fullName: user.fullName,
            veterinarianId: veterinarianId
        };

        currentUser.value = session;
        errors.value = [];
        localStorage.setItem(sessionKey, JSON.stringify(session));
        localStorage.setItem('token', `demo-token-${user.role}`);

        if (user.role === 'rancher') router.push({name: 'rancher-dashboard'});
        if (user.role === 'veterinarian') router.push({name: 'veterinarian-dashboard'});
        return true;
    }

    function assignRancherToVeterinarian(rancherId, veterinarianId = currentUserId.value) {

        let rancherIndex = -1;

        for (let i = 0; i < demoUsers.value.length; i++) {
            const user = demoUsers.value[i];

            if (user.role === 'rancher' && Number(user.id) === Number(rancherId)) {
                rancherIndex = i;
            }
        }

        let veterinarian = null;

        for (let i = 0; i < demoUsers.value.length; i++) {
            const user = demoUsers.value[i];

            if (user.role === 'veterinarian' && Number(user.id) === Number(veterinarianId)) {
                veterinarian = user;
            }
        }

        if (rancherIndex === -1) {
            return false;
        }

        if (!veterinarian) {
            return false;
        }

        demoUsers.value[rancherIndex].veterinarianId = veterinarian.id;
        saveDemoUsers(demoUsers.value);
        return true;
    }

    function unassignRancherFromVeterinarian(rancherId, veterinarianId = currentUserId.value) {

        let rancherIndex = -1;

        for (let i = 0; i < demoUsers.value.length; i++) {
            const user = demoUsers.value[i];

            if (
                user.role === 'rancher' &&
                Number(user.id) === Number(rancherId) &&
                Number(user.veterinarianId) === Number(veterinarianId)
            ) {
                rancherIndex = i;
            }
        }

        if (rancherIndex === -1) return false;

        demoUsers.value[rancherIndex].veterinarianId = null;
        saveDemoUsers(demoUsers.value);
        return true;
    }

    function signOut(router) {
        currentUser.value = null;
        errors.value = [];
        localStorage.removeItem(sessionKey);
        localStorage.removeItem('token');

        if (router) {
            router.push({name: 'iam-sign-in'});
        }
    }

    return {
        demoUsers,
        errors,
        currentUser,
        currentUserId,
        currentRole,
        currentFullName,
        isSignedIn,
        signIn,
        signOut,
        assignRancherToVeterinarian,
        unassignRancherFromVeterinarian
    };
});

export default useIamStore;

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Store de Pinia. Guarda datos del modulo, carga informacion desde la API y contiene funciones para consultar, agregar, actualizar o eliminar datos.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
