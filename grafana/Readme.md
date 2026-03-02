# Reto 5 – Docker + Prometheus + Grafana (Métrica de calidad: flake_rate)

Este reto implementa un flujo mínimo de observabilidad para métricas de calidad de pruebas usando Docker y Grafana:

1) Exponer una métrica en formato Prometheus mediante un endpoint HTTP `/metrics` (ej: `flake_rate`).
2) Visualizar dicha métrica en un dashboard de Grafana.

## Stack
- **test-metrics (nginx)**: expone `flake_rate 0.08` en `http://localhost:8080/metrics`
- **Prometheus**: scrapea la métrica (UI en `http://localhost:9090`)
- **Grafana OSS**: dashboard preconfigurado (UI en `http://localhost:3000`)

---

## Requisitos
- Docker Desktop instalado y ejecutándose
- Git Bash o terminal equivalente
- Docker Compose (incluido con Docker Desktop)

Verifica:
```bash
docker --version
docker compose version