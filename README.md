# kubernetes-investigator
An AI-powered Kubernetes troubleshooting assistant using Google ADK, MCP and RAG to investigate cluster issues, analyze logs, identify probable root causes, and recommend solutions.

# Kubernetes Investigator AI Agent

> Turning Kubernetes failures into actionable insights using Agentic AI.

## Project Status

🚧 Under Development

## Overview

Kubernetes Investigator is an AI-powered troubleshooting assistant designed to simplify Kubernetes incident investigation using Agentic AI, Model Context Protocol (MCP), and Retrieval-Augmented Generation (RAG).

The assistant will retrieve live Kubernetes diagnostics, analyze application logs, search troubleshooting documentation, and recommend evidence-based solutions.

## Problem Statement

DevOps and SRE engineers often spend significant time manually investigating Kubernetes issues by executing multiple commands, analyzing logs, reviewing events, and referring to troubleshooting documents.

This project aims to simplify the initial investigation process using an intelligent AI assistant.

## Objectives

- Simplify Kubernetes incident investigation.
- Retrieve cluster diagnostics through MCP tools.
- Identify probable root causes of application failures.
- Retrieve relevant troubleshooting knowledge using RAG.
- Generate actionable recommendations.
- Maintain secure, read-only access to Kubernetes resources.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application development |
| Google ADK | AI Agent development |
| Gemini | Large Language Model |
| MCP | External tool integration |
| Kubernetes | Container orchestration |
| Minikube | Local Kubernetes environment |
| ChromaDB | Vector database for RAG |
| FastAPI | Backend API |
| Docker | Containerization |
| Pytest | Automated testing |
| GitHub Actions | CI/CD automation |

## Planned MCP Tools

- `get_pods`
- `get_pod_logs`
- `get_pod_events`
- `get_deployments`
- `get_node_status`
- `get_services`
- `get_resource_usage`

## Supported Troubleshooting Scenarios

- CrashLoopBackOff
- ImagePullBackOff
- OOMKilled
- Pending Pods
- Failed Deployments
- Node NotReady
- Service Connectivity Issues
- Application Configuration Issues

## Architecture

User Prompt → AI Agent → MCP Client → MCP Server → Kubernetes API

Troubleshooting Documents → RAG Retriever → AI Agent

AI Agent → Incident Analysis → Recommended Solution

## Security

- Read-only Kubernetes access.
- Least-privilege RBAC permissions.
- No automatic deletion or modification of resources.
- Sensitive information must be masked.
- Credentials must not be committed to GitHub.

## Development Roadmap

- [ ] Repository and project setup
- [ ] Local Kubernetes environment
- [ ] Basic AI Agent development
- [ ] MCP Server implementation
- [ ] Kubernetes tools integration
- [ ] RAG implementation
- [ ] Incident analysis workflow
- [ ] FastAPI integration
- [ ] Automated testing
- [ ] Docker containerization
- [ ] CI/CD pipeline
- [ ] Final documentation and demo

## Expected Outcome

An intelligent Kubernetes troubleshooting assistant capable of investigating cluster issues and providing evidence-based recommendations.

## Disclaimer

This is a personal learning and portfolio project. It is not intended for autonomous production remediation.
