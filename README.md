# docker-v2-roboshop

Containerized deployment of the **RoboShop** microservices e-commerce application using **multi-stage Alpine Dockerfiles** and **Docker Compose**[cite: 1].

## Overview

This repository packages all 10 RoboShop services—including databases, message brokers, backend APIs, and the web frontend—into lightweight `v2` images built from multi-stage Alpine Dockerfiles[cite: 1]. Services communicate over an external Docker network named `roboshop`, with persistent named volumes configured for stateful components.

## Repository Structure

```text
docker-v2-roboshop/
├── cart/
├── catalogue/
├── frontend/
├── mongodb/
├── mysql/
├── payment/
├── rabbitmq/
├── redis/
├── shipping/
├── user/
├── .dockerignore
├── .gitignore
└── docker-compose.yaml
```[cite: 1]

## Services & Dependencies

| Service | Image | Container Name | Dependencies | Env File | Volume / Port |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **mongodb** | `mongodb:7.0-v2` | `mongodb` | — | — | `mongodb-data:/data/db` |
| **redis** | `redis:7.0-v2` | `redis` | — | — | `redis-data:/data` |
| **mysql** | `mysql:8.0-v2` | `mysql` | — | `./mysql/.env` | `mysql-data:/var/lib/mysql` |
| **rabbitmq** | `rabbitmq:4.0-v2` | `rabbitmq` | — | `./rabbitmq/.env` | `rabbitmq-data:/var/lib/rabbitmq` |
| **catalogue** | `catalogue:v2` | `catalogue` | `mongodb` | `./catalogue/.env` | — |
| **user** | `user:v2` | `user` | `mongodb`, `redis` | — | — |
| **cart** | `cart:v2` | `cart` | `redis` | `./cart/.env` | — |
| **shipping** | `shipping:v2` | `shipping` | `mysql` | `./shipping/.env` | — |
| **payment** | `payment:v2` | `payment` | `rabbitmq` | `./payment/.env` | — |
| **frontend** | `frontend:v2` | `frontend` | All backend & DB services | — | Port `80:80` |

## Prerequisites

- **Docker Engine**
- **Docker Compose** (v2 recommended)

## Setup & Deployment

### 1. Clone the repository

```bash
git clone [https://github.com/anilkumarpatnana/docker-v2-roboshop.git](https://github.com/anilkumarpatnana/docker-v2-roboshop.git)
cd docker-v2-roboshop
```[cite: 1]

### 2. Create the external Docker network

Because `docker-compose.yaml` references `roboshop` as an `external: true` network, create it before starting the stack:

```bash
docker network create roboshop
