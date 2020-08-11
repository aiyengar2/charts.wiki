In Monitoring V1, Rancher had support for using the default Rancher RBAC to limit access to Prometheus and Grafana running on the cluster.

It did this by introducing an nginx pod to Prometheus that would:
- [listen for requests at port 80](https://github.com/rancher/system-charts/blob/b2c581932fa5341136867c4cffccfdaafbb07d23/charts/rancher-monitoring/v0.1.3/charts/prometheus/templates/service.yaml#L20-L21)
- [forward them to an nginx proxy at port 8080](https://github.com/rancher/system-charts/blob/b2c581932fa5341136867c4cffccfdaafbb07d23/charts/rancher-monitoring/v0.1.3/charts/prometheus/templates/prometheus.yaml#L16-L30) while [passing the Bearer Token in the initial request](https://github.com/rancher/system-charts/blob/b2c581932fa5341136867c4cffccfdaafbb07d23/charts/rancher-monitoring/v0.1.3/charts/prometheus/templates/nginx-configmap.yaml#L25) (containing Service Principal credentials)
- Process the request via a [`rancher/prometheus-auth`](https://github.com/rancher/prometheus-auth) container that would intercept and hijack the APIs before passing them on to Prometheus to ensure it was allowed.

Grafana RBAC was similarly maintained by passing in the Bearer Token to all calls made from Grafana