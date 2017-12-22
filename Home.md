### Carpeta Docs
Contiene los archivos .md, con la documentación que se genera automáticamente (a través de uso del archivo `Docs\Invoke-Build.ps1`), con los comentarios en formato [Markdown](https://en.wikipedia.org/wiki/Markdown) del módulo. Puede ejecutar el archivo `Docs\Invoke-Build.ps1` tantas veces como sea necesario para generar la documentación.

### Carpeta Functions
Contiene los archivos .ps1 que con las funciones del módulo. Se debe tener un archivo ps1 por función, y el nombre del archivo debe corresponder con el nombre de la función (sin la extensión). Por ejemplo, si tiene una función `Get-MyData`, esta función debe estar en un archivo con el nombre `Functions\Get-MyData.ps1` (la generación del instalador (más adelante), expondrá de forma automática esta función, a menos que coloque el nombre de la misma en el archivo `Private-Functions.txt`

### Carpeta Pester
Contiene los scripts que se utilizan para probar la funcionalidad del módulo.

### Carpeta Installer
Contiene los scripts que generan de forma automática el archivo contenedor del módulo (.nupkg) que se puede publicar en un repositorio de NuGet como ProGet. 

Una vez que finalice la implementación del módulo, ejecute el script `Installer\Create-Installer.ps1` para generar el archivo instalador del módulo. Este script asignará de forma dinámica un número de versión al módulo, manteniendo los valores establecidos en el archivo psd1 del módulo bajo la llave `ModuleVersion`. El script toma del archivo psd1 los valores de **Major** y **Minor** bajo la llave `ModuleVersion` y dinámicamente establece los valores de **Build** y **Revision** a partir de la fecha del sistema. Recuerde  que un número de versión está compuesto de 4 partes así: `Major.Minor.Build.Revision` [Vea System.Version](https://goo.gl/U9H3xQ). Puede ejecutar el archivo `Installer\Create-Installer.ps1` tantas veces como sea necesario para generar el instalador.

Una vez que finalice la implementación del módulo, ejecute el script `Installer\Get-FunctionsToExport.ps1` para generar el listado de las funciones que se deben exportar como públicas en el módulo [Vea Export-ModuleMember](https://goo.gl/qMH3T9). El resultado de la ejecución deberá colocarlo en el archivo psd1 del módulo bajo la clave `FunctionsToExport`. Puede enviar la salida generada directamente al portapapeles con el siguiente comando:

```powershell
.\Installer\Get-FunctionsToExport.ps1 | Out-ClipBoard
```

La salida es una lista ordenada alfabéticamente de todas las funciones que se deben exportar como públicas para el módulo, separadas por comas.

### Carpeta Resources
Contiene el archivo de recursos del módulo donde se deben colocar en formato `Key/Value` las cadenas de texto o mensajes que se mostraran al usuario como datos localizados [Vea Import-LocalizedData](https://goo.gl/hySZB4) para el idioma en que se ejecuta la sesión de PowerShell. Puede acceder a estos valores a través de la variable `$Script:Resx`

### Carpeta SQLScripts
Si el módulo se conecta a una base de datos de SQL, en esta carpeta se deben colocar los archivos con extensión .sql donde se encuentran las instrucciones de T/SQL para enviar al motor. El nombre del archivo sql debe ser el mismo que el nombre del archivo ps1 desde donde se hace uso.

### Carpeta SQLScripts\Schema
Si el módulo utiliza una base de datos de SQLite, coloque en esta carpeta los scripts de creación de objetos de la base de datos utilizando un nombre de versión valido como 01.00.00.sql. El módulo se encargará de ejecutarlos y mantener actualizado el esquema.

### Archivo Config.psd1
Deje en este archivo aquellos valores de configuración que generalmente no cambian o que no se quiere que el usuario final los modifique. La finalidad de este archivo es facilitar los cambios en la configuración del módulo a través de scripts especializados creados específicamente para cambiar estos valores. 

### Archivo Invoke-ScriptAnalyzer.ps1
Una vez que finalice la implementación del módulo, ejecute este script para validar que se hayan seguido algunas de las buenas prácticas recomendadas por la industria. Si el script arrojará Warnings o Errors, atienda a las recomendaciones de cambios. Ejecute este script tantas veces como sea necesario.

### Archivo ReleaseNotes.txt
Deje en este archivo los comentarios o notas de cambios, mejoras y correcciones que se implementan en cada versión liberada del módulo. 

### Archivo Startup.ps1
Contiene el código que se debe ejecutar tan pronto finaliza la carga del módulo. Ideal para hacer validaciones de conexiones o de archivos requeridos para el normal funcionamiento del módulo. Si deseara impedir la carga del módulo, genere una excepción en este archivo.

### Archivo Functions\Get-Configuration.ps1
Contiene el código que retorna un objeto que describe los datos de configuración del módulo. Estos datos (los que se retornan) deberían facilitar la tarea de comprender a donde se está conectando el módulo (si lo hiciera), en que carpeta están los archivos de configuración, y cualquier otra información que facilite la comprensión del tiempo de ejecución.

### Archivo Functions\Test-Configuration.ps1
Contiene el código que verifica el normal funcionamiento del módulo en tiempo de ejecución. 
