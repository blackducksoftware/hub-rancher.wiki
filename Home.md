# HUB Rancher

Deploying HUB on Rancher 1.6 with Cattle orchestration

## History

This project was developed to accommodate  platform of choice at Cisco.

## Building helper container

```
cd heathcliff ; docker build -t <tag> .
```

Pre-built container is available on docker hub as /murkm/heathcliff:0.0.2

## Deploying

Use docker-compose.yml and rancher-compose.yml as per [Rancher docs](https://rancher.com/docs/rancher/v1.6/en/cattle/stacks/)