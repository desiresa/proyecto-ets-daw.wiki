<div align="justify">

# Application Requirements of Gestor DD

<div align="middle">
<img src="https://raw.githubusercontent.com/desiresa/proyecto-ets-daw/main/imagenes/logotipo.png" alt="Logotype Gestor DD"></img>
</div>

# Index
1. [Minimum requirements](#minimum-requirements) \
  1.1 [Hardware](#hardware) \
  1.2 [Software](#software) 
2. [Recommended requirements](#recommended-requirements) \
  2.1 [Hardware](#hardware-1) \
  2.2 [Software](#software-1) 
3. [Installation](#installation) \
  3.1 [Windows](#windows---) \
  3.2 [MacOS](#macos-) \
  3.3 [Linux](#linux-)

<br />

# Minimum requirements
Below are the minimum requirements to make use of the application:

### Hardware:
|         Name          |             Description                |
|-----------------------|----------------------------------------|
| Processor: 	        | 1 GHz dual-core CPU                    |
| RAM:  	        | 2 GB                                   |
| Space in Hard Drive:  | 2 GB                                   |

### Software:
|        Name          |                Description                  |                                    Version                               |
|------------------------|---------------------------------------------|------------------------------------------------------------------------- |
| Operating System       | Windows, MacOS or Linux                     | Windows 7, MacOS Catalina, Linux 9                                       |
| Java                   | JRE                                         | 8                                                                        |
| Java                   | JDK                                         | 1.8                                                                      |
| Maven                  | ---                                         | 3.8.0                                                                    |
| Database Manager       | ---                                         |
| Development Environment| Visual Studio Code, NetBeans, IntelliJ IDEA |  Visual Studio Code 1.55, NetBeans 8, IntelliJ 2021.1.3                  |

<br />

# Recommended requirements
Below are the recommended requirements to make use of the application:

### Hardware:
|         Name          |             Description                |
|-----------------------|----------------------------------------|
| Processor: 	        | 2 GHz quad-core CPU                    |
| RAM:  	        | 4 GB                                   |
| Space in Hard Drive:  | 2 GB                                   |

### Software:
|        Name          |                Description                  |                                    Version                               |
|------------------------|---------------------------------------------|------------------------------------------------------------------------- |
| Operating System       | Windows, MacOS or Linux                     | Windows 10, MacOS Big Sur, Linux 9                                       |
| Java                   | JRE                                         | 8                                                                        |
| Java                   | JDK                                         | 1.8                                                                      |
| Maven                  | ---                                         | 3.8.3                                                                    |
| Database Manager       | ---                                         |
| Development Environment| Visual Studio Code, NetBeans, IntelliJ IDEA |  Visual Studio Code 1.65, NetBeans 8 or 12.5, IntelliJ 2021.3.2                 |

<br />

# Installation
In this section, you will be provided with the steps to follow to install the program and the necessary programs in the different Operating Systems.

About the **development environments**, we can go to their download links, and install the one we want:
* Visual Studio Code: [download here](https://code.visualstudio.com/)
* Apache NetBeans 8: [download here](https://netbeans.apache.org/kb/docs/ide/overview-screencast.html)
* Apache NetBeans 12.5: [download here](https://netbeans.apache.org/download/nb125/nb125.html)
* JetBrains IntelliJ IDEA 2021.3.2: [download here](https://www.jetbrains.com/es-es/idea/download/)

<br />

## Windows   <img src="https://uxwing.com/wp-content/themes/uxwing/download/10-brands-and-social-media/windows-10.png" width="18" alt="logo windows"></img>

We will proceed to download and install Java JDK and JRE from the following [link](https://www.oracle.com/es/java/technologies/javase/javase8-archive-downloads.html#license-lightbox). In the wizard, we will click on install, leave everything by default and continue until we finish with the installation. Let's check with `java -version`:
```
java version "1.8.0_202"
Java(TM) SE Runtime Environment (build 1.8.0_202-b08)
Java HotSpot(TM) 64-Bit Server VM (build 25.202-b08, mixed mode)
```

Also, with Maven, we will go to the following [link](https://maven.apache.org/download.cgi), we will download in `.zip` format, unzip in our personal folder or in `C:\`, and add to the PATH environment variables the following:
`C:\apache-maven-3.8.3\bin` ,and we created a system variable named `MAVEN HOME` with value `C:\apache-maven-3.8.3`.

Let's check that everything has worked correctly by opening a `CMD`, and using the command `mvn -v`, it returns some lines like the following example:
```
Apache Maven 3.8.3 (ff8e977a158738155dc465c6a97ffaf31982d739)
Maven home: C:\apache-maven-3.8.3
Java version: 11.0.13, vendor: Oracle Corporation, runtime: C:\Program Files\Java\jdk-11.0.13
Default locale: es_ES, platform encoding: Cp1252
OS name: "windows 10", version: "10.0", arch: "amd64", family: "windows"
```
<br />

## MacOS <img src="https://3dwarehouse.sketchup.com/warehouse/v1.0/publiccontent/65b30036-124a-4dc9-b469-be9ebe3ffa21" width="20" alt="logo apple"></img>
We will proceed to download and install Java JDK and JRE in `.dmg` format from the following [link](https://www.oracle.com/es/java/technologies/javase/javase8-archive-downloads.html#license-lightbox). \
In the wizard, we will double click on the package icon, click next, leave everything by default and continue until we finish with the installation.
Let's check with `java -version` in a Terminal.

Also, with Maven, we will go to the following [link](https://maven.apache.org/download.cgi), we will download it in `.zip` format, unzip it in the Downloads folder and fix its permissions with the following command: `chown -R root:username Downloads/apache-maven*`.

Move the unzipped folder with superuser permissions to `/opt`. Open in a new Terminal with nano the file `.profile`, and add the following line: `export PATH=$PATH:/opt/apache-maven/bin`. Save, close, and enter the bash command, to reload the configurations made.
We check that everything worked correctly using the `mvn -v` command.

<br />

## Linux &nbsp;<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/35/Tux.svg/1200px-Tux.svg.png" width="18" alt="logo linux"></img>

We will proceed to update the repositories, and we will install the Java OpenJDK in its version 8. If we want to use another version, just change the word XX to the number of the desired version:
```
$ sudo apt-get update
$ sudo apt install openjdk-XX-jdk
```

To check the installation, in the same Terminal, we will enter the following command, which will return the installed Java version: `$ java -version`.

For Maven installation, we can use the following commands in a Terminal, the first to update our repository list and the second to proceed to install the latest available version of this open source software.
```
$ sudo apt update
$ sudo apt install maven
```

And check that it has been installed correctly with the `$ mvn -version` command.

</div>

---