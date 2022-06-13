Debido a que las aplicaciones generadas son nativas, solo se realizará el empaquetado de la versión de escritorio.

Para ello, utilizamos la tareas predefinidas de gradle. Citando [este enlace](https://github.com/JetBrains/compose-jb/tree/master/tutorials/Native_distributions_and_local_execution) en el que hay disponible un tutorial extenso para realizar la distribución en entornos nativos:

> packageUberJarForCurrentOS is used to create a single jar file, containing all dependencies for current OS. The task is available starting from the M2 release. The task expects compose.desktop.currentOS to be used as a compile/implementation/runtime dependency.

Esto quiere decir que usemos la opción de gradle "packageUberJarForCurrentOS" para generar un jar con todas las dependencias necesarias. Es importante que la dependencia compose.desktop.currentOS este bien configurada, pero la propia configuración por defecto del proyecto nos establece esto correctamente.

![image](https://user-images.githubusercontent.com/72814367/173461613-c46fbfbc-4b28-448e-9987-653d595179a1.png)

Una vez ejecutamos la tarea de gradle, obtendremos el archivo .jar para su distribución. Este esta disponible en la carpeta build de nuestro proyecto desktop.

![image](https://user-images.githubusercontent.com/72814367/173461687-e8ad50ef-9a64-4057-8319-0d48ea7b4691.png)
