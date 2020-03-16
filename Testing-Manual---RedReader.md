## Resultados Testing Manual

Para estas pruebas se realizó un análisis estático de código, como sería un Code Review.
A partir de las diferencias encontradas, se enfocaron las pruebas en los comportamientos particulares afectados por los cambios, encontrando las diferencias esperadas.

## Defecto 1

_Descripción:_ El texto del pop-up de Log In difiere en las dos versiones. Para la versión original el texto es "You are not currently logged in. You can access the account list by selecting Accounts from the menu.", mientras que para la versión modificada el texto es "You are not currently logged in. You can access the account list by selecting MISO4208 from the menu.".

_Pasos para reproducirlo:_ 

1) Instalar la aplicación.
2) Ingresar a la aplicación.

_Evidencias del defecto:_ 

Versión original:
<img src="https://github.com/avargas20/parcial1-miso4208/blob/master/RedReader/Defecto_1_original.png" width="300">
Versión modificada:
<img src="https://github.com/avargas20/parcial1-miso4208/blob/master/RedReader/Defecto_1_modificada.png" width="300">