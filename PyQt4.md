# Cómo instalar PyQt

* [Windows](#windows)
* [OSX](#OSX)
* [GNU/Linux](#gnulinux)

## Windows

#### Descarga

1. Ir a la página de descarga de PyQt4 [en este link](http://www.riverbankcomputing.com/software/pyqt/download)

2. Encontrarás varias opciones de decarga. Debes elegir:
    * El primer instalador **Windows 64 bit** de la lista, si instalaste una versión de 64 bits de Python
    * El primer instalador **Windows 32 bit** de la lista, si instalaste una de 32 bits.  

![alt text][step2]

#### Instalación

Al abrir el instalador verás esta pantalla. Haz clic en Next.

![alt text][step5]

Debes leer y aceptar los términos de uso.

![alt text][step6]

Marca todas las opciones. Después haz clic en Next.

![alt text][step7]

**En este punto debes revisar en qué carpeta tienes instalado Python**. Muchas veces la sugerencia que te entrega el instalador es correcta, pero siempre es mejor verificar. Cuando lo hayas hecho, clic en Install.

![alt text][step8]

Debes esperar hasta que se complete el proceso.

![alt text][step9]

Haz clic en Finish para terminar.

![alt text][step10]


[step1]: https://raw.githubusercontent.com/jecastro1/syllabus/master/Images/PyQt/1.jpg "Etapa 1"
[step2]: https://raw.githubusercontent.com/jecastro1/syllabus/master/Images/PyQt/2.jpg "Etapa 2"
[step3]: https://raw.githubusercontent.com/jecastro1/syllabus/master/Images/PyQt/3.jpg "Etapa 3"
[step4]: https://raw.githubusercontent.com/jecastro1/syllabus/master/Images/PyQt/4.jpg "Etapa 4"
[step5]: https://raw.githubusercontent.com/jecastro1/syllabus/master/Images/PyQt/7.PNG "Etapa 5"
[step6]: https://raw.githubusercontent.com/jecastro1/syllabus/master/Images/PyQt/8.PNG "Etapa 6"
[step7]: https://raw.githubusercontent.com/jecastro1/syllabus/master/Images/PyQt/9.PNG "Etapa 7"
[step8]: https://raw.githubusercontent.com/jecastro1/syllabus/master/Images/PyQt/10.PNG "Etapa 8"
[step9]: https://raw.githubusercontent.com/jecastro1/syllabus/master/Images/PyQt/11.PNG "Etapa 9"
[step10]: https://raw.githubusercontent.com/jecastro1/syllabus/master/Images/PyQt/12.PNG "Etapa 10"

## OSX

### [Homebrew](http://brew.sh/)

Primero instalamos [Homebrew](http://brew.sh/)
```shell
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Luego instalamos lo que necesitamos con el comando `brew`:
```shell
brew install python3
brew install sip --with-python3
brew install pyqt --with-python3
```

Dejamos a `Python3` de `brew` como nuestro intérprete por defecto:
```shell
brew link --overwrite python3
```

## GNU/Linux

En este caso depende de la distribución.

* [Ubuntu](#ubuntu)

### Ubuntu

```sudo apt-get install python-qt4```