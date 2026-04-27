Welcome to the official Hubcon Wiki.

## 🧩What is Hubcon?
Hubcon is a high-performance, near zero-alloc RPC framework for .NET. It combines transport-agnostic architecture, a production-grade middleware pipeline, and a developer-first design to enable fast, strongly-typed communication over HTTP, WebSockets or a custom transport layer.

Just *create an interface, implement on server, use in client.*

## ✨ Highlights
* **Contract-Based**: Share interfaces between client and server.
* **High Performance**: Highly optimized and feature-rich pipeline.
* **Optimized for stability**: No degradation or fragmentation after 10+ billion requests.
* **Transport Agnostic**: Native support for HTTP, WebSockets. Clients can integrate to external REST servers.
* **Client-side Native AOT**: Full support for AOT compilation without extra config on Hubcon clients.

## 🚀 What makes Hubcon different?
- Extensible Multi-transport architecture.
- Strong typing across client/server.
- Built-in streaming and ingest support.
- Built-in remote cancellation support.
- WebSocket anti-flood architecture.
- Effortless Native AOT client compatibility.
- Fully extensible authorization and transport support.
- Strong focus on developer experience and simplicity, while allowing extensibility and very complex scenarios.

## 📚 Documentation
- [Getting Started](Getting-Started)
- [Core Architecture](Core-Architecture)
- [Operations & Transports](Operations-And-Transports)
- [External Integrations](External-Integrations)
- [Security](Security)
- [Middleware Pipeline](Middleware-Pipeline)
- [Advanced Features](Advanced-Features)
- [Reference & Settings](Reference-And-Settings)
- [Benchmarks](Benchmarks)
- [History ‐ How the project started](History-‐-How-the-project-started)

## 📦 Installation

```bash
dotnet add package Hubcon --version 2.0.0-rc1