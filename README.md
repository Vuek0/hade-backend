# Hade Backend

Microservice backend for the Hade messenger: strict contracts between services, full observability, and load testing with measured results.

## Tech stack

| Area                 | Choice                                                          |
| -------------------- | --------------------------------------------------------------- |
| Services             | NestJS (TypeScript); any service can be rewritten in another language |
| Monorepo             | Nx on top of pnpm workspaces                                    |
| Public API           | REST + OpenAPI via api-gateway                                  |
| Realtime             | WebSocket                                                       |
| Service-to-service   | gRPC (contracts in `.proto`)                                    |
| Events               | Kafka, Protobuf-encoded messages                                |
| Database             | PostgreSQL (one database per service) + Prisma                  |
| Observability        | OpenTelemetry, Prometheus, Loki, Tempo, Grafana                 |
| Load testing         | k6                                                              |

## Architecture decisions

Every significant decision is recorded as an ADR in [docs/adr](docs/adr) (in Russian): what was chosen, which alternatives were considered, and the trade-offs.

## Status

Work in progress: repository scaffolding.
