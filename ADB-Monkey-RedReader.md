## Resultados ADB Monkey

Para estas pruebas se realizó la ejecución de diversos ciclos de pruebas Monkey con diferentes semillas, las cuales dieron resultados variados. Cada una de estas ejecuciones se realizó con la aplicación en modo anclado, para impedir que se saliera de la aplicación y diera resultados inesperados. Del mismo modo, las ejecuciones terminaban cuando se presentaba algún error que impidiera el funcionamiento de las aplicaciones.

Para ejecutar estas pruebas se utilizaron los siguientes comandos:

./adb uninstall org.quantumbadger.redreader

./adb install {ruta}/RedReader-modificada.apk

./adb shell monkey -p org.quantumbadger.redreader --pct-syskeys 0 -v 1000000

## Defecto 1

_Semilla_: 1584278138633

_Evidencias del defecto:_ 

<img src="https://github.com/avargas20/parcial1-miso4208/blob/master/RedReader/Defecto1.PNG">

## Defecto 2

_Semilla_: 1584207297371

_Evidencias del defecto:_ 

<img src="https://github.com/avargas20/parcial1-miso4208/blob/master/RedReader/Defecto2.PNG">

## Defecto 3

_Semilla_: 1584372570554

_Evidencias del defecto:_ 

<img src="https://github.com/avargas20/parcial1-miso4208/blob/master/RedReader/Defecto3.PNG">

## Defecto 4

_Semilla_: 1584330864589

_Evidencias del defecto:_ 

<img src="https://github.com/avargas20/parcial1-miso4208/blob/master/RedReader/Defecto4.PNG">

## Defecto 5

_Semilla_: 1584492503607

_Evidencias del defecto:_ 

<img src="https://github.com/avargas20/parcial1-miso4208/blob/master/RedReader/Defecto5.PNG">


## Conclusión sobre el defecto:

Estos fueron algunos de los defectos que pudieron ser identificados utilizando el ejecutor de pruebas aleatorias. Analizando el stacktrace de los mismos están relacionados con uno de los errores introducidos, ya que se presentaba un NullPointerException pues al llamar el método onResume(), el método recreateActivityNoAnimation() siempre está siendo llamado con una referencia nula a propósito, ya que se le está pasando desde la clase RefreshableActivity y por ello en la clase General, el método getIntent() siempre lanza la NullPointerException.
Este error se presenta en varios puntos de la aplicación.

Una forma para reproducir este error es seguir estos pasos:

1) Ingresar a la aplicación.
2) Hacer tap sobre los tres puntos en la esquina superior derecha.
3) Seleccionar la opción Settings.
4) Seleccionar la opción Appearance.
5) Seleccionar Navbar Colour.
6) Seleccionar cualquier opción.
7) Seleccionar Back.