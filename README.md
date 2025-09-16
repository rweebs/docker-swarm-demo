# Docker Swarm Setup with Vagrant

This repository contains configuration files to automatically set up a Docker Swarm cluster using Vagrant and VirtualBox. The cluster consists of one manager node and one worker node.

## Prerequisites

- [VirtualBox](https://www.virtualbox.org/)
- [Vagrant](https://www.vagrantup.com/)
- At least 4GB of free RAM

## Architecture

- Manager Node:
  - IP: 192.168.56.10
  - RAM: 2GB
  - CPUs: 1
  - Hostname: manager

- Worker Node:
  - IP: 192.168.56.11
  - RAM: 2GB
  - CPUs: 1
  - Hostname: worker

## Sample Application

The repository includes a sample stack demo application in the `stackdemo/` directory:
- Flask web application
- Redis backend
- Docker Compose configuration

### Stack Demo Components:
- `app.py`: Simple Flask application that counts visits
- `docker-compose.yaml`: Defines the services (web and redis)
- `Dockerfile`: Python application container configuration
- `requirements.txt`: Python dependencies

## Files Structure

```
.
├── Vagrantfile           # Vagrant configuration file
├── stackdemo/           # Sample application
│   ├── app.py
│   ├── docker-compose.yaml
│   ├── Dockerfile
│   └── requirements.txt
```

## Auto-provisioning

The Vagrantfile automatically:
1. Creates two Ubuntu 20.04 VMs
2. Installs Docker on both nodes
3. Initializes the swarm on the manager node
4. Joins the worker node to the swarm
5. Copies the stackdemo application to the manager node

## Notes

- The `swarm_token.txt` and `join.sh` files are generated during provisioning
- Both nodes use the Ubuntu Focal64 (20.04 LTS) base image
- The sample application is accessible on port 8000 when deployed