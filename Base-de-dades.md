# Informació
Base de dades: mongo
Sistema: docker

# Configuració entorn
Cal executar totes les comandes com a usuari root

## Descarregar imatge mongo de repositoris de Docker
`docker pull mongo` # Descarregar imatge

## Persistència de dades
`mkdir /data/dbrubrica` 
`chown miquel /data/dbrubrica` 
`docker volume create rubricadb` 
`docker run -it -v rubricadb:/data/dbrubrica --name mongodb -d mongo` 

# Comprovació base de dades

## instal·lació client mongo
`echo "deb http://repo.mongodb.org/apt/debian buster/mongodb-org/5.0 main" > /etc/apt/sources.list.d/mongodb.list`<br/>
`curl -sSL https://www.mongodb.org/static/pgp/server-5.0.asc -o mongoserver.asc`<br/>
`gpg --no-default-keyring --keyring ./mongo_key_temp.gpg --import ./mongoserver.asc `<br/>
`gpg --no-default-keyring --keyring ./mongo_key_temp.gpg --export > ./mongoserver_key.gpg`<br/>
`mv mongoserver_key.gpg /etc/apt/trusted.gpg.d/`<br/>
`apt update`<br/>
`apt-cache search mongosh`<br/>
`apt install mongodb-mongosh`<br/>

## Connexió base de dades
`mongosh `\``docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' mongodb`\`