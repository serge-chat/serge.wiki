## Docker Compose example

You can deploy server using just docker-compose, with lets encrypt configured on your host (Domain required).

1. Add a new container with traefik configured, which will host web traffic on ports :80 and :443

Replace DOMAIN.COM... with appropriate domain name you have which is associated to your IP address in DNS.

Following examples will configure CHAT.DOMAIN.COM to server serge traffic.

```yml
  traefik:
    container_name: traefik
    image: "traefik:latest"
    command:
      - --entrypoints.web.address=:80
      - --entrypoints.websecure.address=:443
      - --entrypoints.web.http.redirections.entrypoint.to=websecure
      - --entrypoints.web.http.redirections.entrypoint.scheme=https
      - --providers.docker=true
      - --providers.docker.exposedByDefault=false
      - --api
      - --api.insecure=true
      - --certificatesresolvers.leresolver.acme.httpchallenge=true
      - --certificatesresolvers.leresolver.acme.email=hello@DOMAIN.COM
      - --certificatesresolvers.leresolver.acme.storage=/data/acme.json
      - --certificatesresolvers.leresolver.acme.httpchallenge.entrypoint=web
      - --log.level=WARN
    network_mode: "host" 
    ports:
      - "80:80"
      - "443:443"
      - "127.0.0.1:8080:8080"
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock:ro"
      - "/home/ubuntu/traefik-data/:/data"
    labels:
      - "traefik.http.routers.http-catchall.rule=hostregexp(`{host:.+}`)"
      - "traefik.http.routers.http-catchall.entrypoints=web"
      - "traefik.http.routers.http-catchall.middlewares=redirect-to-https"
      - "traefik.http.middlewares.redirect-to-https.redirectscheme.scheme=https"
      - "traefik.http.routers.localhost.rule=Host(`host.DOMAIN.COM`)"
      - "traefik.http.routers.localhost.tls.certresolver=leresolver"
      - "traefik.http.services.localhost.loadbalancer.server.port=3000"
```


2. To `serge` container, add labels so traefik will do reverse proxy for it

```yml
....
    ports:
      - "8008:8008"
    labels:
      # Traefik uses labels for container to add it to configuration
      - "traefik.enable=true"
      - "traefik.http.services.jitsu.loadbalancer.server.port=8008"
      - "traefik.http.routers.jitsu.rule=Host(`CHAT.DOMAIN.COM`)"
      - "traefik.http.routers.jitsu.tls.certresolver=leresolver"
      - "traefik.http.routers.jitsu.entrypoints=websecure"
....
```

## Kubernetes example

Here is the manifest for a deployment:

```
---
apiVersion: v1
kind: Service
metadata:
  labels:
    app: serge
  name: serge
  namespace: serge-ai
spec:
  ports:
    - name: "8008"
      port: 8008
      targetPort: 8008
    - name: "9124"
      port: 9124
      targetPort: 9124
  selector:
    app: serge
status:
  loadBalancer: {}
---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: serge
  name: serge
  namespace: serge-ai
spec:
  replicas: 1
  selector:
    matchLabels:
      app: serge
  template:
    metadata:
      labels:
        app: serge
    spec:
      containers:
        - image: $(DOCKER_IMAGE)
          name: serge
          ports:
            - containerPort: 8008
            - containerPort: 9124
          resources: {}
          volumeMounts:
            - mountPath: /data/db
              name: datadb
            - mountPath: /usr/src/app/weights
              name: weights
      restartPolicy: Always
      volumes:
        - name: datadb
          persistentVolumeClaim:
            claimName: datadb
        - name: weights
          persistentVolumeClaim:
            claimName: weights
status: {}
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  labels:
    app: serge
  name: weights
  namespace: serge-ai
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 64Gi
status: {}
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  labels:
    app: serge
  name: datadb
  namespace: serge-ai
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 16Gi
status: {}
```

You might need to edit the target in web/vite.config.ts as follow:

```
import { sveltekit } from "@sveltejs/kit/vite";
import { defineConfig } from "vite";

export default defineConfig({
  plugins: [sveltekit()],
  server: {
    proxy: {
      "/api": {
        target: "http://serge:9124/",
        changeOrigin: true,
        secure: false,
        rewrite: (path) => path.replace(/^\/api/u, ""),
      },
    },
  },
});
```

You can now deploy Serge using the following commands:

```
kubectl create ns serge-ai
kubectl apply -f manifest.yaml

kubectl exec -it $PODNAME -n serge-ai python3 /usr/src/app/api/utils/download.py tokenizer 7B
```