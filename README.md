# Prometheus + Grafana Monitoring Stack on AWS

## What is this project?
A monitoring stack built from scratch on AWS EC2. 
Prometheus collects server metrics and Grafana visualizes them as dashboards.

## Why I built this
To learn how production monitoring systems work by building one myself, 
not just using one someone else built.

## How it works
1. **Node Exporter** runs on the server and exposes system metrics on port 9100
2. **Prometheus** scrapes those metrics from port 9100 every 15 seconds and stores them
3. **Grafana** connects to Prometheus and visualizes the data as live graphs

## Tech Stack
- AWS EC2 (Ubuntu)
- Prometheus
- Node Exporter  
 Grafana

## What I monitored
- CPU usage per core
- Memory usage
- System load

## Dashboard Screenshot
<img width="2876" height="1366" alt="image" src="https://github.com/user-attachments/assets/f9dce521-154e-4dec-a992-e472965e9a59" />


## How to run this yourself
1. Spin up an Ubuntu EC2 instance on AWS
2. Install Prometheus: `sudo apt install -y prometheus`
3. Install Grafana and connect it to Prometheus at `localhost:9090`
4. Open port 3000 for Grafana and port 9090 for Prometheus in security groups
5. Build your dashboard
