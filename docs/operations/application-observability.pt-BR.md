# Observabilidade da aplicação

**Idioma:** [English (US)](application-observability.md) | **Português (Brasil)**

## Finalidade

O dashboard `Application Overview` oferece uma visão centrada nas requisições do
serviço FastAPI instrumentado. Ele reúne indicadores de serviço baseados no método
RED, métricas de cenários controlados, comportamento das dependências e logs
estruturados da aplicação em um único painel provisionado.

A definição do dashboard está versionada em:

```text
observability/grafana/dashboards/application-overview.json
```

## Pré-requisitos

- a plataforma local está em execução e em condições saudáveis;
- as fontes de dados do Prometheus, Loki e Tempo estão provisionadas;
- há tráfego da aplicação no intervalo de tempo selecionado no dashboard.

Execute o validador de ponta a ponta antes de abrir o dashboard:

```powershell
python .\scripts\validate-local-stack.py
```

Acesse o Grafana em <http://127.0.0.1:3000> e selecione:

```text
Dashboards > Hybrid Observability Platform > Application Overview
```

## Painéis do dashboard

| Painel | Significado |
| --- | --- |
| Request Rate | Requisições HTTP por segundo para as rotas selecionadas |
| Error Rate | Percentual de requisições que retornam um código de status HTTP 5xx |
| Latency P95 | Duração abaixo da qual 95% das requisições HTTP foram concluídas |
| Latency P99 | Duração abaixo da qual 99% das requisições HTTP foram concluídas |
| Requests by Route and Status | Taxa de requisições agrupada por método, rota e status da resposta |
| Latency Percentiles | Percentis P50, P95 e P99 da duração das requisições HTTP ao longo do tempo |
| Controlled Scenarios | Taxa de cenários intencionais de latência e erro, por resultado |
| Scenario and Dependency P95 | Duração P95 dos cenários controlados e das dependências simuladas |
| Application Logs — Expand a Row to Open its Trace | Logs estruturados recentes com correlação de traces |

A variável `Route` filtra os painéis de requisições HTTP e latência. Selecione
`All` para visualizar o serviço como um todo ou selecione rotas individuais
para uma análise específica.

## Interpretação dos indicadores

O dashboard utiliza limiares como referências para investigação, e não como SLOs
de produção:

- taxa de erros abaixo de 1%: verde; de 1% a menos de 5%: amarelo; 5% ou mais: vermelho;
- P95 abaixo de 500 ms: verde; de 500 ms a menos de 1 segundo: amarelo; 1 segundo ou mais: vermelho;
- P99 abaixo de 1 segundo: verde; de 1 segundo a menos de 2 segundos: amarelo; 2 segundos ou mais: vermelho.

Cenários controlados de erro, latência, falha e timeout podem ultrapassar
intencionalmente esses limiares. Um painel vermelho durante um exercício controlado
confirma que o dashboard detecta a condição injetada; isso, por si só, não indica
uma falha inesperada da plataforma.

## Investigação de um erro

1. Ajuste o intervalo de tempo para incluir o evento.
2. Identifique a rota afetada e o status HTTP em `Requests by Route and Status`.
3. Examine a alteração correspondente em `Error Rate`, `Latency P95` e `Latency P99`.
4. Localize um registro relacionado em `Application Logs — Expand a Row to Open its Trace`.
5. Expanda o registro de log e selecione o link `TraceID`.
6. Inspecione o trace e sua hierarquia de spans no Tempo.
7. Utilize `Logs for this trace` para retornar aos registros relacionados no Loki.

Esse fluxo de trabalho utiliza o ID de trace compartilhado pelo OpenTelemetry
para passar de um sintoma no nível do serviço a evidências no nível da requisição.
Para as consultas exatas em PromQL e LogQL, exercícios controlados de HTTP 503/502/504,
critérios de evidência e diagnóstico de falhas, siga o
[Runbook de investigação de erros HTTP](http-error-investigation.pt-BR.md).

O validador local verifica se as métricas, os logs e os traces chegam aos seus
respectivos back-ends e agora inclui uma verificação de HTTP 503 específica por
requisição, utilizando o ID de trace retornado pela API. Essa verificação possui
cobertura de testes unitários isolados e uma execução de integração local bem-sucedida
documentada, com 16/16 verificações aprovadas em 2026-11-20 (consulte o
[Registro de validação da correlação HTTP](http-correlation-validation-2026-11-20.pt-BR.md)).
O Prometheus fornece métricas HTTP no nível da rota; diferentemente dos logs e
traces, essas métricas agregadas não são associadas pelo ID de trace. A consulta
direta pelo ID de trace foi documentada separadamente em 2026-11-21. A navegação
pelo campo derivado do Grafana e pelo link reverso são etapas configuradas da
investigação, não resultados comprovados pela verificação automatizada dos back-ends.

## Comportamento na ausência de dados

As consultas de taxa e de histogramas exigem múltiplas amostras do Prometheus
dentro do intervalo selecionado para o cálculo da taxa. Quando há apenas
requisições isoladas, os painéis de taxa podem mostrar zero e os painéis de
percentis podem não apresentar dados. Gere tráfego sustentado e selecione um
intervalo de tempo que o contenha antes de diagnosticar o próprio dashboard.

Cargas de trabalho versionadas do k6 estão planejadas, mas ainda não existem no repositório.
Utilize os cenários controlados da aplicação e o validador local nas demonstrações atuais.

## Evidências

A evidência revisada do dashboard está armazenada em:

```text
docs/screenshots/grafana/application-overview-under-load.png
```
