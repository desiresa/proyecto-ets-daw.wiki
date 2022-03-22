# Requisitos de la aplicación de Gestor DD

<div align="middle">
<img src="https://raw.githubusercontent.com/desiresa/proyecto-ets-daw/main/imagenes/logotipo.png" alt="Logotipo Gestor DD"></img>
</div>

## Índice
1. [Requisitos mínimos](#requisitos-mínimos) \
  1.1 [Hardware](#hardware) \
  1.2 [Software](#software) 
2. [Requisitos recomendados](#requisitos-recomendados) \
  2.1 [Hardware](#hardware-1) \
  2.2 [Software](#software-1) 
3. [Instalación](#instalación) \
  3.1 [Windows](#windows---) \
  3.2 [MacOS](#macos-) \
  3.3 [Linux](#linux-)

## Requisitos mínimos
A continuación se detallan los requisitos mínimos para hacer uso de la aplicación:

### Hardware:
|         Nombre        |             Descripción                |
|-----------------------|----------------------------------------|
| Procesador: 	        | CPU de doble núcleo a 1 GHz            |
| RAM:  	        | 2 GB                                   |
| Espacio en disco duro:| 2 GB                                   |

### Software:
|        Nombre          |                Descripción                  |                                    Versión                               |
|------------------------|---------------------------------------------|------------------------------------------------------------------------- |
| Sistema Operativo      | Windows, MacOS o Linux                      | Windows 7, MacOS Catalina, Linux 9                                       |
| Java                   | JRE                                         | 8                                                                        |
| Java                   | JDK                                         | 1.8                                                                      |
| Maven                  | ---                                         | 3.8.0                                                                    |
| Base de Datos          | ---                                         |
| Entorno de Desarrollo  | Visual Studio Code, NetBeans, IntelliJ IDEA |  Visual Studio Code 1.55, NetBeans 8, IntelliJ 2021.1.3                  |

<br />

## Requisitos recomendados
A continuación se detallan los requisitos recomendados para hacer uso de la aplicación:

### Hardware:
|         Nombre        |             Descripción              |
|-----------------------|--------------------------------------|
| Procesador: 	        | CPU de cuádruple núcleo a 2 GHz      |
| RAM:  	        | 4 GB                                 |
| Espacio en disco duro:| 2 GB                                 |

### Software:
|        Nombre          |                Descripción                  |                                    Versión                               |
|------------------------|---------------------------------------------|------------------------------------------------------------------------- |
| Sistema Operativo      | Windows, MacOS o Linux                      | Windows 10, MacOS Big Sur, Linux 9                                       |
| Java                   | JRE                                         | 8                                                                        |
| Java                   | JDK                                         | 1.8                                                                      |
| Maven                  | ---                                         | 3.8.3                                                                    |
| Base de Datos          | ---                                         |
| Entorno de Desarrollo  | Visual Studio Code, NetBeans, IntelliJ IDEA | Visual Studio Code 1.65, NetBeans 8 o 12.5, IntelliJ 2021.3.2            |

<br />

# Instalación
En este apartado, se te facilitarán los pasos a seguir para instalar el programa y los programas necesarios en los diferentes Sistemas Operativos. 

En lo que respecta a los **entornos de desarollo**, podemos acudir a sus enlaces de descarga, e instalar el que deseemos: 
* Visual Studio Code: [descargar aquí](https://code.visualstudio.com/)
* Apache NetBeans 8: [descargar aquí](https://netbeans.apache.org/kb/docs/ide/overview-screencast.html)
* Apache NetBeans 12.5: [descargar aquí](https://netbeans.apache.org/download/nb125/nb125.html)
* JetBrains IntelliJ IDEA 2021.3.2: [descargar aquí](https://www.jetbrains.com/es-es/idea/download/)

<br />

## Windows   <img src="https://uxwing.com/wp-content/themes/uxwing/download/10-brands-and-social-media/windows-10.png" width="18" alt="logo windows"></img>

Procederemos a descargar e instalar Java JDK y JRE desde el siguiente [enlace](https://www.oracle.com/es/java/technologies/javase/javase8-archive-downloads.html#license-lightbox). En el asistente, haremos clic en instalar, dejamos todo por defecto y continuamos hasta finalizar con la instalación. Comprobamos con `java -version`:
```
java version "1.8.0_202"
Java(TM) SE Runtime Environment (build 1.8.0_202-b08)
Java HotSpot(TM) 64-Bit Server VM (build 25.202-b08, mixed mode)
```

Asímismo, con Maven, iremos al siguiente [enlace](https://maven.apache.org/download.cgi), descargaremos en formato .zip, descomprimimos en nuestra carpeta personal o en `C:\`, y añadimos a las variables de entorno PATH lo siguiente:
`C:\apache-maven-3.8.3\bin` , y creamos una variable del sistema con nombre `MAVEN_HOME` y con valor `C:\apache-maven-3.8.3`. 

Comprobamos que ha funcionado todo correctamente abriendo un `CMD`, y usando el comando `mvn -v`, nos devuelve unas líneas como las siguientes:
```
Apache Maven 3.8.3 (ff8e977a158738155dc465c6a97ffaf31982d739)
Maven home: C:\apache-maven-3.8.3
Java version: 11.0.13, vendor: Oracle Corporation, runtime: C:\Program Files\Java\jdk-11.0.13
Default locale: es_ES, platform encoding: Cp1252
OS name: "windows 10", version: "10.0", arch: "amd64", family: "windows"
```
<br />

## MacOS <img src="https://3dwarehouse.sketchup.com/warehouse/v1.0/publiccontent/65b30036-124a-4dc9-b469-be9ebe3ffa21" width="20" alt="logo apple"></img>
Procederemos a descargar e instalar Java JDK y JRE en formato `.dmg` desde el siguiente [enlace](https://www.oracle.com/es/java/technologies/javase/javase8-archive-downloads.html#license-lightbox). \
En el asistente, haremos doble clic en el icono del paquete, siguiente, dejamos todo por defecto y continuamos hasta finalizar con la instalación. 
Comprobamos con `java -version` en un Terminal.

Asímismo, con Maven, iremos al siguiente [enlace](https://maven.apache.org/download.cgi), lo descargaremos en formato .zip, descomprimimos en la carpeta Descargas y arreglamos sus permisos con el siguiente comando: `chown -R root:nombredetuusuario Downloads/apache-maven*`.

Movemos la carpeta descomprimida con permisos de superusuario a `/opt`. Abrimos en una nueva Terminal con nano el fichero `.profile`, y añadimos la siguiente línea: `export PATH=$PATH:/opt/apache-maven/bin`. Guardamos, cerramos, e introducimos el comando bash, para recargar las configuraciones realizadas.

Comprobamos que ha funcionado todo correctamente usando el comando `mvn -v`.

<br />

## Linux &nbsp;<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/35/Tux.svg/1200px-Tux.svg.png" width="18" alt="logo linux"></img>

Procederemos a actualizar los repositorios, e instalaremos el Java OpenJDK en su versión 8. Si queremos usar otra versión, basta con cambiar la palabra XX por el número de la versión deseada:
```
$ sudo apt-get update
$ sudo apt install openjdk-XX-jdk
```

Para comprobar la instalación, en la misma Terminal, introduciremos el siguiente comando, que nos devolverá la versión de Java instalada: `$ java -version`.

Para la instalación de Maven, podemos hacer uso de los siguientes comandos en un Terminal, el primero para actualizar nuestra lista de repositorios y el segundo para proceder a instalar la última versión disponible de este software de código abierto.
```
$ sudo apt update
$ sudo apt install maven
```

Y comprobamos que se ha instalado correctamente con el comando `$ mvn -version`.

<br />

---