**Guia** 

Clonar el repositorio

git clone https://github.com/BraulioVazquez/fbcmd4j_final
Importar a Eclipse

Dar clic en File -> Import -> Existing Projects into Workspace.
Seleccionar la carpeta raíz donde se clonó el proyecto.
Configuración de las propiedades
Dentro del archivo fbcmd4j.properties se puede modificar la configuración de la conexión al API de Facebook

oauth.appId Id de la aplicación, generado por Facebook.
oauth.appSecret Clave secreta de la aplicación, generado por Facebook.
oauth.permissions Permisos que necesita la aplicación para acceder a cierta información de Facebook.
oauth.accessToken Token de acceso del usuario.
Exportar .jar

Dar clic derecho al proyecto en Eclipse.
Seleccionar Export -> Runnable JAR file.
Ejecutar .jar

Abrir la carpeta bin.
Abrir la terminal (utilizar privilegios de administrador en Windows).
Navegar a la carpeta fbcmd4j/bin donde se encuentra el archivo fbcmd4j.jar.
Ejecutar el comando java -jar fbcmd4j.jar.