# Flask Helm Chart

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Helm](https://img.shields.io/badge/helm-v3-blue)](https://helm.sh/)

A Helm chart for deploying a Flask web application with MySQL and Redis on Kubernetes.

## Prerequisites

- Kubernetes 1.16+
- Helm 3.0+

## Installing the Chart

To install the chart with the release name 'my-flask' :

```bash
# If you have the chart locally
helm install my-flask ./flask-app-chart --set mysql.password=yourpassword
```
## Project Structure
```text
.
├── charts
├── templates
│   ├── deployment.yaml
│   ├── NOTES.txt
│   ├── secret.yaml
│   └── service.yaml
├── Chart.yaml
├── README.md
└── values.yaml
```

## Parameters
The following table lists the configurable parameters of the chart and their default values
|Parameter          |Description                         |Default      |
|-------------------|------------------------------------|-------------|
|replicaCount       |Number of replicas                  |1            |
|image.repository   |Flask image repository              |myapp-flask  |
|image.tag           |Image tag                           |latest       |
|image.pullPolicy   |Image pull policy                   |IfNotPresent |
|service.type       |Kubernetes Service type             |NodePort     |
|service.port       |Service port                        |80           |
|service.targetPort |Container port                      |8080         |
|mysql.host         |MySQL service hostname              |mysql-service|
|mysql.port         |MySQL port                          |3306         |
|mysql.user         |MySQL user                          |root         |
|mysql.database     |Database name                       |shop         |
|mysql.password     |MySQL password (required)           |""           |
|redis.host         |Redis service hostname              |redis-service|
|redis.port         |Redis port                          |6379         |
|resources          |CPU/Memory resource requests/limits |{}           |

Specify each parameter using the --set key=value argument to helm install or provide a custom values.yaml file

## Example
```bash
# Install with a custom password
helm install my-flask ./flask-app-chart --set mysql.password=secret123

# Override the image tag
helm install my-flask ./flask-app-chart --set image.tag=v2.0.0
```

## Uninstalling
To uninstall/delete the my-flask release:
```bash
helm uninstall my-flask
```

## License
MIT

## References

- This chart was built with reference to [Helm's official documentation](https://helm.sh/docs/).
- The Flask applilcation image is built from [python:3.120slim](https://hub.docker.com/_/python).

## Contributing
Issues and PRs are welcome

