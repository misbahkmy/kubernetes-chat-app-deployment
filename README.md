# Kubernetes Chat Application Deployment

## Project Overview

This project demonstrates the deployment of a full-stack chat application on Kubernetes.

The application consists of:

- Frontend application
- Backend API service
- MongoDB database
- Kubernetes Ingress
- Persistent storage using PVC

The goal of this project is to showcase Kubernetes deployment, networking, storage, scalability, and operational concepts relevant to a Cloud Solutions Architect role.

## Architecture

![Architecture Diagram](diagrams/architecture.png)

### Architecture Flow

Internet Users → Ingress → Frontend → Backend → MongoDB → Persistent Volume Claim (PVC)

### Key Design Decisions

- Ingress used for centralized routing
- Frontend and Backend deployed independently
- MongoDB data persisted using PVC
- Namespace isolation using `chat-app`
- Replica-based deployment for high availability

## Technology Stack

## Kubernetes Components

## Deployment Steps

## Screenshots

## Security Considerations

## Scaling Strategy

## Troubleshooting

## Future Improvements
