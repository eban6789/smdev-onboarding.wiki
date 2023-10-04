# Actividades de entrenamiento

Crear una Aplicación donde se puedan registrar notas. 

<img width="1091" alt="Items" src="https://github.com/eban6789/smdev-onboarding/assets/97492287/a189c02d-e664-426c-905f-9c8c20f5e07d">


### Requerimientos técnicos

- [ ]  Usar Angular
- [ ]  Usar Nx
- [ ]  Usar Tailwind
- [ ]  Usar componentes de Angular Material para formularios
- [ ]  Usar Template Driven Forms `[(ngModel)]`
- [ ]  La aplicación debe constar de dos páginas: una página principal y una página para la creación de notas.
- [ ]  La página principal debe tener una cabecera en la parte superior.
- [ ]  La segunda página debe contener únicamente un formulario para la entrada de una nueva nota.
- [ ]  El contenido de la nota ingresada en el textbox debe tener más de 4 caracteres para ser considerada válida.
- [ ]  Si no hay notas guardadas, se debe mostrar un mensaje que diga "Agrega una nota" en la página principal.

## Historias de Usuarios
---

### 1. Mostrar la Cabecera

**Como** usuario **Quiero** ver una cabecera con un título y un botón para crear notas **Para que** pueda entender la función de la página y tener una forma de crear nuevas notas.

### Criterios de Aceptación

1. La cabecera debe ser visible en la parte superior de la página.
2. La cabecera debe contener un título que diga "Mis Notas".
3. La cabecera debe tener un botón que diga "Crear Nota".


### 2. Crear Notas en Segunda Página

**Como** usuario **Quiero** ser dirigido a una segunda página con un formulario cuando haga clic en "Crear Nota"

**Para que** pueda ingresar el contenido de mi nueva nota en un entorno enfocado.

### Criterios de Aceptación

1. Al hacer clic en "Crear Nota", se debe navegar a una segunda página.
2. La segunda página solo debe contener un formulario para crear una nota.
3. El formulario debe contener un textbox para el contenido de la nota.
4. El formulario debe tener un botón que diga "Guardar".
5. El botón "Guardar" debe estar deshabilitado si la nota tiene menos de 5 caracteres.

---

### 3. Redirección a Página Principal

**Como** usuario **Quiero** ser redirigido a la página principal después de guardar una nota **Para que** pueda ver todas mis notas.

### Criterios de Aceptación

1. Al hacer clic en "Guardar", la nota debe ser almacenada.
2. Después de guardar la nota, se debe redirigir automáticamente a la página principal.

---

### 4. Mensaje Cuando No Hay Notas

**Como** usuario **Quiero** ver un mensaje que diga "Agrega una nota" cuando no hay notas guardadas **Para que** sepa que no hay notas y se me incentive a crear una.

### Criterios de Aceptación

1. Si no hay notas guardadas, se debe mostrar un texto que diga "Agrega una nota".
2. El texto debe ser visible en la página principal.
