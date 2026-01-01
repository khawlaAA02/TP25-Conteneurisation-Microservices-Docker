# TP25 — Conteneurisation d’une architecture Microservices avec Docker & Consul

## Objectif du TP

Ce TP a pour but de mettre en place une architecture microservices complète basée sur Spring Boot, conteneurisée avec Docker, orchestrée avec Docker Compose, et utilisant Consul comme système de découverte de services.

- L’architecture comprend :

- Un API Gateway

- Un Service Client

- Un Service Voiture

- Un serveur MySQL

- Une interface phpMyAdmin

- Un serveur Consul pour la découverte de services

## Technologies utilisées

| Technologie          | Rôle                 |
| -------------------- | -------------------- |
| Spring Boot          | Microservices        |
| Docker               | Conteneurisation     |
| Docker Compose       | Orchestration        |
| MySQL                | Base de données      |
| phpMyAdmin           | Administration MySQL |
| Consul               | Service Discovery    |
| Spring Cloud Gateway | API Gateway          |

## Services :

| Service         | URL                                            |
| --------------- | ---------------------------------------------- |
| API Gateway     | [http://localhost:8888](http://localhost:8888) |
| Client Service  | [http://localhost:8088](http://localhost:8088) |
| Voiture Service | [http://localhost:8089](http://localhost:8089) |

## Vidéo de démonstration :



https://github.com/user-attachments/assets/173a513a-bd98-45ac-b682-ce685ed16f5d


