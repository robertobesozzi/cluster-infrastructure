# cluster-infrastructure
<p align="center">
  <img width="500" height="512" alt="portfolio-cluster-architecture-HD-transparent" src="https://github.com/user-attachments/assets/4af5dcc7-285d-445e-87b3-f01543db802d" />
</p>

## Overview

The infrastructure is hosted on a Virtual Private Server (VPS) and is based on K3s, a lightweight Kubernetes distribution. Microsoft Azure was intentionally not adopted for this implementation due to budget constraints and the experimental nature of the project.

The architecture represents a deliberately simplified Kubernetes environment designed to host personal projects, technical experiments, and proofs of concept, providing a practical platform for exploring cloud-native technologies and architectural patterns.

The cluster consists of a single Kubernetes node running on a single virtual server. As a result, the infrastructure does not provide high availability or infrastructure-level redundancy and is not intended for production-critical workloads.

## Architecture Components

- **K3s:** Lightweight Kubernetes distribution responsible for container orchestration and workload management.
- **Traefik Gateway API:** Entry point for incoming HTTP/HTTPS traffic, leveraging Kubernetes Gateway API resources and HTTPRoute configurations to manage application routing.
- **Cert-Manager:** Automated management, issuance, and renewal of TLS certificates through Let's Encrypt.
- **Keycloak:** Centralized Identity and Access Management (IAM) solution supporting authentication and authorization through industry-standard protocols such as OAuth 2.0 and OpenID Connect.
- **PostgreSQL:** Relational database providing persistent storage for the identity management platform.
- **pgAdmin:** Web-based administration tool for PostgreSQL.
- **Portfolio Website:** Containerized web application hosted within the cluster to showcase personal projects and professional experience.

## Deployment and Automation

Application and infrastructure deployments are managed through GitHub Actions, leveraging Helm and kubectl to automate the deployment and configuration of Kubernetes resources.

## Architectural Considerations

The primary objective is to achieve a balance between operational simplicity, infrastructure costs, and technical experimentation.

Although the current implementation intentionally excludes high availability, multi-node orchestration, and infrastructure redundancy, it provides a foundation for exploring Kubernetes networking, identity management, deployment automation, and containerized application architectures.

The infrastructure is intended as a continuously evolving technical laboratory rather than a production-grade platform.
