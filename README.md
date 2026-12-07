# FOOD-KOALA: Restaurant Management Service

A Spring Boot service for managing restaurants, menus and orders, with a CI/CD pipeline and a monitoring and alerting stack.

Team project for the Production Engineering course at the University of Bucharest, built on the
[course template](https://github.com/UNIBUC-PROD-ENGINEERING/service). This repository brings the features developed
on the team's separate branches into a single version.

## Features

- **REST API** for restaurants, menus and orders, with input validation and error handling
- **Tests**: unit tests (JUnit, Mockito), integration tests (Testcontainers), end-to-end tests (Cucumber), load tests (JMeter)
- **CI/CD**: GitHub Actions build and a Jenkins pipeline (build, test, Docker image, push, deploy, release tag)
- **Monitoring**: custom Micrometer metrics, Prometheus and a Grafana dashboard
- **Alerting**: Prometheus alerts for downtime, latency over 500 ms and high error rate, sent by email through AlertManager

## Tech stack

Java 21, Spring Boot, MongoDB, Docker Compose, Jenkins, GitHub Actions, Prometheus, Grafana, AlertManager

## API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/restaurants` | List restaurants |
| GET | `/api/restaurants/{id}` | Get a restaurant |
| POST | `/api/restaurants` | Create a restaurant (rating from 1 to 5) |
| DELETE | `/api/restaurants/{id}` | Delete a restaurant |
| GET | `/api/menus` | List menus |
| GET | `/api/menus/{id}` | Get a menu |
| POST | `/api/menus` | Create a menu |
| DELETE | `/api/menus/{id}` | Delete a menu |
| POST | `/api/orders` | Create an order (minimum 20 RON) |
| GET | `/api/orders/{id}` | Get an order |
| GET | `/api/orders/customer/{customerId}` | List a customer's orders |
| PATCH | `/api/orders/{id}/status` | Update the order status |

The `users` and `todos` endpoints come from the course template. Example requests are in [requests.http](requests.http).

## Running it

Requires Docker. The scripts were written for GitHub Codespaces.

```bash
make build
./start_with_monitoring.sh
```

| Service | URL |
|---|---|
| API | http://localhost:8080/api/restaurants |
| Metrics | http://localhost:8080/actuator/prometheus |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |
| AlertManager | http://localhost:9093 |
| Jenkins | http://localhost:8082 |

Before using email alerts, set your SMTP credentials in `infrastructure/alertmanager/alertmanager.yml`.
Before using the Jenkins pipeline, set `DOCKER_USER` in `infrastructure/Jenkinsfile`.

To stop everything: `./stop_with_monitoring.sh`
