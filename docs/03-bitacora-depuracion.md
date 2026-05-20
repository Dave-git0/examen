# 03 - Bitacora de depuracion

| No. | Error encontrado | Tipo de error | Archivo y linea aproximada | Como lo detecte | Solucion aplicada | Prueba realizada | Resultado |
|---:|---|---|---|---|---|---|---|
| 1 | Falta de parentesis en una condicion `if` | Sintaxis | js/app.js linea 31 | La consola mostraba error de sintaxis | Se agrego el parentesis faltante en la condicion | Recargue la pagina y revise la consola | El error desaparecio |
| 2 | ID incorrecto en boton de ejemplos | Referencia DOM | js/app.js linea 12 | El boton no respondia al hacer clic | Se cambio `btnEjemplo` por `btnEjemplos` | Se hizo clic en cargar casos de prueba | El boton funciono correctamente |
| 3 | ID incorrecto del panel de mensajes | Referencia DOM | js/app.js linea 13 | No aparecian mensajes en pantalla | Se cambio `panelMensaje` por `panelMensajes` | Se valido un formulario vacio | El mensaje aparecio correctamente |
| 4 | Evento submit mal conectado | Logica | js/app.js linea 18 | El formulario se ejecutaba apenas cargaba la pagina | Se elimino `()` en `validarRegistro` | Se recargo la pagina y se envio el formulario | El evento funciono correctamente |
| 5 | Campo correo buscado con ID incorrecto | Referencia DOM | js/app.js linea 23 | La consola mostraba error null | Se cambio `email` por `correo` | Se ingreso un correo valido | El sistema leyo el dato correctamente |
| 6 | Condicion de edad incorrecta | Logica | js/app.js linea 40 | El sistema rechazaba edades validas | Se cambio `edad >= 12` por `edad < 12` | Se probaron edades menores y mayores | La validacion quedo correcta |
| 7 | Comparacion incorrecta de nota | Logica | js/app.js linea 45 | El sistema aceptaba notas invalidas | Se cambio `&&` por `||` | Se probaron notas fuera del rango | El sistema detecto valores invalidos |
| 8 | Uso incorrecto de operador de asignacion | Logica | js/app.js linea 98 | Todas las recomendaciones eran iguales | Se cambio `=` por `===` | Se registraron varios estados academicos | Las recomendaciones cambiaron correctamente |
| 9 | Ciclo for recorria un elemento extra | Logica | js/app.js linea 122 | La consola mostraba error undefined | Se cambio `<=` por `<` | Se cargaron casos de prueba | La tabla se lleno sin errores |
| 10 | Propiedad classList mal escrita | DOM | js/app.js linea 170 | Los mensajes no cambiaban de estilo | Se cambio `classlist` por `classList` | Se probaron mensajes de error y exito | Los estilos funcionaron correctamente |

## Preguntas de cierre

1. Cual fue el error mas dificil de encontrar y por que?

Respuesta:

El error mas dificil fue el operador de asignacion dentro de la condicion del estado porque el sistema seguia funcionando parcialmente y no mostraba un error claro en consola. Fue necesario revisar la logica paso a paso.


2. Que herramienta te ayudo mas: consola, `console.log()`, lectura del codigo o pruebas manuales?

Respuesta:

La herramienta que mas me ayudo fue la consola del navegador porque permitio identificar rapidamente errores de sintaxis y referencias incorrectas en JavaScript.


3. Que aprendiste sobre control de flujos?

Respuesta:

Aprendi que las estructuras condicionales y los ciclos deben revisarse cuidadosamente porque un operador o condicion incorrecta puede cambiar completamente el comportamiento del sistema.


4. Que buena practica aplicarias en tus proximos proyectos?

Respuesta:

Aplicaria la practica de probar el sistema despues de cada cambio pequeno y revisar constantemente la consola para detectar errores antes de continuar desarrollando.