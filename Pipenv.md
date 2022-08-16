# Introducción a los entornos Pipenv
Para instalar pipenv se utiliza el siguiente comando.
```
   $ sudo pip install pipenv
```

### Cinco claves principales para utilizar pipenv
1. Crear un entorno. Este entorno será único para un proyecto en especifico.
```
   $ python3 --version
   $ pipenv --python 3.8
```
2. Listar los paquetes instalados se utiliza el comando:
```
   $ pipenv graph
```
3. Instalar un paquete como pipenv
```
   $ pipenv install numpy
```
4. Desinstalar un paquete como pipenv
```
   $ pipenv uninstall numpy
```
5. Borrar un entorno en pipenv
```
   $ pipenv --rm 
```
Si se cambia de nombre el proyecto el ambiente queda inservible por que esta ligado al nombre de la carpeta que lo contiente