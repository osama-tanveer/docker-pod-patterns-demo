# docker-pod-patterns-demo

I built this to understand init containers and sidecar containers. Both come from Kubernetes, but I wanted to see them run on my laptop with plain Docker Compose before working with real Pods.

A Kubernetes Pod is a group of containers that share storage and a network. Compose can mimic that with shared volumes and `network_mode: "service:<name>"`, so that's what this project does.

## What's in it

There are four services in `docker-compose.yml`.

`init-content` is the init container. It writes an `index.html` into a shared volume, waits a few seconds so the ordering is easy to see, and exits.

`app` is the main container, an nginx server. It uses `depends_on` with `condition: service_completed_successfully`, so it only starts after the init container exits with code 0. It serves the page from the shared volume and writes its access log to a second shared volume.

`log-shipper` is a sidecar. It mounts the log volume read-only and tails nginx's `access.log`, printing each line with a prefix. In a real setup this would send logs to something like Loki or Elasticsearch.

`health-checker` is another sidecar. It shares the app's network namespace through `network_mode: "service:app"`, so it can call nginx at `localhost:80`, the same way containers inside one Pod reach each other.

"Helper container" is the general name for any of these supporting containers. Kubernetes has no separate field for helpers. Init containers go under `initContainers:` and sidecars go under `containers:` next to the main app.

## Running it

```bash
docker compose up -d
docker compose ps -a
```

`init-content` should show `Exited (0)` and the other three should be up.

Watch the sidecars:

```bash
docker compose logs -f log-shipper health-checker
```

Then open http://localhost:8080. Your request shows up in the `log-shipper` output next to the health checker's own requests.

Clean up:

```bash
docker compose down -v
```

## One thing that tripped me up

The official nginx image ships `/var/log/nginx/access.log` as a symlink to `/dev/stdout`. When Docker mounts an empty named volume, it copies the image's files into it, symlink included, so nginx kept logging to stdout and the sidecar saw nothing. Setting `nocopy: true` on the volume mount fixed it.
