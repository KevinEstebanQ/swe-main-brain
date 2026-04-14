[[SM Tools]]
1. Monitor servers, VM's and DB's
2. tracks and reports system health, appl behavior and predictions

## Cycle
1. automatic discovery of services, manually defines targeted services to monitor
2. sends HTTP requests from HTTP/HTTPS endpoints
3. metrics, unique ids and timestamps get pulled
4. data is collected and organized in a stim-series database
5. we can view tata in dashboards with prom and use it to send alerts to Alert Manager

## using Prometheus
1. Pull the Docker image
```
docker pull bitnami/prometheus:latest
```
2. it is advisable to run a docker network to run the containers
```
docker network create monitor
```
3. after running all of your containers in the network, create a Prometheus file for configuration
```yml
# my global config
global:
  scrape_interval: 15s # Set the scrape interval to every 15 seconds. The default is every 1 minute.

scrape_configs:
  - job_name: 'node'
    static_configs:
      - targets: ['node-exporter1:9100']
        labels:
          group: 'monitoring_node_ex1'
      - targets: ['node-exporter2:9100']
        labels:
          group: 'monitoring_node_ex2'
      - targets: ['node-exporter3:9100']
        labels:
          group: 'monitoring_node_ex3'

```
4. Finally, you can launch the Prometheus monitor in the terminal by executing the following `docker run` command passing the yaml configuration file as a volume mount with the `-v` parameter.
```
docker run -d --name prometheus -p 9090:9090 --network monitor \
-v $(pwd)/prometheus.yml:/opt/bitnami/prometheus/conf/prometheus.yml \
bitnami/prometheus:latest
```

5. oppening the app now shows us the targets
![[Pasted image 20260403145937.png]]

## Python Prometheus example
```python
from prometheus_flask_exporter import PrometheusMetrics
from flask import Flask

app = Flask(__name__)
metrics = PrometheusMetrics.for_app_factory()
metrics.init_app(app)
```

## Example prometheusQL for flask app
```
- `flask_http_request_duration_seconds_bucket`
- `flask_http_request_total`
- `process_virtual_memory_bytes`
```