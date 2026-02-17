# pi-agent

`pi-agent` is a lightweight distributed observability agent written in modern C++.

It is designed specifically for constrained Linux environments such as homelabs, Raspberry Pi clusters, and embedded ARM devices. The agent exposes real-time system metrics over a minimal HTTP API with very low resource overhead.

Modern monitoring stacks like Prometheus and Grafana are powerful — but for small-scale deployments or embedded systems, they can be excessive. `pi-agent` provides a focused, low-memory alternative centered on core system observability without heavy dependencies.

---

## Why pi-agent?

- Small footprint  
- No external runtime services or monitoring backends required  
- Designed for ARM-based Linux systems  
- Simple pull-based monitoring model  
- Container-friendly  
- Modular and extensible C++ architecture  

pi-agent is designed with predictable performance in mind.
Metric collection and request handling are architected to avoid blocking operations and unnecessary allocations, ensuring consistent behavior on low-power ARM systems.

---

## Features

- Real-time CPU usage
- Memory usage
- Load average
- System uptime
- Minimal HTTP API
- Token-based authentication
- Dockerized deployment

---

## Goals

The project is built around the following principles:

- **Lightweight memory footprint**
- **Minimal dependencies**
- **ARM-first design**
- **Pull-based monitoring model**
- **Docker-based deployment**
- **Modular C++ architecture**

---

## Non-Goals

This project intentionally does **not** aim to:

- Replace enterprise-grade monitoring stacks
- Provide long-term metric storage
- Include built-in visualization
- Scale to large cloud fleets

If you need Prometheus-level infrastructure, use Prometheus.  
`pi-agent` is intentionally focused and minimal.

---

## Architecture Overview

```
+-------------+        HTTP (Pull)        +-------------+
|   Client    |  ---------------------->  |  pi-agent   |
| (Poller)    |                           |   Node      |
+-------------+                           +-------------+
                                               |
                                               v
                                      /proc and /sys
                                      (Linux Metrics)
```

The agent is designed as a long-running daemon process with a clear separation between metric collection and 
request handling components. This separation enables future extensibility (e.g., alerting, caching, multi-node coordination) 
without architectural changes.

**Flow:**

1. `pi-agent` runs as an HTTP service.
2. A client polls the agent at regular intervals.
3. The agent collects metrics from:
   - `/proc`
   - `/sys`
4. Metrics are returned as JSON.
5. Token authentication secures endpoints.
6. The service runs inside a Docker container.

---

## Tech Stack

- **C++20**
- **CMake**
- **Docker (multi-stage build)**
- **Debian-based runtime image**
- **Linux `/proc` and `/sys` interfaces**

No heavy frameworks. No unnecessary layers.

---

## API Example

```json
{
  "timestamp": 1712345678,
  "cpu_usage_percent": 12.4,
  "memory_used_mb": 384,
  "load_average_1m": 0.42,
  "uptime_seconds": 84213
}
```

---

## Roadmap

### v1
- CPU usage
- Memory usage
- Load average
- Uptime
- HTTP endpoint
- Token authentication

### v2
- Multi-node client
- Structured logging
- Alert thresholds
- Basic dashboard

---

## Running with Docker

```bash
docker build -t pi-agent ./node
docker run -p 8080:8080 -e PI_AGENT_TOKEN=your_token pi-agent
```

---

## Future Direction

Planned extensions may include:

- Optional lightweight web dashboard
- Export adapters (e.g., Prometheus scrape format)
- Plugin-based metric collectors

The core philosophy will remain the same:  
**small, efficient, and purpose-built.**

