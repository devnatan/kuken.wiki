# Installation
Below you will see the requirements and steps for installing ONLY the Katan server.\
CLI and Web Server modules are bundled together with the Katan server, so there will be steps on how to configure them.

## Contents
* [Requirements](#requirements)
  * [Java 1.8+](#java)
  * [Docker](#docker)
  * [Cryptography](#cryptography)
* [Getting started](#getting-started)
  * [Downloading](#downloading)
  * [Starting Katan](#starting-katan)

## Requirements
### Java
The server was developed using the [Kotlin](https://kotlinlang.org) programming language that compiles for the java virtual machine.\
So, to run Katan you need to have [Java](https://www.java.com) installed on your machine. Follow the Java [installation instructions](https://java.com/en/download/help/index_installing.html) to proceed.

### Docker
[Docker](https://www.docker.com) is a set of platform-as-a-service products that use operating system-level virtualization to deliver software\
in packages called containers. Katan makes managing these containers easy and fast, dynamically and without complications.\
The servers you create through Katan run in isolated containers that Docker provides.

### Cryptography
Katan offers several encryption options so that whoever is using it knows what is the best possible option for him in particular and can change it whenever he wants.\
However, not all cryptographic libraries can be compiled with Katan, such as: [Argon2](https://github.com/P-H-C/phc-winner-argon2)

So, if you plan on using some kind of native encryption library that is supported by Katan,\
make sure it can be loaded on your machine. Otherwise Katan will display a fatal level error at startup and will not turn on.

> **TIP:** the hash used for encryption can be changed in the configuration.
```hocon
security {
    crypto {
        hash = Argon2
    }
}
```

## Getting started
### Downloading
You can get a version of the Katan server from the Github [releases](https://github.com/KatanPanel/Katan/releases) tab.

### Starting Katan
After downloading the .jar file, place it in a folder and create a .sh (on Linux) or .bat (on Windows) file to start Katan.
```sh
java -Dkatan.environment=dev -jar Katan-version-all.jar
```

Change the way in which Katan will run through the `katan.environment` property.\
You can see the list of valid values for the property [here](https://github.com/KatanPanel/Katan/blob/master/api/src/main/kotlin/me/devnatan/katan/api/Environment.kt).