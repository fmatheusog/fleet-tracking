# Fleet Tracking

[English](README.md) | **Português**

Rastreamento de veículos e entregas em tempo real, com foco em volume de dados, mensageria e observabilidade.

> **Status:** em planejamento. Nada foi implementado ainda; este README descreve o desenho pretendido.

## Problema

Muitos veículos informam sua posição ao mesmo tempo, e os operadores precisam ver todos ao vivo. A tela deve continuar responsiva e nenhum dado deve ser perdido em picos de tráfego.

## Desafios de engenharia

- **Ingestão:** absorver picos sem perder nem duplicar posições
- **Ordenação:** tratar eventos que chegam atrasados ou fora de ordem
- **Renderização ao vivo:** atualizar muitos marcadores no mapa sem travar o navegador
- **Observabilidade:** acompanhar uma posição do veículo até a tela

## Escopo planejado

- **Front-end:** mapa ao vivo, histórico de rotas e alertas
- **Back-end:** ingestão de telemetria, filas, processamento assíncrono, atualizações em tempo real
- **Infraestrutura:** consumidores de mensagens em paralelo, testes de carga, métricas, logs e tracing

**Fora do escopo:** rastreadores físicos e otimização de rotas. Um simulador vai gerar os dados dos veículos.

## Stack

| Área | Escolha |
|---|---|
| Front-end | React, TypeScript |
| Back-end | A definir |
| Banco de dados | PostgreSQL |
| Mensageria | RabbitMQ |
| Infraestrutura | Docker Compose em uma única VPS, provisionada com Ansible |

## Roadmap

- [ ] Requisitos, metas de carga, arquitetura e primeiros registros de decisão
- [ ] Simulador de veículos
- [ ] Pipeline de ingestão e processamento
- [ ] Mapa ao vivo
- [ ] Histórico de rotas e alertas
- [ ] Testes de carga com resultados publicados
