# TP4 Observabilidad GameCloud

Repositorio de la práctica de observabilidad con la API provista, Kubernetes, Prometheus, Grafana, Loki y Alloy.

## Requisitos

- Docker Desktop, Minikube, kubectl, Helm y Bash.
- Contexto `tp4` seleccionado antes de usar kubectl o ejecutar escenarios.
- Repositorios de Helm `prometheus-community` y `grafana`.

## Instalación

Desde la raíz del repositorio:

```bash
minikube start -p tp4 --cpus 2 --memory 3072 --driver docker
kubectl config use-context tp4
kubectl create namespace observabilidad --dry-run=client -o yaml | kubectl apply -f -
kubectl create namespace gamecloud --dry-run=client -o yaml | kubectl apply -f -
minikube image build -p tp4 -t gamecloud-ranking:1.0 app/
helm upgrade --install gamecloud-ranking charts/gamecloud-ranking -n gamecloud --wait
helm upgrade --install prometheus-stack prometheus-community/kube-prometheus-stack --version 92.11.0 -n observabilidad -f observabilidad/values-kube-prometheus-stack.yaml
helm upgrade --install loki grafana/loki --version 7.5.0 -n observabilidad -f observabilidad/values-loki.yaml
helm upgrade --install alloy grafana/alloy --version 1.14.2 -n observabilidad -f observabilidad/values-alloy.yaml
```

El comando anterior crea un perfil dedicado para el TP con 3 GiB y 2 CPU. El perfil preexistente `minikube` queda preservado y detenido; Minikube no permite cambiar la memoria de un perfil existente sin recrearlo. El archivo `.wslconfig` existente asigna 6 GB y 4 procesadores y no se modificó. No ejecutes a la vez este perfil y otro clúster Docker si la máquina tiene 8 GiB de RAM.

## Acceso

En terminales separadas, con el contexto `tp4`:

```bash
kubectl port-forward -n observabilidad svc/prometheus-stack-kube-prom-prometheus 9090:9090
kubectl port-forward -n observabilidad svc/prometheus-stack-grafana 3000:80
```

Prometheus: <http://localhost:9090>. Grafana: <http://localhost:3000>.

## Escenarios

Ejecutar uno por vez desde la raíz del repositorio y esperar entre uno y dos minutos. Restablecer con `normal.sh` entre escenarios:

```bash
bash escenarios/1_errores.sh
bash escenarios/normal.sh
bash escenarios/2_latencia.sh
bash escenarios/normal.sh
bash escenarios/3_crashloop.sh
bash escenarios/normal.sh
bash escenarios/4_puerto_service.sh
bash escenarios/normal.sh
```

## Consultas del dashboard

- RPS por ruta: `sum by (ruta) (rate(http_requests_total{namespace="gamecloud"}[2m]))`
- Errores 5XX (%): `100 * sum(rate(http_requests_total{namespace="gamecloud",status=~"5.."}[5m])) / clamp_min(sum(rate(http_requests_total{namespace="gamecloud"}[5m])), 1e-9)`
- Latencia p95: `histogram_quantile(0.95, sum by (le, ruta) (rate(http_request_duration_seconds_bucket{namespace="gamecloud"}[5m])))`
- Réplicas disponibles: `sum(kube_deployment_status_replicas_available{namespace="gamecloud",deployment="gamecloud-ranking"})`
- Reinicios por pod: `sum by (pod) (increase(kube_pod_container_status_restarts_total{namespace="gamecloud",pod=~"gamecloud-ranking-.*"}[5m]))`
- CPU por pod: `sum by (pod) (rate(container_cpu_usage_seconds_total{namespace="gamecloud",pod=~"gamecloud-ranking-.*",container="api",image!=""}[5m]))`
- Memoria por pod: `sum by (pod) (container_memory_working_set_bytes{namespace="gamecloud",pod=~"gamecloud-ranking-.*",container="api"})`
- Logs de error: `{namespace="gamecloud", app="gamecloud-ranking", level="error"}`

## Archivos principales

- `charts/gamecloud-ranking/`: chart de la API y ServiceMonitor.
- `observabilidad/`: valores de los tres charts.
- `dashboards/gamecloud-dashboard.json`: dashboard exportado de Grafana.
- `capturas/`: evidencia PNG de la ejecución.
- `evidencias/`: salidas de comandos para comprobar los resultados.
- `TP4_Observabilidad_Informe.docx`: informe editable.
