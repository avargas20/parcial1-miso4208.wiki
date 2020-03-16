## Resultados Testing Manual

Para estas pruebas se realizó un análisis estático de código, como sería un Code Review.
En la siguiente imagen se puede ver una de las diferencias encontradas con el uso de git (git diff).
<img src="https://github.com/avargas20/parcial1-miso4208/blob/master/RedReader/Diff.PNG">

A partir de las diferencias encontradas, se enfocaron las pruebas en los comportamientos particulares afectados por los cambios, encontrando las 10 diferencias esperadas.

## Defecto 1

_Descripción:_ El texto del pop-up de Log In difiere en las dos versiones. Para la versión original el texto es "You are not currently logged in. You can access the account list by selecting Accounts from the menu.", mientras que para la versión modificada el texto es "You are not currently logged in. You can access the account list by selecting MISO4208 from the menu.".

_Pasos para reproducirlo:_ 

1) Instalar la aplicación.
2) Ingresar a la aplicación.

_Evidencias del defecto:_ 

<img src="https://github.com/avargas20/parcial1-miso4208/blob/master/RedReader/Defecto_1_original.png" width="300">
<img src="https://github.com/avargas20/parcial1-miso4208/blob/master/RedReader/Defecto_1_modificada.png" width="300">

## Defecto 2

_Descripción:_ El color de la barra superior difiere en las dos versiones. En la versión original de la aplicación es rojo siendo diferente a la versión modificada en la que es morado.

_Pasos para reproducirlo:_ 

1) Ingresar a la aplicación.

_Evidencias del defecto:_ 

<img src="https://github.com/avargas20/parcial1-miso4208/blob/master/RedReader/Defecto_2_original.png" width="300">
<img src="https://github.com/avargas20/parcial1-miso4208/blob/master/RedReader/Defecto_2_modificada.png" width="300">

## Defecto 3

_Descripción:_ El texto de una de las opciones de las imágenes listadas, difiere en la dos versiones. Para la versión original es "View in External Browser" mientras que para la versión modificada es "View in MISO4208 Browser".

_Pasos para reproducirlo:_ 

1) Ingresar a la aplicación.
2) Seleccionar algún tema.
3) Hacer tap sostenido sobre alguna de las imágenes listadas.

_Evidencias del defecto:_ 

<img src="https://github.com/avargas20/parcial1-miso4208/blob/master/RedReader/Defecto_3_original.png" width="300">
<img src="https://github.com/avargas20/parcial1-miso4208/blob/master/RedReader/Defecto_3_modificada.png" width="300">

## Defecto 4

_Descripción:_ La opción Accounts tiene diferentes comportamientos en las dos versiones. En la versión original el botón Account permite ver pop-up para agregar cuentas a la app, mientras que en la versión modificada no hace ninguna acción.

_Pasos para reproducirlo:_ 

1) Ingresar a la aplicación.
2) Hacer tap en los tres puntos de la esquina superior derecha.
3) Seleccionar la opción Accounts.

_Evidencias del defecto:_ 

<img src="https://github.com/avargas20/parcial1-miso4208/blob/master/RedReader/Defecto_4_original.gif" width="300">
<img src="https://github.com/avargas20/parcial1-miso4208/blob/master/RedReader/Defecto_4_modificada.gif" width="300">

## Defecto 5

_Descripción:_ La opción Themes tiene diferentes comportamientos en las dos versiones. En la versión original el botón Themes permite ver pop-up para cambiar el tema a la app, mientras que en la versión modificada muestra un pop-up para agregar cuentasa la app.

_Pasos para reproducirlo:_ 

1) Ingresar a la aplicación.
2) Hacer tap en los tres puntos de la esquina superior derecha.
3) Seleccionar la opción Themes.

_Evidencias del defecto:_ 

<img src="https://github.com/avargas20/parcial1-miso4208/blob/master/RedReader/Defecto_5_original.gif" width="300">
<img src="https://github.com/avargas20/parcial1-miso4208/blob/master/RedReader/Defecto_5_modificada.gif" width="300">

## Defecto 6

_Descripción:_ La opción Front Page tiene diferentes comportamientos en las dos versiones. En la versión original la opción Front Page permite ver la lista Front Pages, mientras que en la versión modificada muestra la lista All Subredits.

_Pasos para reproducirlo:_ 

1) Ingresar a la aplicación.
2) Hacer tap sobre la opción Front Page.

_Evidencias del defecto:_ 

<img src="https://github.com/avargas20/parcial1-miso4208/blob/master/RedReader/Defecto_6_original.gif" width="300">
<img src="https://github.com/avargas20/parcial1-miso4208/blob/master/RedReader/Defecto_6_modificada.gif" width="300">

## Defecto 7

_Descripción:_ La opción All Subredits tiene diferentes comportamientos en las dos versiones. En la versión original la opción All Subredits permite ver la lista All Subredits, mientras que en la versión modificada muestra la lista Front Pages.

_Pasos para reproducirlo:_ 

1) Ingresar a la aplicación.
2) Hacer tap sobre la opción All Subredits.

_Evidencias del defecto:_ 

<img src="https://github.com/avargas20/parcial1-miso4208/blob/master/RedReader/Defecto_7_original.gif" width="300">
<img src="https://github.com/avargas20/parcial1-miso4208/blob/master/RedReader/Defecto_7_modificada.gif" width="300">

## Defecto 8

_Descripción:_ El texto de color rojo Subscribed Subreddits presenta diferencias entre las versiones. En la versión original el texto aparece en la pantalla principal de la aplicación, mientras que en la versión modificada no aparece.

_Pasos para reproducirlo:_ 

1) Ingresar a la aplicación.

_Evidencias del defecto:_ 

<img src="https://github.com/avargas20/parcial1-miso4208/blob/master/RedReader/Defecto_2_original.png" width="300">
<img src="https://github.com/avargas20/parcial1-miso4208/blob/master/RedReader/Defecto_2_modificada.png" width="300">

## Defecto 9

_Descripción:_ La aplicación tiene comportamientos diferentes al consultar la opción What's New. En la versión original de la aplicación muestra el resumen de los cambios de la versión, mientras que en la versión modificada la aplicación se cierra por un error.

_Pasos para reproducirlo:_ 

1) Ingresar a la aplicación.
2) Hacer tap sobre los tres puntos en la esquina superior derecha.
3) Seleccionar la opción Settings.
4) Seleccionar la opción About.
4) Seleccionar la opción What's New.

_Evidencias del defecto:_ 

<img src="https://github.com/avargas20/parcial1-miso4208/blob/master/RedReader/Defecto_9_original.gif" width="300">
<img src="https://github.com/avargas20/parcial1-miso4208/blob/master/RedReader/Defecto_9_modificada.gif" width="300">

## Defecto 10

_Descripción:_ El orden de las opciones en el menú About es diferente. En la versión original de la aplicación la opción What's New es la segunda de la lista, mientras que en la versión modificada la opción What's New es la última del listado.

_Pasos para reproducirlo:_ 

1) Ingresar a la aplicación.
2) Hacer tap sobre los tres puntos en la esquina superior derecha.
3) Seleccionar la opción Settings.
4) Seleccionar la opción About.

_Evidencias del defecto:_ 

<img src="https://github.com/avargas20/parcial1-miso4208/blob/master/RedReader/Defecto_10_original.png" width="300">
<img src="https://github.com/avargas20/parcial1-miso4208/blob/master/RedReader/Defecto_10_modificada.png" width="300">

## Conclusiones:

Los 10 errores introducidos en la aplicación fueron encontrados en diferentes lugares de la misma. Algunos de ellos fueron simples diferencias visuales y algunos funcionales. De este segundo grupo algunos simplemente cambiaron la operación de ciertas funcionalidades mientras que otros de los errores directamente hicieron que la aplicación fallara.
Dada la imposibilidad de hacer uso de la aplicación Calabash para poder realizar las pruebas en forma BDT, se recurrió a la exploración de forma manual para encontrar la mayoría de defectos.