# Validação local da correlação HTTP — 2026-11-20

**Idioma:** [English (US)](http-correlation-validation-2026-11-20.md) | **Português (Brasil)**

## Escopo

Uma execução local de integração verificou a implantação dos seis serviços do Docker
Compose e a verificação da correlação de uma requisição HTTP 503 específica, adicionada
ao validador multiplataforma. A execução foi observada no Windows PowerShell, a partir
da raiz do repositório.

Este registro resume a saída observada dos comandos. A captura de tela do console
que fundamenta o registro foi disponibilizada para revisão, mas ainda não foi
adicionada ao diretório versionado de capturas de tela do repositório.

## Comandos

```powershell
git pull origin main
python -m unittest discover -s scripts/tests -v
python .\scripts\validate-local-stack.py --telemetry-timeout 120
```

Após o pull, a árvore de trabalho do Git foi indicada como atualizada.

## Resultados observados

| Verificação | Resultado observado |
| --- | --- |
| Testes isolados de correlação | 11 testes executados; `OK` |
| Configuração do Compose | PASS |
| Inicialização da stack | PASS |
| Saúde dos contêineres | PASS |
| Saúde do Collector, Prometheus, Loki, Tempo e Grafana | PASS |
| Liveness e readiness da aplicação | PASS |
| Alvos do Prometheus | PASS |
| Tráfego controlado de validação | PASS |
| Métricas da aplicação no Prometheus | PASS |
| Logs da aplicação no Loki | PASS |
| Traces da aplicação no Tempo | PASS |
| Correlação da mesma requisição HTTP 503 | PASS |
| Resultado completo do validador | **16/16 verificações aprovadas** |

A verificação final de correlação apresentou a seguinte saída:

```text
[PASS] HTTP 503 metrics, log, and trace correlation
Validation completed successfully: 16/16 checks passed.
The stack remains running and all named volumes are preserved.
```

O validador exibiu um ID de trace hexadecimal de 32 caracteres, diferente de zero,
para a resposta HTTP 503 controlada. A verificação de correlação exigiu:

1. Métricas agregadas por rota e status para o HTTP 503 controlado no Prometheus.
2. Um evento estruturado de erro no Loki com o mesmo ID de trace da resposta.
3. Um span HTTP de servidor no Tempo, associado a esse ID de trace exato, com
   o serviço, a rota e o status da resposta esperados.

Isso sustenta a **correlação automatizada da mesma requisição entre a resposta,
o Loki e o Tempo**. As métricas do Prometheus evidenciam a ocorrência de erros
no nível da rota, e não um exemplar de métrica vinculado individualmente a um trace.

## Limites das evidências

- Trata-se de um resultado de integração local executada por um operador, não de
  um resultado de CI de toda a plataforma no GitHub Actions.
- O sucesso dos testes unitários e o sucesso da execução da stack completa são
  observações distintas.
- O teste verifica os dados dos back-ends por meio de suas APIs; não verifica
  de forma independente a navegação no dashboard do Grafana nem as capturas de
  tela de seus painéis.
- A captura de tela de validação existente no repositório pode representar o fluxo
  anterior de 15 verificações; ela não deve ser reclassificada como evidência
  desta execução de 16 verificações.
- Logs de execução, payloads de traces e volumes dos back-ends não são versionados.

## Inspeção manual no Grafana — 2026-11-21

Uma investigação local posterior e independente da execução anterior inspecionou
um novo HTTP 503 controlado, gerado pelo endpoint do FastAPI.

Requisição observada:

- Rota: `GET /api/v1/scenarios/error`.
- Resposta HTTP: `503 Service Unavailable`.
- Erro: `controlled_service_failure`.
- ID de trace: `ff5bf2fa82714eb5a705df3808d4b5f2`.
- Horário do evento: 2026-11-21, aproximadamente 20:19 no horário local (UTC−03:00).

No Grafana Explore, uma consulta ao Loki filtrada pelo ID de trace exato retornou
três registros de log para essa requisição, incluindo um aviso da aplicação
`controlled_scenario_failed`, com a rota esperada e o status 503.
O log de acesso também continha o mesmo ID de trace.

No Grafana Explore, com o Tempo selecionado, uma **consulta direta pelo ID de trace**
recuperou o trace correspondente:

- Serviço: `hybrid-observability-api`.
- Operação: `GET /api/v1/scenarios/error`.
- Duração exibida: 183,59 ms.
- Serviços exibidos: 1.
- Spans exibidos: 3.

Os nomes genéricos das capturas de tela no repositório são mantidos intencionalmente.
Os arquivos enviados a seguir estão associados a essa investigação visual:

- [Clipboard_11-21-2026_07.png](../screenshots/Clipboard_11-21-2026_07.png)
- [Clipboard_11-21-2026_08.png](../screenshots/Clipboard_11-21-2026_08.png)

Essa inspeção confirma que o Grafana consegue consultar tanto os logs do Loki quanto
o trace correspondente no Tempo pelo ID. As capturas de tela **ainda não**
demonstram que a navegação por clique no campo derivado `TraceID` do Grafana funciona,
que o link de retorno `Logs for this trace` funciona ou que o atributo HTTP 503
foi inspecionado nos detalhes expandidos do span de servidor no Tempo.
Essas verificações específicas da interface permanecem separadas da validação
automatizada dos back-ends, com 16/16 verificações aprovadas.

## Reprodução

Em uma máquina local de desenvolvimento autorizada, com o Docker em execução:

```powershell
python -m unittest discover -s scripts/tests -v
python .\scripts\validate-local-stack.py --telemetry-timeout 120
```

Para o fluxo de investigação, consulte o
[Runbook de investigação de erros HTTP](http-error-investigation.pt-BR.md).
Para os pré-requisitos do validador e os procedimentos de limpeza, consulte a
[Validação da stack local](local-stack-validation.pt-BR.md).
