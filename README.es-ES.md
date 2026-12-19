

[![progress-banner](https://app.codecrafters.io/progress/git/a1dae2f4-c33d-49ea-bfd1-d1f9cbc7b8d6)](https://app.codecrafters.io/users/AndrejAngelovski)

Este es un punto de partida para soluciones en Python del
["Build Your Own Git" Challenge](https://codecrafters.io/challenges/git).

En este desafío, crearás una pequeña implementación de Git capaz de
inicializar un repositorio, crear commits y clonar un repositorio público.
A lo largo del proceso, aprenderemos sobre el directorio `.git`, los objetos de Git (blobs,
commits, trees, etc.), los protocolos de transferencia de Git y mucho más.

**Nota**: Si estás viendo este repositorio en GitHub, dirígete a
[codecrafters.io](https://codecrafters.io) para probar el desafío.

# Superando la primera etapa

El punto de entrada para tu implementación de Git se encuentra en `app/main.py`. Estudia y
descomenta el código relevante, y sube tus cambios para superar la primera etapa:

```sh
git add .
git commit -m "pass 1st stage" # any msg
git push origin master
```

¡Eso es todo!

# Etapa 2 y posteriores

Nota: Esta sección es para la etapa 2 y las posteriores.

1. Asegúrate de tener `python` instalado localmente
1. Ejecuta `./your_git.sh` para correr tu implementación de Git, la cual está implementada en
   `app/main.py`.
1. Realiza un commit de tus cambios y ejecuta `git push origin master` para enviar tu solución
   a CodeCrafters. La salida de las pruebas se transmitirá en tiempo real a tu terminal.

# Probando localmente

Se espera que el script `your_git.sh` opere en la carpeta `.git` dentro del
directorio de trabajo actual. Si lo ejecutas dentro de la raíz de este
repositorio, podrías terminar dañando accidentalmente la carpeta `.git` de tu repositorio.

Sugerimos ejecutar `your_git.sh` en una carpeta diferente al probar localmente.
Por ejemplo:

```sh
mkdir -p /tmp/testing && cd /tmp/testing
/path/to/your/repo/your_git.sh init
```

Para facilitar esto, puedes agregar un
[alias de shell](https://shapeshed.com/unix-alias/):

```sh
alias mygit=/path/to/your/repo/your_git.sh

mkdir -p /tmp/testing && cd /tmp/testing
mygit init
```
