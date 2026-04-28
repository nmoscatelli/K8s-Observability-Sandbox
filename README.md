# K8s-Observability-Sandbox

A local observability ecosystem to monitor a microservice. I used k3s and Helm to deploy a pre-built application (Podinfo) and connected it to Prometheus and Grafana to track its performance.

## What's in here?
The goal of this project was to set up a full monitoring stack from scratch and make sure it automatically "discovers" the app.

Infrastructure: Local K8s cluster using k3d.

Deployment: Managed with Helm charts.

Observability: Used the kube-prometheus-stack to collect metrics and Grafana for visualization.

Automation: A setup.sh script that handles the cluster creation and the app deployment.

## Dashboard Features
The Grafana dashboard included in this repo tracks:

Traffic: Requests per second.

Errors: Monitoring 5xx status codes.

Latency: P95 response times.

Health: Real-time status of the instances.

<img width="1600" height="764" alt="9336c256-abba-4e29-a00c-028cc623f5b2" src="https://github.com/user-attachments/assets/dc39bfe4-78de-456a-adb5-5206dbd272b3" />
