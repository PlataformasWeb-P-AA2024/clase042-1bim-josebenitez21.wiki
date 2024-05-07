Para instalar CouchDB tenemos algunas maneras de realizarlo, como por ejemplo:
## Instalación directa en el sistema
Seguiremos los siguientes pasos insertando estos comandos en el siguiente orden dentro de la terminal de ubuntu:

1. sudo apt update && sudo apt upgrade -y
2.curl https://couchdb.apache.org/repo/keys.asc | gpg --dearmor | sudo tee /usr/share/keyrings/couchdb-archive-keyring.gpg >/dev/null 2>&1
3. echo "deb [signed-by=/usr/share/keyrings/couchdb-archive-keyring.gpg] https://apache.jfrog.io/artifactory/couchdb-deb/ jammy main" | sudo tee /etc/apt/sources.list.d/couchdb.list >/dev/null
4. sudo apt update
5. sudo apt install -y couchdb
6. Nos aparece unas ventanas y continuamos con aceptar en todas.
7. Seleccionamos standalone y aceptar.
8. Configuramos nuestra contraseña y listo.

