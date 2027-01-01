# DevOps Infrastructure Starter

A reusable DevOps infrastructure starter template designed to provide a foundation for building and managing modern infrastructure.

## Current Features

- **Docker Compose** — container orchestration for local infrastructure.
- **Prometheus** — metrics collection and monitoring.
- **Grafana** — metrics visualization and dashboards.
- **Node Exporter** — host system metrics collection.
- **Grafana Provisioning** — automatic datasource and dashboard configuration.

## Planned Features

- **Nginx** — reverse proxy and web server configuration.
- **Kubernetes** — container orchestration and deployment manifests.
- **Terraform** — Infrastructure as Code.
- **GitHub Actions** — CI/CD automation.

## Project Structure

```text
.
├── .github/
│   └── workflows/
├── docker/
│   └── nginx/
├── kubernetes/
├── monitoring/
│   ├── grafana/
│   └── prometheus/
├── terraform/
├── compose.yaml
└── README.md
```

## Getting Started

### Prerequisites

- Docker
- Docker Compose

### Run the monitoring stack

```bash
git clone https://github.com/IvankriperUA/devops-infrastructure-starter.git
cd devops-infrastructure-starter
docker compose up -d
```

### Access services

| Service | URL |
|---|---|
| Prometheus | http://localhost:9091 |
| Grafana | http://localhost:3001 |

## Project Status

**In development.**

The monitoring stack is currently implemented. Additional infrastructure components will be added incrementally.

## License

MIT
