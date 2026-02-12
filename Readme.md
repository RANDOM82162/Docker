# Documentacion

- Version instalada de docker
```docker --version```

- Ver la informacion general de docker
```docker info```

## Imagen
- Descargar una imagen
```docker pull [nombre imagen : version]```
``` docker pull mysql:8.0```

- Ver el listado de imagenes
```docker images```

- Eliminar una imagen
```docker rmi [nombre/id]```
```docker rmi mysql```

- Construir una imagen desde un Dockerfile
```docker build -t [nombre] [ubicacion]```
```docker build -t mi_imagen [ubicacion]```

##  Contenedores

- Crear y ejecutar un contenedor
```docker run -d --name [nombre contenedor] -p [host:contenedor] [nombre imagen]```

```docker run -d --name mi_contenedor -p 3000:3306 mysql:8.0```

- Listar contenedores en ejecucion
```docker ps```

- Listar contenedores
```docker ps -a```

- Detener un contenedor
```docker stop [nombre/id]```
```docker stop mi_contenedor```

- Eliminar un contendor (detenido)
```docker rm [nombre/id]```

- Eliminar forzando su detencion
```docker rm -f [nombre/id]```

- Iniciar un contenedor
```docker start [nombre/id]```

- Reinicar un contendor
```docker restart [nombre/id]```

- Elimina imagenes contenedores sin usar
```docker system prune```

- Limpia TODO lo que no se esta usando
```docker ```

# Docker compose

- Levantar servicios definidos en el docker-compose.yml
```docker compose up -d```

- Detener servicios
```docker compose down```

git init

git add .

git commit -m "initial"

git branch -M main

git remote add origin https://github.com/RANDOM82162/Docker.git

git push -u origin main



cd app

docker build -t mi_app:1.0 .

images mi_app

docker images

