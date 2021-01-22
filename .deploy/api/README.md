# API

Build and Deploy NgxApi

### Build

```bash
# build, optionally use `--no-cache`
export VERSION=2.0.4-SNAPSHOT
export DOCKER_BUILDKIT=1
docker build \
--build-arg VERSION=$VERSION \
--build-arg BUILD_DATE=$(date -u +'%Y-%m-%dT%H:%M:%SZ') \
-t jeremiasaguero0322/ngxapi -f .deploy/api/Dockerfile .

# tag
docker tag  jeremiasaguero0322/ngxapi  jeremiasaguero0322/ngxapi:$VERSION

# push
docker push jeremiasaguero0322/ngxapi:$VERSION
docker push jeremiasaguero0322/ngxapi:latest

# check
docker inspect  jeremiasaguero0322/ngxapi:$VERSION
docker image prune -f
```

### Run

```bash
# start ngxapi pod in interative mode.  Use 'Ctrl+C' to terminate pod and delete temp service.
kubectl run -it --rm ngxapi  --port 3000 --hostport=3000 --expose=true --image=jeremiasaguero0322/ngxapi:$VERSION --restart=Never --env TYPEORM_HOST=ngxdb-postgresql
kubectl port-forward ngxapi 3000:3000
#kubectl exec -it ngxapi /bin/busybox sh
kubectl exec -it ngxapi -- /bin/sh

# if you are using `docker-compose` instead of `Kubernetes`
docker-compose up api
# docker run -it --env TYPEORM_HOST=postgres -p 3000:3000  jeremiasaguero0322/ngxapi
# to see ditectory content: (as we are using scratch container, we dont have any unix commands to interact with)
docker-compose exec api node
docker-compose exec api node -e 'console.log(__dirname);'
docker-compose exec api node -e 'const fs = require('fs'); fs.readdirSync('.').forEach(file => { console.log(file);})
```

### Test

> The app will be available at http://localhost:3000

```bash
# test
curl -v -X GET \
  http://localhost:3000/ \
| jq .
```

### Deploy

1.  Create `kubeview` Service Account

```bash
kubectl create -f kubeview-service-account.yaml
```

2. Follow instructions from [manual](./manual) or [helm](./helm)
