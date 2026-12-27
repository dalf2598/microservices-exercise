<h1 align="center"> Ejericio de Microservicios </h1>

## Correr el proyecto

- Clona el repositorio
```bash
git clone https://github.com/dalf2598/microservices-exercise.git
```
- Instala Docker Desktop. Puedes descargarlo desde este [link](https://www.docker.com/products/docker-desktop/)
- Abre un terminal, navega al folder donde esta el proyecto y usa este comando
```bash
docker compose -p microservices up -d
```

## Probar Enpoints

- Instalar Postman. Puedes descargarlo desde este [link](https://www.postman.com/downloads/)
- El archivo `Microservices.postman_collection.json` es una coleccion que puedes importar en Postman. Esta coleccion contiene todos los endpoints disponibles
- Recuerda que no es necesario usar Postman, simplemente es el metodo que recomiendo

## Notas
Spring Boot version: `4.2.1`
JDK version: `22.0.2` 
