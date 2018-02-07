**Instrucciones y comandos interesantes a utilizar:**

git clone {dirección del repositorio}

git add . {para empaquetar el proyecto}

git commit -m "mensaje del commit"

git push origin {rama a la que hacer push, ejs. master o modulo1Tania}

Para trabajar sobre rama y no sobre master

git checkout {nombre de rama, ej: modulo1Tania desde dentro de la carpeta clonada}

**Aplicaciones externas:** 

Entorno visual para utilizar Git (GitKraken)

**Correcciones de errores que nos van apareciendo:**

Error al importar con Maven que da errores por no encontrar una librería concreta. Hay que borrar los .jar que den errores para que maven los vuelva a importar, (mejor desde línea de comandos haciendo mvn compile desde la carpeta del proyecto)