# Explicacion de reports/presentation/views/reports-dashboard.vue

## Ubicacion

Archivo original: `anitec-frontend/src/reports/presentation/views/reports-dashboard.vue`

Archivo explicado generado para la carpeta `Explicacion/SRCexplicado`.

## Para que sirve

Vista tipo dashboard. Resume informacion importante en metricas, tarjetas y tablas/graficas.

Pertenece a: Reports, encargado de graficas, metricas y resumenes.

Capa presentation/views: pantalla que ve el usuario.

## Tecnologias y recursos usados

- `import {computed, onMounted} from "vue";`: Importa funciones de Vue como `ref`, `computed` u `onMounted` para manejar estado y ciclo de vida.
- `import {useI18n} from "vue-i18n";`: Importa i18n para mostrar textos traducidos con `t(...)`.
- `import useSanitaryStore from "../../../sanitary/application/sanitary.store.js";`: Importa un store para leer o modificar datos compartidos.
- `import useLivestockStore from "../../../livestock/application/livestock.store.js";`: Importa un store para leer o modificar datos compartidos.
- `import useIamStore from "../../../iam/application/iam.store.js";`: Importa un store para leer o modificar datos compartidos.

## Elementos de Vue usados

- `<script setup>`: contiene imports, variables reactivas, stores, computed y funciones de la pantalla.
- `<template>`: contiene la interfaz que se renderiza en el navegador.
- Usa `v-for` para repetir elementos de listas.
- Usa `v-if` para mostrar u ocultar contenido.

## Explicacion detallada de funciones, clases, constructores y constantes

### Computed: rancherHerds

Bloque de codigo:

```js
const rancherHerds = computed(() => {
  return livestock.getHerdsByOwnerId(iam.currentUserId);
});
```

Explicacion:

- **Que es:** `rancherHerds` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: veterinarianHerds

Bloque de codigo:

```js
const veterinarianHerds = computed(() => {
  return livestock.getHerdsByVeterinarianId(iam.currentUserId);
});
```

Explicacion:

- **Que es:** `veterinarianHerds` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: visibleHerds

Bloque de codigo:

```js
const visibleHerds = computed(() => {
  if (iam.currentRole === 'rancher') return rancherHerds.value;
  if (iam.currentRole === 'veterinarian') return veterinarianHerds.value;
  return [];
});
```

Explicacion:

- **Que es:** `visibleHerds` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: rancherAnimals

Bloque de codigo:

```js
const rancherAnimals = computed(() => {
  return livestock.getAnimalsByOwnerId(iam.currentUserId);
});
```

Explicacion:

- **Que es:** `rancherAnimals` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: veterinarianAnimals

Bloque de codigo:

```js
const veterinarianAnimals = computed(() => {
  return livestock.getAnimalsByVeterinarianId(iam.currentUserId);
});
```

Explicacion:

- **Que es:** `veterinarianAnimals` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: visibleAnimals

Bloque de codigo:

```js
const visibleAnimals = computed(() => {
  if (iam.currentRole === 'rancher') return rancherAnimals.value;
  if (iam.currentRole === 'veterinarian') return veterinarianAnimals.value;
  return [];
});
```

Explicacion:

- **Que es:** `visibleAnimals` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: visibleAnimalIds

Bloque de codigo:

```js
const visibleAnimalIds = computed(() => {
  const ids = [];

  visibleAnimals.value.forEach(animal => {
    ids.push(Number(animal.id));
  });

  return ids;
});
```

Explicacion:

- **Que es:** `visibleAnimalIds` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Como funciona:** arma un arreglo y agrega datos que cumplen una condicion.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: visibleHealthEvents

Bloque de codigo:

```js
const visibleHealthEvents = computed(() => {
  const healthEvents = [];

  sanitary.healthEvents.forEach(event => {
    if (visibleAnimalIds.value.includes(Number(event.animalId))) {
      healthEvents.push(event);
    }
  });

  return healthEvents;
});
```

Explicacion:

- **Que es:** `visibleHealthEvents` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Como funciona:** arma un arreglo y agrega datos que cumplen una condicion.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: pendingHealthEvents

Bloque de codigo:

```js
const pendingHealthEvents = computed(() => {
  const healthEvents = [];

  visibleHealthEvents.value.forEach(event => {
    if (event.nextDueDate) {
      healthEvents.push(event);
    }
  });

  return healthEvents;
});
```

Explicacion:

- **Que es:** `pendingHealthEvents` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Como funciona:** arma un arreglo y agrega datos que cumplen una condicion.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: activePatients

Bloque de codigo:

```js
const activePatients = computed(() => {
  const animals = [];

  visibleAnimals.value.forEach(animal => {
    if (animal.status !== 'Saludable') {
      animals.push(animal);
    }
  });

  return animals;
});
```

Explicacion:

- **Que es:** `activePatients` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Como funciona:** arma un arreglo y agrega datos que cumplen una condicion.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: healthyAnimals

Bloque de codigo:

```js
const healthyAnimals = computed(() => {
  const animals = [];

  visibleAnimals.value.forEach(animal => {
    if (animal.status === 'Saludable') {
      animals.push(animal);
    }
  });

  return animals;
});
```

Explicacion:

- **Que es:** `healthyAnimals` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Como funciona:** arma un arreglo y agrega datos que cumplen una condicion.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: observationAnimals

Bloque de codigo:

```js
const observationAnimals = computed(() => {
  const animals = [];

  visibleAnimals.value.forEach(animal => {
    if (animal.status === 'Observacion') {
      animals.push(animal);
    }
  });

  return animals;
});
```

Explicacion:

- **Que es:** `observationAnimals` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Como funciona:** arma un arreglo y agrega datos que cumplen una condicion.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: treatmentAnimals

Bloque de codigo:

```js
const treatmentAnimals = computed(() => {
  const animals = [];

  visibleAnimals.value.forEach(animal => {
    if (animal.status === 'En tratamiento') {
      animals.push(animal);
    }
  });

  return animals;
});
```

Explicacion:

- **Que es:** `treatmentAnimals` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Como funciona:** arma un arreglo y agrega datos que cumplen una condicion.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: incidenceHealthEvents

Bloque de codigo:

```js
const incidenceHealthEvents = computed(() => {
  const healthEvents = [];

  visibleHealthEvents.value.forEach(event => {
    if (event.type === 'Incidencia') {
      healthEvents.push(event);
    }
  });

  return healthEvents;
});
```

Explicacion:

- **Que es:** `incidenceHealthEvents` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Como funciona:** arma un arreglo y agrega datos que cumplen una condicion.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: vaccineHealthEvents

Bloque de codigo:

```js
const vaccineHealthEvents = computed(() => {
  const healthEvents = [];

  visibleHealthEvents.value.forEach(event => {
    if (event.type === 'Vacuna') {
      healthEvents.push(event);
    }
  });

  return healthEvents;
});
```

Explicacion:

- **Que es:** `vaccineHealthEvents` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Como funciona:** arma un arreglo y agrega datos que cumplen una condicion.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: revisionHealthEvents

Bloque de codigo:

```js
const revisionHealthEvents = computed(() => {
  const healthEvents = [];

  visibleHealthEvents.value.forEach(event => {
    if (event.type === 'Revision') {
      healthEvents.push(event);
    }
  });

  return healthEvents;
});
```

Explicacion:

- **Que es:** `revisionHealthEvents` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Como funciona:** arma un arreglo y agrega datos que cumplen una condicion.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: treatmentHealthEvents

Bloque de codigo:

```js
const treatmentHealthEvents = computed(() => {
  const healthEvents = [];

  visibleHealthEvents.value.forEach(event => {
    if (event.type === 'Tratamiento') {
      healthEvents.push(event);
    }
  });

  return healthEvents;
});
```

Explicacion:

- **Que es:** `treatmentHealthEvents` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Como funciona:** arma un arreglo y agrega datos que cumplen una condicion.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: diagnosisHealthEvents

Bloque de codigo:

```js
const diagnosisHealthEvents = computed(() => {
  const healthEvents = [];

  visibleHealthEvents.value.forEach(event => {
    if (event.type === 'Diagnostico') {
      healthEvents.push(event);
    }
  });

  return healthEvents;
});
```

Explicacion:

- **Que es:** `diagnosisHealthEvents` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Como funciona:** arma un arreglo y agrega datos que cumplen una condicion.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: otherHealthEvents

Bloque de codigo:

```js
const otherHealthEvents = computed(() => {
  const healthEvents = [];

  visibleHealthEvents.value.forEach(event => {
    let isOther = true;

    if (event.type === 'Incidencia') isOther = false;
    if (event.type === 'Vacuna') isOther = false;
    if (event.type === 'Revision') isOther = false;
    if (event.type === 'Tratamiento') isOther = false;
    if (event.type === 'Diagnostico') isOther = false;

    if (isOther) {
      healthEvents.push(event);
    }
  });

  return healthEvents;
});
```

Explicacion:

- **Que es:** `otherHealthEvents` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Como funciona:** arma un arreglo y agrega datos que cumplen una condicion.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: reportMetrics

Bloque de codigo:

```js
const reportMetrics = computed(() => {
  if (iam.currentRole === 'veterinarian') {
    return [
      {id: 'clients', label: 'Clientes asignados', value: assignedRanchers.value.length, trend: `${visibleHerds.value.length} fincas bajo seguimiento`},
      {id: 'patients', label: 'Pacientes monitoreados', value: visibleAnimals.value.length, trend: `${activePatients.value.length} requieren atencion`},
      {id: 'records', label: 'Registros sanitarios', value: visibleHealthEvents.value.length, trend: `${pendingHealthEvents.value.length} seguimientos pendientes`}
    ];
  }

  return [
    {id: 'animals', label: 'Animales registrados', value: visibleAnimals.value.length, trend: `${visibleHerds.value.length} fincas activas`},
    {id: 'alerts', label: 'Alertas sanitarias', value: pendingHealthEvents.value.length, trend: `${activePatients.value.length} animales en observacion`},
    {id: 'records', label: 'Registros sanitarios', value: visibleHealthEvents.value.length, trend: 'Historial del hato'}
  ];
});
```

Explicacion:

- **Que es:** `reportMetrics` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: animalStatusData

Bloque de codigo:

```js
const animalStatusData = computed(() => {
  return {
    labels: ['Saludable', 'Observacion', 'En tratamiento'],
    datasets: [
      {
        data: [
          healthyAnimals.value.length,
          observationAnimals.value.length,
          treatmentAnimals.value.length
        ],
        backgroundColor: ['#79b267', '#d1bfa5', '#925930'],
        borderColor: '#fffaf2',
        borderWidth: 3
      }
    ]
  };
});
```

Explicacion:

- **Que es:** `animalStatusData` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: healthEventTypeData

Bloque de codigo:

```js
const healthEventTypeData = computed(() => {
  return {
    labels: ['Incidencia', 'Vacuna', 'Revision', 'Tratamiento', 'Diagnostico', 'Otros'],
    datasets: [
      {
        label: 'Registros',
        data: [
          incidenceHealthEvents.value.length,
          vaccineHealthEvents.value.length,
          revisionHealthEvents.value.length,
          treatmentHealthEvents.value.length,
          diagnosisHealthEvents.value.length,
          otherHealthEvents.value.length
        ],
        backgroundColor: colors,
        borderRadius: 8
      }
    ]
  };
});
```

Explicacion:

- **Que es:** `healthEventTypeData` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Computed: herdSanitaryData

Bloque de codigo:

```js
const herdSanitaryData = computed(() => {
  const labels = [];
  const values = [];

  visibleHerds.value.forEach(herd => {
    let total = 0;

    visibleAnimals.value.forEach(animal => {
      if (Number(animal.herdId) === Number(herd.id)) {
        visibleHealthEvents.value.forEach(event => {
          if (Number(event.animalId) === Number(animal.id)) {
            total++;
          }
        });
      }
    });

    labels.push(herd.name);
    values.push(total);
  });

  let chartLabels = ['Sin datos'];
  if (labels.length) chartLabels = labels;

  let chartValues = [0];
  if (values.length) chartValues = values;

  return {
    labels: chartLabels,
    datasets: [
      {
        label: 'Atenciones sanitarias',
        data: chartValues,
        borderColor: '#79b267',
        backgroundColor: 'rgba(121, 178, 103, 0.18)',
        fill: true,
        tension: 0.35
      }
    ]
  };
});
```

Explicacion:

- **Que es:** `herdSanitaryData` es un valor calculado de Vue.
- **Para que sirve:** se actualiza automaticamente cuando cambian los datos que usa.
- **Como funciona:** arma un arreglo y agrega datos que cumplen una condicion.
- **Resultado:** devuelve el valor que se muestra o reutiliza en la vista.

### Constante: sanitary

Bloque de codigo:

```js
const sanitary = useSanitaryStore();
```

Explicacion:

- **Que es:** `sanitary` es una constante usada en este archivo.
- **Para que sirve:** guarda una herramienta, store o router para usarlo despues.

### Constante: livestock

Bloque de codigo:

```js
const livestock = useLivestockStore();
```

Explicacion:

- **Que es:** `livestock` es una constante usada en este archivo.
- **Para que sirve:** guarda una herramienta, store o router para usarlo despues.

### Constante: iam

Bloque de codigo:

```js
const iam = useIamStore();
```

Explicacion:

- **Que es:** `iam` es una constante usada en este archivo.
- **Para que sirve:** guarda una herramienta, store o router para usarlo despues.

### Constante: colors

Bloque de codigo:

```js
const colors = ['#79b267', '#925930', '#a3c4a8', '#d1bfa5', '#6f3f22', '#4f8f45', '#ca8a04', '#4b6f44'];
```

Explicacion:

- **Que es:** `colors` es una constante usada en este archivo.
- **Para que sirve:** guarda una lista de opciones, colores, rutas o datos reutilizables.

## Flujo general del archivo

1. Primero se preparan imports, variables o configuraciones iniciales.
2. En el script se definen datos reactivos, funciones y valores calculados.
3. En el template se muestran esos datos al usuario.
4. Cuando hay botones o formularios, estos llaman funciones del script para navegar, guardar o eliminar.

## Codigo completo del archivo

Este es el archivo completo para ubicar cada bloque explicado. Tiene 416 lineas.

```vue
<script setup>
import {computed, onMounted} from "vue";
import {useI18n} from "vue-i18n";
import useSanitaryStore from "../../../sanitary/application/sanitary.store.js";
import useLivestockStore from "../../../livestock/application/livestock.store.js";
import useIamStore from "../../../iam/application/iam.store.js";

const {t} = useI18n();

const sanitary = useSanitaryStore();

const livestock = useLivestockStore();

const iam = useIamStore();

onMounted(() => {
  if (!sanitary.loaded) sanitary.fetchHealthEvents();
  if (!livestock.loaded) livestock.fetchAnimals();
  if (!livestock.herds.length) livestock.fetchHerds();
});

const chartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: {
      labels: {
        color: '#1e2520',
        usePointStyle: true,
        boxWidth: 8
      }
    }
  },
  scales: {
    x: {
      ticks: {color: '#657069'},
      grid: {color: '#eee5d8'}
    },
    y: {
      ticks: {color: '#657069'},
      grid: {color: '#eee5d8'}
    }
  }
};

const doughnutOptions = {
  responsive: true,
  maintainAspectRatio: false,
  cutout: '62%',
  plugins: {
    legend: {
      position: 'bottom',
      labels: {
        color: '#1e2520',
        usePointStyle: true,
        boxWidth: 8
      }
    }
  }
};

const colors = ['#79b267', '#925930', '#a3c4a8', '#d1bfa5', '#6f3f22', '#4f8f45', '#ca8a04', '#4b6f44'];

const assignedRanchers = computed(() => livestock.getAssignedRanchers());

const rancherHerds = computed(() => {
  return livestock.getHerdsByOwnerId(iam.currentUserId);
});

const veterinarianHerds = computed(() => {
  return livestock.getHerdsByVeterinarianId(iam.currentUserId);
});

const visibleHerds = computed(() => {
  if (iam.currentRole === 'rancher') return rancherHerds.value;
  if (iam.currentRole === 'veterinarian') return veterinarianHerds.value;
  return [];
});

const rancherAnimals = computed(() => {
  return livestock.getAnimalsByOwnerId(iam.currentUserId);
});

const veterinarianAnimals = computed(() => {
  return livestock.getAnimalsByVeterinarianId(iam.currentUserId);
});

const visibleAnimals = computed(() => {
  if (iam.currentRole === 'rancher') return rancherAnimals.value;
  if (iam.currentRole === 'veterinarian') return veterinarianAnimals.value;
  return [];
});

const visibleAnimalIds = computed(() => {
  const ids = [];

  visibleAnimals.value.forEach(animal => {
    ids.push(Number(animal.id));
  });

  return ids;
});

const visibleHealthEvents = computed(() => {
  const healthEvents = [];

  sanitary.healthEvents.forEach(event => {
    if (visibleAnimalIds.value.includes(Number(event.animalId))) {
      healthEvents.push(event);
    }
  });

  return healthEvents;
});

const pendingHealthEvents = computed(() => {
  const healthEvents = [];

  visibleHealthEvents.value.forEach(event => {
    if (event.nextDueDate) {
      healthEvents.push(event);
    }
  });

  return healthEvents;
});

const activePatients = computed(() => {
  const animals = [];

  visibleAnimals.value.forEach(animal => {
    if (animal.status !== 'Saludable') {
      animals.push(animal);
    }
  });

  return animals;
});

const healthyAnimals = computed(() => {
  const animals = [];

  visibleAnimals.value.forEach(animal => {
    if (animal.status === 'Saludable') {
      animals.push(animal);
    }
  });

  return animals;
});

const observationAnimals = computed(() => {
  const animals = [];

  visibleAnimals.value.forEach(animal => {
    if (animal.status === 'Observacion') {
      animals.push(animal);
    }
  });

  return animals;
});

const treatmentAnimals = computed(() => {
  const animals = [];

  visibleAnimals.value.forEach(animal => {
    if (animal.status === 'En tratamiento') {
      animals.push(animal);
    }
  });

  return animals;
});

const incidenceHealthEvents = computed(() => {
  const healthEvents = [];

  visibleHealthEvents.value.forEach(event => {
    if (event.type === 'Incidencia') {
      healthEvents.push(event);
    }
  });

  return healthEvents;
});

const vaccineHealthEvents = computed(() => {
  const healthEvents = [];

  visibleHealthEvents.value.forEach(event => {
    if (event.type === 'Vacuna') {
      healthEvents.push(event);
    }
  });

  return healthEvents;
});

const revisionHealthEvents = computed(() => {
  const healthEvents = [];

  visibleHealthEvents.value.forEach(event => {
    if (event.type === 'Revision') {
      healthEvents.push(event);
    }
  });

  return healthEvents;
});

const treatmentHealthEvents = computed(() => {
  const healthEvents = [];

  visibleHealthEvents.value.forEach(event => {
    if (event.type === 'Tratamiento') {
      healthEvents.push(event);
    }
  });

  return healthEvents;
});

const diagnosisHealthEvents = computed(() => {
  const healthEvents = [];

  visibleHealthEvents.value.forEach(event => {
    if (event.type === 'Diagnostico') {
      healthEvents.push(event);
    }
  });

  return healthEvents;
});

const otherHealthEvents = computed(() => {
  const healthEvents = [];

  visibleHealthEvents.value.forEach(event => {
    let isOther = true;

    if (event.type === 'Incidencia') isOther = false;
    if (event.type === 'Vacuna') isOther = false;
    if (event.type === 'Revision') isOther = false;
    if (event.type === 'Tratamiento') isOther = false;
    if (event.type === 'Diagnostico') isOther = false;

    if (isOther) {
      healthEvents.push(event);
    }
  });

  return healthEvents;
});

const reportMetrics = computed(() => {
  if (iam.currentRole === 'veterinarian') {
    return [
      {id: 'clients', label: 'Clientes asignados', value: assignedRanchers.value.length, trend: `${visibleHerds.value.length} fincas bajo seguimiento`},
      {id: 'patients', label: 'Pacientes monitoreados', value: visibleAnimals.value.length, trend: `${activePatients.value.length} requieren atencion`},
      {id: 'records', label: 'Registros sanitarios', value: visibleHealthEvents.value.length, trend: `${pendingHealthEvents.value.length} seguimientos pendientes`}
    ];
  }

  return [
    {id: 'animals', label: 'Animales registrados', value: visibleAnimals.value.length, trend: `${visibleHerds.value.length} fincas activas`},
    {id: 'alerts', label: 'Alertas sanitarias', value: pendingHealthEvents.value.length, trend: `${activePatients.value.length} animales en observacion`},
    {id: 'records', label: 'Registros sanitarios', value: visibleHealthEvents.value.length, trend: 'Historial del hato'}
  ];
});

const animalStatusData = computed(() => {
  return {
    labels: ['Saludable', 'Observacion', 'En tratamiento'],
    datasets: [
      {
        data: [
          healthyAnimals.value.length,
          observationAnimals.value.length,
          treatmentAnimals.value.length
        ],
        backgroundColor: ['#79b267', '#d1bfa5', '#925930'],
        borderColor: '#fffaf2',
        borderWidth: 3
      }
    ]
  };
});

const healthEventTypeData = computed(() => {
  return {
    labels: ['Incidencia', 'Vacuna', 'Revision', 'Tratamiento', 'Diagnostico', 'Otros'],
    datasets: [
      {
        label: 'Registros',
        data: [
          incidenceHealthEvents.value.length,
          vaccineHealthEvents.value.length,
          revisionHealthEvents.value.length,
          treatmentHealthEvents.value.length,
          diagnosisHealthEvents.value.length,
          otherHealthEvents.value.length
        ],
        backgroundColor: colors,
        borderRadius: 8
      }
    ]
  };
});

const herdSanitaryData = computed(() => {
  const labels = [];
  const values = [];

  visibleHerds.value.forEach(herd => {
    let total = 0;

    visibleAnimals.value.forEach(animal => {
      if (Number(animal.herdId) === Number(herd.id)) {
        visibleHealthEvents.value.forEach(event => {
          if (Number(event.animalId) === Number(animal.id)) {
            total++;
          }
        });
      }
    });

    labels.push(herd.name);
    values.push(total);
  });

  let chartLabels = ['Sin datos'];
  if (labels.length) chartLabels = labels;

  let chartValues = [0];
  if (values.length) chartValues = values;

  return {
    labels: chartLabels,
    datasets: [
      {
        label: 'Atenciones sanitarias',
        data: chartValues,
        borderColor: '#79b267',
        backgroundColor: 'rgba(121, 178, 103, 0.18)',
        fill: true,
        tension: 0.35
      }
    ]
  };
});
</script>

<template>
  <div class="dashboard">
    <section class="panel">
      <div class="panel-header">
        <div>
          <span class="section-chip">Reports BC</span>
          <h2>{{ t('reports.title') }}</h2>
          <p>{{ t('reports.subtitle') }}</p>
        </div>
      </div>
      <section class="metric-grid">
        <article v-for="metric in reportMetrics" :key="metric.id" class="metric-card">
          <span>{{ metric.label }}</span>
          <strong>{{ metric.value }}</strong>
          <small>{{ metric.trend }}</small>
        </article>
      </section>
    </section>

    <section v-if="iam.currentRole === 'rancher'" class="chart-grid">
      <article class="panel chart-panel">
        <div class="panel-header">
          <div>
            <span class="section-chip">Produccion</span>
            <h3>Estado del hato</h3>
          </div>
        </div>
        <pv-chart type="doughnut" :data="animalStatusData" :options="doughnutOptions"/>
      </article>
      <article class="panel chart-panel">
        <div class="panel-header">
          <div>
            <span class="section-chip">Sanidad</span>
            <h3>Registros por tipo</h3>
          </div>
        </div>
        <pv-chart type="bar" :data="healthEventTypeData" :options="chartOptions"/>
      </article>
    </section>

    <section v-if="iam.currentRole === 'veterinarian'" class="chart-grid">
      <article class="panel chart-panel">
        <div class="panel-header">
          <div>
            <span class="section-chip">Sanidad</span>
            <h3>Registros por tipo</h3>
          </div>
        </div>
        <pv-chart type="bar" :data="healthEventTypeData" :options="chartOptions"/>
      </article>
      <article class="panel chart-panel">
        <div class="panel-header">
          <div>
            <span class="section-chip">Clientes</span>
            <h3>Atenciones por hato</h3>
          </div>
        </div>
        <pv-chart type="line" :data="herdSanitaryData" :options="chartOptions"/>
      </article>
    </section>
  </div>
</template>

```

## Como explicarlo en clase

Puedes decir que este archivo forma parte de la estructura del frontend y que su responsabilidad principal es: Vista tipo dashboard. Resume informacion importante en metricas, tarjetas y tablas/graficas.

Lo importante es explicar que cada archivo tiene una responsabilidad: las vistas muestran informacion, los stores manejan datos, las entidades ordenan objetos y la infraestructura conecta con endpoints.
