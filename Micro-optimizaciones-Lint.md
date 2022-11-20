Enlace para revisión de cambios en el código sugeridas por la ejecuciónde Lint:

[micro-optimizaciones](https://github.com/jorgeballeuniandes/Vinilos_Front_Mobile_MVTQN/commit/c1e9a876ea730a9f1975df24f969aadad9c79a7e)

**Resumen de cambios**

1- Cambio de android core a 1.9

2- Cambio de compileSdk de 32 a 33

3- Cambio de androidx.test.ext:junit:1.1.3 a 1.1.4

4- Cambio de androidx.test.espresso:espresso-core:3.4.0 a 3.5.0

5- Eliminación de tag redundante: android:label="@string/app_name"

6- Varias Lineas de código innecesarias eliminadas para Response en NetworkServiceAdapter para todos los métodos

7- Lint configs para el código en varias clases

8- Correción de sintaxis para navigator?.navigate(action) en artistdetail

9- Adicion de Tag ignore al icono de ic_collectors.xml -->tools:ignore="VectorRaster" />

10- Eliminación de archivos innecesarios

11- Tools ignore agregado en activity_main.xml

12- Tools ignore agregado en fragment_artist_detail.xml

13- Paso a strings xml de cadena hardcoded de fragment_artists.xml

14- Paso a strings xml de cadena hardcoded de fragment_collectors.xml

15- Eliminación de titles innecesarios del archivo strings.xml

16- Agregado en gradle.properties para favorecer compilación: android.enableJetifier=true
