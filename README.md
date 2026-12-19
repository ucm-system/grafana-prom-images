# grafana-prom-images

Offline Docker image archives for Grafana and Prometheus, published as GitHub Releases with both `linux/amd64` and `linux/arm64` tarballs per release.

## Releases

| Release | Image | Architectures |
|---|---|---|
| [Grafana 8.5.27](https://github.com/ucm-system/grafana-prom-images/releases/tag/grafana-8.5.27) | `grafana/grafana:8.5.27` | amd64, arm64 |
| [Grafana 11.2.2](https://github.com/ucm-system/grafana-prom-images/releases/tag/grafana-11.2.2) | `grafana/grafana:11.2.2` | amd64, arm64 |
| [Grafana 13.4.0](https://github.com/ucm-system/grafana-prom-images/releases/tag/grafana-13.4.0) | `grafana/grafana:13.4.0` | amd64, arm64 |
| [Prometheus v2.55.1](https://github.com/ucm-system/grafana-prom-images/releases/tag/prometheus-v2.55.1) | `prom/prometheus:v2.55.1` | amd64, arm64 |
| [Prometheus v3.17.0](https://github.com/ucm-system/grafana-prom-images/releases/tag/prometheus-v3.17.0) | `prom/prometheus:v3.17.0` | amd64, arm64 |

## Usage

Choose the asset matching the server architecture (`amd64` for x86_64, `arm64` for aarch64), then load it:

```sh
docker load -i grafana-8.5.27-amd64.tar
docker run -d --name=grafana -p 3000:3000 grafana/grafana:8.5.27
```

The tarballs are `docker save`-compatible offline image archives. Each release body lists the SHA-256 of every asset.
