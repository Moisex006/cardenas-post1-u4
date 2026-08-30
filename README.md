Post-contenido — Unidad 4: JavaScript Básico
Descripción

Repositorio del laboratorio de la Unidad 4 de Programación Web. Contiene dos partes: tablero de tareas del equipo con manipulación del DOM y eventos (parte-1-tablero-tareas/) y formulario de registro de colaborador con validación manual y Constraint Validation API (parte-2-formulario-colaborador/).

Parte 1 — Tablero de tareas del equipo

Tablero de tareas en JavaScript puro que implementa creación, avance de estado y eliminación (con un único listener delegado que distingue acciones por data-action), filtrado combinado por estado y prioridad, un switch para la apariencia por prioridad, y estadísticas calculadas con reduce() y for...of. Ver parte-1-tablero-tareas/.

Parte 2 — Formulario de registro de colaborador

Formulario de registro con validación completa del lado del cliente: campo de usuario validado con pattern, campo condicional "equipo a cargo" que solo aplica al rol Líder, campo numérico de horas validado con rangeUnderflow/rangeOverflow, checkbox de términos validado por .checked, control del evento submit y un indicador de fortaleza de contraseña. Ver parte-2-formulario-colaborador/.

Decisiones de diseño
Parte 1 — Generador de ID

Se eligió la Estrategia A (closure / patrón módulo). El contador de IDs queda encapsulado dentro de crearGeneradorId() y solo es accesible a través de la función generarId() que devuelve. Esto evita que cualquier otra parte del código pueda leer o reasignar el contador por error, lo que es más seguro que exponerlo como variable global, y además demuestra el uso del concepto de closures visto en la unidad.

Parte 1 — Actualización del DOM al avanzar estado

Se eligió la Estrategia A (actualización dirigida). Al avanzar el estado de una tarea, se localiza únicamente su nodo con querySelector y se actualizan solo su clase de estado y el texto del badge, sin reconstruir el resto del tablero. Es más eficiente que un re-render completo, ya que no se vuelve a crear lo que no cambió, y no fue necesario modificar agregarTarea ni la lógica de eliminación, que siguen manipulando el DOM directamente sin depender de una función de renderizado compartida.

Parte 2 — Validación de contraseña

Se eligió la Estrategia B (validaciones independientes encadenadas). Cada regla (mayúscula, número, carácter especial) se revisa por separado y muestra su propio mensaje de error específico. Esto requiere más código que una sola regex compuesta, pero mejora la experiencia de usuario real, porque la persona sabe exactamente qué requisito le falta en vez de recibir un mensaje genérico.

Parte 2 — Campo condicional "equipo a cargo"

Se eligió la Estrategia A (alternar el atributo required nativo). En el listener de change del select de rol, se asigna document.querySelector("#equipo").required = esLider. De esta forma, checkValidity() y campo.validity.valueMissing reflejan automáticamente si el campo aplica o no, aprovechando la Constraint Validation API del navegador tal como está diseñada, en vez de duplicar esa lógica de forma manual.