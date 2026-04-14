[[SM Tools]]
1. Cross-plataform, pen osurce data visualization and metrics analysis tool
2. time-series analytics
3. query, visualize and alerts
4. Facilitate comprehension of massive amounts of monitored data

## Cycle
1.  deploy and create a connection to data source or database and configure alerts and notifications
2. retrieve metrics from DB
3. visualize, analyze, alert and report
## run Dockerized grafana
```
docker run --name=grafana -dp 3000:3000 --network monitor  grafana/grafana
```