```bash
export DOCKER_DEFAULT_PLATFORM=linux/amd64
docker compose up --build
docker tag pixi-app insecureapps/pixi-app:latest
docker tag deadrobots/pixi:datastore insecureapps/pixi-datastore:latest

docker push insecureapps/pixi-app:latest
docker push insecureapps/pixi-datastore:latest
```