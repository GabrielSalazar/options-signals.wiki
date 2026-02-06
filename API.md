## 🔌 Page: API

# Referência da API

O Backend expõe uma API RESTful documentada via OpenAPI (Swagger).

## Endpoints Principais

### `GET /signals`
Retorna a lista de sinais de trading ativos filtrados por confiança.

**Parâmetros:**
*   `min_confidence` (int, default=60): Score mínimo de confiança.
*   `ativos` (list): Lista de tickers para filtrar (ex: PETR4, VALE3).

**Resposta Exemplo:**
```json
{
  "metadata": {
    "total_signals": 5,
    "timestamp": "2026-02-05T12:00:00"
  },
  "signals": [
    {
      "ticker": "PETR4",
      "strategy": "Trend Following",
      "signal_type": "BUY",
      "confidence_score": 85,
      "technicals": { "rsi": 32, "iv": 0.45 }
    }
  ]
}
```

### `GET /health`
Endpoint para verificação de status (usado pelo Render/K8s).
```json
{"status": "healthy"}
```
