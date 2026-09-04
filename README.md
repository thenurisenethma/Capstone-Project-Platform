# Capstone Project Platform

Enterprise Cloud Application (ECA) — Platform Components

This repository contains the **platform components** of the Enterprise Cloud Application (ECA) capstone project. It provides the core infrastructure required for communication, configuration, service discovery, and API routing across the application's microservices.

The platform follows a **microservices architecture** and consists of three independently maintained components managed through Git submodules:

* **API Gateway**
* **Config Server**
* **Service Registry**

The platform components are containerized using Docker and deployed on **Google Cloud Platform (GCP)**.

---

## Student Information

| **Property**       | **Details**                      |
| ------------------ | -------------------------------- |
| **Student Name**   | Thenuri De Silva                 |
| **Student Number** | 241711056                        |
| **Slack Handle**   | thenurisenethma                  |
| **GCP Project ID** | `eca-capstone-2026`              |

---

## Project Description

The Capstone Project Platform provides the infrastructure layer for the Enterprise Cloud Application microservices.

The platform is responsible for:

* Centralized configuration management
* Service discovery
* API routing
* Communication between distributed services
* Health monitoring
* Load-balanced deployment
* Containerized cloud deployment

The platform components are deployed using **Google Compute Engine Managed Instance Groups (MIGs)** and Google Cloud Load Balancing.

---

## Architecture

```text
                         Internet
                            │
                            ▼
              ┌─────────────────────────┐
              │ Global External         │
              │ Application Load        │
              │ Balancer                │
              │                         │
              │ API Gateway :80         │
              └────────────┬────────────┘
                           │
                           ▼
              ┌──────────────────────────┐
              │   Regional Managed       │
              │   Instance Group         │
              │   eca-mig-platform       │
              │                          │
              │  ┌────────────────────┐  │
              │  │   API Gateway      │  │
              │  │      :7000         │  │
              │  └─────────┬──────────┘  │
              │            │             │
              │  ┌─────────▼──────────┐  │
              │  │  Service Registry  │  │
              │  │      :9001         │  │
              │  └────────────────────┘  │
              │                          │
              │  ┌────────────────────┐  │
              │  │   Config Server    │  │
              │  │      :8888         │  │
              │  └────────────────────┘  │
              └────────────┬─────────────┘
                           │
                           ▼
                 Microservices Layer
              ┌──────────┬──────────┬──────────┐
              │ Student  │ Program  │Enrollment│
              │ Service  │ Service  │ Service  │
              └──────────┴──────────┴──────────┘
```

---

## Platform Components

### API Gateway

The API Gateway acts as the **single entry point** for client requests.

It uses Spring Cloud Gateway with WebFlux to provide reactive API routing and communicates with registered microservices through Eureka service discovery.

**Port:** `7000`

**Main responsibilities:**

* Routes client requests to microservices
* Provides a single API entry point
* Uses Eureka for service discovery
* Retrieves configuration from the Config Server
* Supports load-balanced service routing

### Config Server

The Config Server provides **centralized configuration management** for the platform and microservices.

**Port:** `8888`

**Technology:** Spring Cloud Config Server

**Configuration backend:** Native filesystem configuration packaged with the application.

The Config Server is accessed internally through a Google Cloud internal load balancer.

```text
Load Balancer: eca-lb-config-server
Frontend:      10.160.0.8:9000
Backend Port:  8888
```

### Service Registry

The Service Registry provides service discovery using **Netflix Eureka**.

**Port:** `9001`

Microservices register themselves with Eureka, allowing other services and the API Gateway to discover available service instances dynamically.

**Main responsibilities:**

* Service registration
* Service discovery
* Maintaining available service instances
* Supporting dynamic communication between microservices

---

## Technology Stack

| **Technology**                  | **Version / Purpose**              |
| ------------------------------- | ---------------------------------- |
| **Java**                        | 25                                 |
| **Spring Boot**                 | 4.1.0                              |
| **Spring Cloud**                | 2025.1.2                           |
| **Spring Cloud Gateway**        | Reactive API routing using WebFlux |
| **Spring Cloud Netflix Eureka** | Service discovery                  |
| **Spring Cloud Config**         | Centralized configuration          |
| **Spring Boot Actuator**        | Health and management endpoints    |
| **Maven**                       | Build and dependency management    |
| **Docker**                      | Application containerization       |
| **Google Compute Engine**       | Cloud VM deployment                |
| **Managed Instance Groups**     | High availability and scaling      |
| **Google Cloud Load Balancing** | Traffic distribution               |
| **Google Artifact Registry**    | Docker image storage               |
| **Google Cloud SQL**            | Managed relational databases       |
| **Git & GitHub**                | Version control                    |

---

## Google Cloud Platform Deployment

### GCP Project

```text
Project ID: eca-capstone-2026
Region:     asia-south1
```

### Artifact Registry

Platform Docker images are stored in:

```text
asia-south1-docker.pkg.dev/eca-capstone-2026/eca-repo
```

Platform images:

```text
api-gateway
config-server
service-registry
```

---

## Platform Managed Instance Group

The platform components are deployed using a **Regional Managed Instance Group**.

```text
MIG Name:  eca-mig-platform
Template:  eca-platform-tmpl-v3
Region:    asia-south1
```

The platform instances are distributed across three zones:

```text
asia-south1-a
asia-south1-b
asia-south1-c
```

### Platform Ports

| **Component**    | **Port** |
| ---------------- | -------: |
| API Gateway      |   `7000` |
| Config Server    |   `8888` |
| Service Registry |   `9001` |

---

## Load Balancing

### API Gateway

The API Gateway is exposed through a **Global External Application Load Balancer**.

```text
Load Balancer:  eca-lb-api-gateway
Backend:        eca-backend-api-gateway
Backend MIG:    eca-mig-platform
Backend Port:   7000
Frontend Port:  80
```

The load balancer provides a public entry point for client applications and distributes incoming traffic to the API Gateway instances.

### Config Server

The Config Server uses an **Internal Load Balancer** because it is an internal platform component.

```text
Load Balancer:  eca-lb-config-server
Frontend IP:    10.160.0.8
Frontend Port:  9000
Backend Port:   8888
Backend MIG:    eca-mig-platform
```

Health checking is performed using:

```text
Health Check: eca-hc-config-server-tcp
Protocol:     TCP
Port:         8888
```

---

## Service Communication

The platform components work together as follows:

```text
                     Client
                       │
                       ▼
                ┌─────────────┐
                │ API Gateway │
                │    :7000    │
                └──────┬──────┘
                       │
             ┌─────────┴─────────┐
             │                   │
             ▼                   ▼
      Service Registry      Config Server
          :9001                :8888
             │                   │
             ▼                   ▼
       Service Discovery   Centralized Config
             │
             ▼
      ┌───────────────┐
      │ Microservices │
      └───────────────┘
```

The API Gateway uses Eureka service discovery to route requests to registered services.

The microservices use Spring Cloud Config to retrieve their centralized configuration.

---

## Git Submodules

This repository uses **Git submodules** to manage the three platform components as independent repositories.

```text
Capstone-Project-Platform/
│
├── .gitmodules
├── README.md
│
├── Capstone-Project-Platform-Api-Gateway/
│
├── Capstone-Project-Platform-Config-Server/
│
└── Capstone-Project-Platform-Service-Registry/
```

### Submodule Repositories

| **Component**    | **Repository**                               |
| ---------------- | -------------------------------------------- |
| API Gateway      | `Capstone-Project-Platform-Api-Gateway`      |
| Config Server    | `Capstone-Project-Platform-Config-Server`    |
| Service Registry | `Capstone-Project-Platform-Service-Registry` |

Each component has its own repository, README, version history, and build configuration.

---

## Getting Started

### Prerequisites

* JDK 25
* Maven
* Docker
* Git
* Google Cloud SDK (for GCP deployment)

### Clone the Platform Repository

Clone the parent repository together with all submodules:

```bash
git clone --recurse-submodules https://github.com/thenurisenethma/Capstone-Project-Platform.git
cd Capstone-Project-Platform
```

If the repository was cloned without submodules:

```bash
git submodule update --init --recursive
```

---

## Building the Platform Components

Each component can be built independently.

### API Gateway

```bash
cd Capstone-Project-Platform-Api-Gateway
mvn clean package
```

### Config Server

```bash
cd Capstone-Project-Platform-Config-Server
mvn clean package
```

### Service Registry

```bash
cd Capstone-Project-Platform-Service-Registry
mvn clean package
```

For component-specific configuration and local execution instructions, refer to the README inside each submodule.

---

## Docker Deployment

Each platform component is packaged as a Docker image.

Example:

```bash
docker build -t api-gateway .
```

The resulting images are pushed to Google Artifact Registry for deployment to the GCP environment.

---

## Health Monitoring

Google Cloud health checks are used to monitor the availability of platform services.

### Config Server

```text
Health Check: eca-hc-config-server-tcp
Port:         8888
Protocol:     TCP
```

### API Gateway

```text
Health Check:
Port: 7000
Protocol: TCP
```

Unhealthy instances can be removed from load-balancing traffic while healthy instances continue serving requests.

---

## Deployment Benefits

The platform architecture provides:

* **Centralized configuration** using Spring Cloud Config
* **Dynamic service discovery** using Netflix Eureka
* **Centralized API routing** using Spring Cloud Gateway
* **Reactive request handling** using WebFlux
* **Containerized deployment** using Docker
* **Horizontal scalability** using Managed Instance Groups
* **High availability** across multiple GCP zones
* **Load balancing** using Google Cloud Load Balancing
* **Centralized Docker image management** using Artifact Registry
* **Cloud-based deployment** using Google Cloud Platform

---

## Related Repositories

### Platform

This repository contains the platform infrastructure components.

### Services

The application microservices are maintained separately in the:

`Capstone-Project-Services`

repository.

The services include:

* Student Service
* Program Service
* Enrollment Service

### Frontend

The frontend application is maintained separately in:

`Capstone-Project-Webapp`

---

## Author

**Thenuri De Silva**

Enterprise Cloud Application — Capstone Project

**GCP Project ID:** `eca-capstone-2026`
