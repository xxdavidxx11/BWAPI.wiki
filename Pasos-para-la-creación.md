# Tópicos Inteligencia Artificial 

## Características de la Computadora

* Marca: Asus
* Serie: X541U
* CPU: Intel Core i5-6198DU, up to 2.8GHz
* Memoria: 4Gb
* Disco Duro: 500Gb
* Sistema Operativo: Windows
* Tarjeta de Video: NVIDIA GEFORCE 920MX

## Pre requisitos 

1. Descargar Visual Studio 2013 Ultimate update 5 [Link de Descarga](https://go.microsoft.com/fwlink/?LinkId=532506&clcid=0x409)
2. Descargar Starcraft Brood War versión 1.16.1 [Link de Descarga](http://files.theabyss.ru/sc/starcraft.zip)
3. Descargar BWAPI 4.1.2 [Link de Descarga](https://github.com/bwapi/bwapi/releases/download/v4.1.2/BWAPI_412_Setup.exe)
4. Descargar BWTA 2.2 [Link de Descarga](https://bitbucket.org/auriarte/bwta2/downloads/BWTAlib_2.2.7z)

## Pasos para la Instalación 

1. Instalar Visual Studio 2013 Ultimate update 5
2. Instalar Starcraft 1.16.1
  * Descomprimir el archivo starcraft.zip donde desee.
  * Ejecutar como administrador el archivo SETUP:EXE
  * Abrir la aplicación para ver que este instalado correctamente 
3. Instalar BWAPI
  * Instalar BWAPI_412_Setup.exe como Administrador (Ejem: c:librerias\)
  * Tener en cuenta que reconoce la version de Starcraft Predeterminada
  * Seguir los pasos de instalacion
4. Instalar BWTA
  * Descomprimir el archivo BWTAlib_2.2.7z (Ejem: c:librerias\)
  * Se genera 3 carpetas (include,lib y windows)
  * Abrimos la carpeta windows y encontraremos dos archivos .dll, los copiamos en c:windows

## Pasos de Configuracion
1. Configurar BWAPI
* Ingresamos a variables de Entorno
* Creamos la Variable BWAPI_DIR en la direccion colocamos donde instalamos BWAPI

2. Configurar BWTA

* Ingresamos a variables de Entorno
* Creamos la Variable BWAPI_DIR en la direccion colocamos donde instalamos BWAPI

![Variable de Entorno](https://github.com/davechurchill/ualbertabot/wiki/images/environment.jpg)

