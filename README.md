# Fleet Tracking

**English** | [Português](README.pt-BR.md)

Real-time tracking of vehicles and deliveries, focused on data volume, messaging and observability.

> **Status:** planning. Nothing is implemented yet; this README describes the intended design.

## Problem

Many vehicles report their position at the same time, and operators need to see all of them live. The screen must stay responsive and no data should be lost when traffic spikes.

## Engineering challenges

- **Ingestion:** absorb bursts without losing or duplicating positions
- **Ordering:** handle events that arrive late or out of order
- **Live rendering:** update many markers on a map without freezing the browser
- **Observability:** follow a single position from the vehicle to the screen

## Planned scope

- **Front end:** live map, route history and alerts
- **Back end:** telemetry ingestion, queues, asynchronous processing, real-time updates
- **Infrastructure:** parallel message consumers, load tests, metrics, logs and tracing

**Out of scope:** physical tracking devices and route optimization. A simulator will generate the vehicle data.

## Stack

| Area | Choice |
|---|---|
| Front end | React, TypeScript |
| Back end | To be decided |
| Database | PostgreSQL |
| Messaging | RabbitMQ |
| Infrastructure | Docker Compose on a single VPS, provisioned with Ansible |

## Roadmap

- [ ] Requirements, load targets, architecture and first decision records
- [ ] Vehicle simulator
- [ ] Ingestion and processing pipeline
- [ ] Live map
- [ ] Route history and alerts
- [ ] Load tests with published results
