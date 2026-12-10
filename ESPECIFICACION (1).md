# Especificación: PokéMaker Competitivo

Autor: <tu nombre> · Versión: 1.1 · Fecha: 10/12/2026

| Versión | Fecha      | Cambios         |
|---------|------------|-----------------|
| 1.0     | 10/12/2026 | Primera versión |
| 1.1     | 10/12/2026 | Los baremos pasan al código y los programa el autor; se exigen comentarios [A MANO] |

## 1. Descripción

PokéMaker Competitivo sirve para crear y guardar equipos de Pokémon competitivo en formatos 3 contra 3, 4 contra 4 y 6 contra 6. El usuario puede montar un equipo a mano o responder 12 preguntas y elegir entre 3 equipos recomendados según su forma de jugar. Los equipos guardados se pueden consultar, editar, borrar y exportar. Está pensada para jugadores que quieren preparar sus equipos desde el móvil y sin conexión a Internet.

## 2. Alcance

- **Imprescindible:** RF-01 a RF-13.
- **Opcional:** RF-14 (reparto de Stat Points y naturaleza) y RF-15 (duplicar un equipo).
- **Fuera del alcance:** combates o simulador, usuarios y cuentas, conexión a Internet, descarga automática del metajuego, comprobación de legalidad según la regulación, Teracristalización, importación de equipos e imágenes de los Pokémon.

### Formatos

| Valor            | Nombre en pantalla | Pokémon guardados | Pokémon que combaten | Objetos repetidos | Referencia |
|------------------|--------------------|-------------------|----------------------|-------------------|------------|
| INDIVIDUAL_3V3   | Individual 3 vs 3  | 6 | 3 | No | Pokémon Champions |
| DOBLES_4V4       | Dobles 4 vs 4      | 6 | 4 | No | Pokémon Champions / VGC |
| INDIVIDUAL_6V6   | Individual 6 vs 6  | 6 | 6 | Sí | Smogon |
| DOBLES_6V6       | Dobles 6 vs 6      | 6 | 6 | Sí | Smogon |

Metajuego de referencia: diciembre de 2026 (Pokémon Champions, Regulación M-D). Los datos van incluidos en la app y se actualizan publicando una versión nueva.

## 3. Requisitos funcionales

| ID    | Requisito | Prioridad |
|-------|-----------|-----------|
| RF-01 | Mostrar en la pantalla inicial los botones «Crear equipo manual» y «Crear equipo automático». | Imprescindible |
| RF-02 | Crear un equipo manual eligiendo nombre, formato y 6 Pokémon. | Imprescindible |
| RF-03 | Configurar cada Pokémon con especie, habilidad, objeto y 4 movimientos, elegidos de listas cerradas. | Imprescindible |
| RF-04 | Guardar un equipo con un id autogenerado y su origen (Manual o Automático). | Imprescindible |
| RF-05 | Mostrar la lista de equipos guardados con id, nombre, formato y origen. | Imprescindible |
| RF-06 | Editar el nombre y los Pokémon de un equipo guardado. El id, el formato y el origen no cambian. | Imprescindible |
| RF-07 | Borrar un equipo, previa confirmación (D-01). | Imprescindible |
| RF-08 | Filtrar la lista de equipos por formato; el filtro se recuerda al reabrir la app. | Imprescindible |
| RF-09 | Responder un cuestionario de 12 preguntas de opción única, después de elegir el formato. | Imprescindible |
| RF-10 | **[A MANO]** Calcular el porcentaje de afinidad de cada tipo de equipo a partir de las 12 respuestas y recomendar los 3 de mayor porcentaje. | Imprescindible |
| RF-11 | Elegir 1 de los 3 equipos recomendados, ponerle nombre y guardarlo como Automático. | Imprescindible |
| RF-12 | Exportar un equipo guardado a un fichero de texto. | Imprescindible |
| RF-13 | Cargar el catálogo y las plantillas de equipos desde ficheros incluidos en la app. | Imprescindible |
| RF-14 | Repartir 66 Stat Points (máximo 32 por estadística) y elegir naturaleza en los formatos 3 vs 3 y 4 vs 4. | Opcional |
| RF-15 | Duplicar un equipo guardado. | Opcional |

### 3.1. Tipos de equipo

| Valor         | Nombre en pantalla | Idea del equipo |
|---------------|--------------------|-----------------|
| HIPEROFENSIVA | Hiperofensiva      | Atacar rápido y con mucho daño |
| EQUILIBRADO   | Equilibrado        | Combinar ataque, defensa y cambios |
| LLUVIA        | Lluvia             | Potenciar al equipo con lluvia |
| SOL           | Sol                | Potenciar al equipo con sol |
| ESPACIO_RARO  | Espacio Raro       | Que los Pokémon lentos ataquen primero |

Cada tipo tiene 2 plantillas: una para los formatos individuales y otra para los de dobles (10 en total).

### 3.2. Cuestionario

| Nº | Pregunta | A | B | C |
|----|----------|---|---|---|
| 1  | ¿Cómo prefieres empezar un combate? | Atacando desde el primer turno | Tanteando al rival | Preparando el terreno |
| 2  | ¿Qué valoras más en un Pokémon? | Velocidad | Aguante | Potencia aunque sea lento |
| 3  | ¿Cuánto quieres que dure un combate? | Poco | Lo que haga falta | Medio |
| 4  | ¿Qué haces si el rival tiene ventaja de tipo? | Ataco igualmente | Cambio de Pokémon | Cambio las condiciones del combate |
| 5  | ¿Cuánto riesgo aceptas? | Mucho | Poco | Algo |
| 6  | ¿Te gusta depender del clima? | No | Sí, de la lluvia | Sí, del sol |
| 7  | ¿Qué tipo prefieres para tu atacante principal? | Fuego | Agua | Otro |
| 8  | ¿Cómo quieres controlar la velocidad? | Siendo más rápido | Con ataques de prioridad | Invirtiendo el orden |
| 9  | ¿Qué papel prefieres para los apoyos? | Que también hagan daño | Que protejan al equipo | Que preparen a un atacante |
| 10 | ¿Cómo ganas normalmente? | Debilitando rápido | Desgastando | Con un barrido final |
| 11 | ¿Cuánto te gusta planificar combos? | Poco | Algo | Mucho |
| 12 | ¿Qué nivel de competitivo tienes? | Principiante | Intermedio | Avanzado |

### 3.3. Baremos y recomendación (RF-10) [A MANO]

**Los baremos y la lógica de recomendación los programa el autor a mano en el código.** La IA no debe inventar puntos ni porcentajes, ni escribir el cálculo.

El autor decide cuánto aporta cada respuesta a cada tipo de equipo y cómo se obtiene el porcentaje. Según ese resultado se recomiendan 3 equipos, que deben cumplir:

1. El cálculo recibe las 12 respuestas.
2. Devuelve 3 tipos de equipo distintos, cada uno con un porcentaje entero de 0 a 100.
3. Van ordenados de mayor a menor porcentaje. En caso de empate, manda el orden de la tabla 3.1.
4. De cada tipo se muestra la plantilla de la modalidad elegida (individual o dobles).
5. Las mismas respuestas dan siempre el mismo resultado.

### 3.4. Comentarios en el código para el trabajo a mano

La IA prepara todo lo que rodea a la recomendación (pantallas, preguntas y carga de plantillas) y **debe dejar un comentario en español que empiece por `// [A MANO]` en cada punto donde tiene que trabajar el autor**. Cada comentario explica qué hay que programar, qué datos entran y qué debe devolver.

| Dónde | Qué hace el autor |
|-------|-------------------|
| `Baremos.kt` | Escribir cuánto aporta cada respuesta a cada tipo de equipo |
| `CalculadoraAfinidad.calcular()` | Programar los porcentajes, la ordenación, el desempate y la elección de los 3 tipos |

Hasta que el autor complete esos huecos, la app debe compilar y funcionar: `calcular()` devuelve los 3 primeros tipos de la tabla 3.1 con 0 %. No se usa `TODO()`, porque cerraría la app.

## 4. Modelo de datos

### Entidad Equipo (tabla `equipos`)

| Campo   | Tipo          | Restricciones |
|---------|---------------|---------------|
| id      | Long          | Clave primaria, autogenerada |
| nombre  | String        | Obligatorio, de 1 a 30 caracteres, no repetido (sin distinguir mayúsculas) |
| formato | FormatoEquipo | Lista cerrada: INDIVIDUAL_3V3, DOBLES_4V4, INDIVIDUAL_6V6, DOBLES_6V6 |
| origen  | OrigenEquipo  | Lista cerrada: MANUAL, AUTOMATICO |

### Entidad MiembroEquipo (tabla `miembros`)

| Campo       | Tipo   | Restricciones |
|-------------|--------|---------------|
| id          | Long   | Clave primaria, autogenerada |
| equipoId    | Long   | Clave foránea a `equipos.id`; se borra en cascada |
| posicion    | Int    | De 1 a 6; no se repite dentro del equipo |
| especie     | String | Valor del catálogo; no se repite dentro del equipo |
| habilidad   | String | Una de las habilidades de esa especie en el catálogo |
| objeto      | String | Uno de los objetos de esa especie en el catálogo; en 3 vs 3 y 4 vs 4 no se repite |
| movimiento1 | String | Uno de los movimientos de esa especie |
| movimiento2 | String | Igual; distinto de los otros tres |
| movimiento3 | String | Igual; distinto de los otros tres |
| movimiento4 | String | Igual; distinto de los otros tres |

Un equipo guardado tiene siempre exactamente 6 miembros.

### Datos calculados (no se guardan)

- Porcentajes de afinidad.
- Equipos recomendados.
- Número de Pokémon que combaten (se obtiene del formato).
- Número de huecos rellenos mientras se crea un equipo.

## 5. Persistencia

| Dato | Dónde | Por qué |
|------|-------|---------|
| Equipos y sus Pokémon | Room | Muchos registros con la misma estructura |
| Filtro de formato | DataStore | Preferencia del usuario, un solo valor |
| Catálogo de Pokémon | Fichero en `res/raw` | Datos fijos que vienen con la app |
| Plantillas de equipos | Fichero en `res/raw` | Datos fijos que vienen con la app |
| Baremos | En el código (`Baremos.kt`) | Forman parte de la lógica que programa el autor |
| Equipo exportado | Fichero interno | Sale de la app como texto |
| Respuestas del cuestionario | En ningún sitio | Solo sirven hasta que se elige un equipo |

### Ficheros

Todos en UTF-8, campos separados por `;`, valores múltiples separados por `|`, sin fila de cabecera. Se leen y escriben con `Dispatchers.IO`.

- `res/raw/catalogo.csv` (lectura). Una línea por especie: `especie;habilidades;objetos;movimientos`. Cada especie tiene al menos 1 habilidad, 1 objeto y 4 movimientos. Contiene como mínimo las especies que usan las plantillas.
  - Ejemplo: `Sneasler;Liviano;Hierba Blanca;A Bocajarro|Garra Nociva|Protección|Sorpresa`
- `res/raw/plantillas.csv` (lectura). Una línea por Pokémon: `tipo;modalidad;posicion;especie;habilidad;objeto;mov1;mov2;mov3;mov4`. Modalidad: INDIVIDUAL o DOBLES. 10 plantillas × 6 = 60 líneas. En cada plantilla no se repiten especies ni objetos.
  - Ejemplo: `EQUILIBRADO;DOBLES;1;Rillaboom;Herbogénesis;Semilla Milagro;Fitoimpulso;Mazazo;Sorpresa;Ida y Vuelta`
- `equipo_<id>.txt` en `filesDir` (escritura; se sobrescribe). Primera línea: nombre, formato y origen. Después, una línea por Pokémon.
  - Ejemplo: `Sneasler @ Hierba Blanca | Liviano | A Bocajarro, Garra Nociva, Protección, Sorpresa`

## 6. Pantallas y navegación

### P-01 Inicio (pantalla inicial)
- Muestra: botones «Crear equipo manual» y «Crear equipo automático».
- Acciones: manual (P-03); automático (P-05).
- Menú de la barra superior: «Mis equipos» (P-02).

### P-02 Mis equipos
- Muestra: lista de equipos con id, nombre, formato y origen. Si no hay ninguno, M-05.
- Acciones: tocar un equipo (P-03); papelera (D-01).
- Menú de la barra superior: filtro «Todos» o uno de los 4 formatos (RF-08).

### P-03 Editor de equipo
- Muestra: nombre, formato (solo se puede cambiar en un equipo nuevo), origen y 6 huecos con el Pokémon de cada uno.
- Acciones: tocar un hueco (P-04); botón Guardar.
- Menú de la barra superior: «Exportar» (RF-12), solo en equipos guardados y sin cambios pendientes.
- Al guardar: va a P-02. Atrás con cambios: D-02.

### P-04 Editor de Pokémon
- Muestra: listas desplegables de especie, habilidad, objeto y 4 movimientos; botón Aceptar.
- Al cambiar la especie se vacían habilidad, objeto y movimientos.
- Al aceptar: vuelve a P-03. Atrás: vuelve a P-03 sin cambios.

### P-05 Elegir formato
- Muestra: los 4 formatos.
- Al elegir uno: va a P-06.

### P-06 Cuestionario
- Muestra: una pregunta con sus 3 opciones, «Pregunta N de 12», botones Anterior y Siguiente.
- «Siguiente» está desactivado hasta marcar una opción. En la pregunta 12 se llama «Ver equipos» (P-07).
- Atrás del sistema: en la pregunta 1 vuelve a P-05; en las demás, a la pregunta anterior.

### P-07 Recomendaciones
- Muestra: 3 tarjetas con tipo de equipo, porcentaje y sus 6 Pokémon.
- Al pulsar «Elegir»: diálogo D-03. Al guardar: va a P-03 con el equipo ya guardado.

### Diálogos
- D-01 Borrar equipo: «¿Borrar el equipo <nombre>?» · Cancelar / Borrar.
- D-02 Descartar cambios: «¿Salir sin guardar?» · Cancelar / Salir.
- D-03 Guardar recomendado: campo de nombre · Cancelar / Guardar.

### Mensajes (Snackbar)
- M-01 Al guardar: «Equipo guardado».
- M-02 Al borrar: «Equipo borrado».
- M-03 Al exportar: «Equipo exportado».
- M-04 Si falla la exportación: «No se ha podido exportar».
- M-05 Texto en pantalla (no es Snackbar) con la lista vacía: «No hay equipos».

## 7. Validaciones

| Campo | Regla | Si no se cumple |
|-------|-------|-----------------|
| nombre | No vacío ni solo espacios; de 1 a 30 caracteres; no repetido | Mensaje bajo el campo; Guardar desactivado |
| formato | Uno de los 4 de la lista | Guardar desactivado: «Elige un formato» |
| Pokémon del equipo | Los 6 huecos completos | Guardar desactivado: «Faltan Pokémon» |
| especie | Obligatoria; no repetida en el equipo | Las especies ya usadas no aparecen en la lista |
| habilidad | Obligatoria | Aceptar desactivado |
| objeto | Obligatorio; no repetido en 3 vs 3 y 4 vs 4 | Los objetos ya usados no aparecen en la lista. Si no queda ninguno: «Sin objetos disponibles» |
| movimientos | 4 obligatorios y distintos | Los ya elegidos no aparecen en las otras listas; Aceptar desactivado si falta alguno |
| respuesta | Una opción por pregunta | Siguiente desactivado |

## 8. Arquitectura

- **Datos:** Equipo, MiembroEquipo, EquipoConMiembros, FormatoEquipo, OrigenEquipo, TipoEquipo, EquipoDao, EquiposDatabase, EquiposRepositorio, PreferenciasRepositorio, FicherosRepositorio
- **Lógica:** Baremos y CalculadoraAfinidad (RF-10, **[A MANO]**, ver 3.3 y 3.4)
- **Contenedor:** AppContainer, PokeMakerApplication (`android:name` en el manifest)
- **ViewModel:** ListaViewModel + ListaUiState, EditorViewModel + EditorUiState (compartido por P-03 y P-04), CuestionarioViewModel + CuestionarioUiState (compartido por P-05, P-06 y P-07)
- **Interfaz:** PantallaInicio, PantallaEquipos, PantallaEditorEquipo, PantallaEditorPokemon, PantallaFormato, PantallaCuestionario, PantallaRecomendaciones, diálogos y navegación

## 9. Requisitos no funcionales

- Kotlin, Jetpack Compose y Material 3. Room con KSP y DataStore Preferences.
- Versiones de un proyecto nuevo del Android Studio del aula.
- La app funciona en modo avión y no pide permiso de Internet.
- Los textos de la interfaz y del cuestionario están en `strings.xml`. Los datos de Pokémon están en `res/raw`.
- Se lee correctamente en modo claro y en modo oscuro.
- Los botones de solo icono tienen descripción (accesibilidad).
- Al girar el móvil no se pierden el equipo a medio crear ni las respuestas.
- Código comentado en español. Sin dependencias que no se usen.
- Todos los puntos del código que programa el autor llevan un comentario `// [A MANO]` (ver 3.4).

## 10. Pruebas de aceptación

| ID | RF | Qué haces | Qué debe pasar |
|----|----|-----------|----------------|
| PA-01 | RF-01 | Abrir la app | Se ven los dos botones |
| PA-02 | RF-02 | Crear «Mi equipo», Dobles 4 vs 4, con 6 Pokémon y guardar | Aparece en la lista como Manual y se muestra M-01 |
| PA-03 | RF-02 | Intentar guardar con 5 Pokémon | Guardar desactivado: «Faltan Pokémon» |
| PA-04 | RF-02 | Intentar guardar con el nombre vacío o solo espacios | Mensaje de error; no se guarda |
| PA-05 | RF-02 | Usar el nombre de un equipo que ya existe | Mensaje de error; no se guarda |
| PA-06 | RF-03 | En 4 vs 4, buscar para el segundo Pokémon el objeto del primero | No aparece en la lista |
| PA-07 | RF-03 | Cambiar la especie de un Pokémon completo | Se vacían habilidad, objeto y movimientos |
| PA-08 | RF-04 | Guardar dos equipos, cerrar y reabrir la app | Siguen los dos, con ids distintos |
| PA-09 | RF-05 | Abrir «Mis equipos» sin equipos | Se ve «No hay equipos» |
| PA-10 | RF-06 | Editar un movimiento de un equipo Automático y guardar | El cambio se conserva; id y origen no cambian |
| PA-11 | RF-06 | Cambiar algo, pulsar Atrás y Cancelar en D-02 | Sigues en el editor con el cambio |
| PA-12 | RF-07 | Papelera en un equipo y pulsar Cancelar | El equipo sigue en la lista |
| PA-13 | RF-07 | Papelera en un equipo y pulsar Borrar | Desaparece, junto con sus 6 miembros |
| PA-14 | RF-08 | Filtrar por 3 vs 3, cerrar y reabrir la app | La lista sigue filtrada por 3 vs 3 |
| PA-15 | RF-09 | En la pregunta 1, no marcar nada | Siguiente está desactivado |
| PA-16 | RF-09 | Girar el móvil en la pregunta 7 | Se mantienen la pregunta y las respuestas |
| PA-17 | RF-10 | Responder A en las 12 preguntas y calcular en papel con tus baremos | Los porcentajes y el orden de la app coinciden con el cálculo |
| PA-18 | RF-10 | Repetir las mismas respuestas | Salen los mismos 3 equipos y porcentajes |
| PA-19 | RF-10 | Poner baremos de prueba que provoquen un empate | Sale primero el que está antes en la tabla 3.1 |
| PA-20 | RF-11 | Elegir un recomendado y guardarlo como «Auto 1» | Aparece en la lista como Automático |
| PA-21 | RF-11 | Elegir un recomendado y pulsar Cancelar | No se guarda; sigues en P-07 |
| PA-22 | RF-12 | Exportar un equipo | Se crea `equipo_<id>.txt` con 7 líneas y se muestra M-03 |
| PA-23 | RF-13 | Abrir la app en modo avión y crear un equipo automático | Las listas y recomendaciones se muestran completas |
| PA-24 | RF-10 | Buscar `[A MANO]` en el proyecto | Aparecen comentarios en `Baremos.kt` y en `CalculadoraAfinidad` |
