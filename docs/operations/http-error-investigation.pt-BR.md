# Runbook de investigação de erros HTTP

**Idioma:** [English (US)](http-error-investigation.md) | **Português (Brasil)**

## Finalidade e escopo

Investigar um erro HTTP controlado na carga de trabalho local do FastAPI, partindo
das métricas agregadas do Prometheus até um log de uma requisição específica no Loki
e seu trace no Tempo. Trata-se de um fluxo de trabalho executado por um operador.
O validador local também inclui uma verificação automatizada da correlação HTTP 503.
Uma execução local de integração bem-sucedida, com 16/16 verificações aprovadas,
foi registrada em 2026-11-20; consulte o
[Registro de validação da correlação HTTP](http-correlation-validation-2026-11-20.pt-BR.md).
As métricas agregadas do Prometheus estão associadas à mesma rota e ao mesmo
status, não ao ID de um trace individual.

O exercício principal utiliza `GET /api/v1/scenarios/error`, que retorna
deliberadamente HTTP 503. Os cenários de dependências oferecem variantes opcionais
de HTTP 502 e 504. O procedimento destina-se a testes locais e autorizados; não
simula a resposta a incidentes de produção nem exige recursos de nuvem.

## Pré-requisitos

- Docker Engine ou Docker Desktop e Docker Compose v2 estão disponíveis.
- A stack local foi iniciada e validada utilizando
  `python scripts/validate-local-stack.py` (ou `python3`).
- O Grafana está disponível em <http://127.0.0.1:3000>.
- O Prometheus está disponível em <http://127.0.0.1:9090>.
- O dashboard `Application Overview` está provisionado no Grafana.
- As fontes de dados `Prometheus`, `Loki` e `Tempo` estão saudáveis.

O validador envia intencionalmente uma requisição que retorna 503 e mantém os
contêineres em execução e os volumes nomeados preservados. Uma nova requisição,
gerada a seguir, fornece um ID de trace distinto para esta investigação. No modo
local do Compose, a amostragem de traces está configurada em 100%; outra configuração
de amostragem pode impedir que um trace individual seja retido.

## 1. Gerar e identificar a requisição

A partir da máquina host, execute o comando apropriado:

Windows PowerShell:

~~~powershell
curl.exe -sS -i http://127.0.0.1:8000/api/v1/scenarios/error
~~~

Linux ou macOS:

~~~bash
curl -sS -i http://127.0.0.1:8000/api/v1/scenarios/error
~~~

Propriedades esperadas da resposta:

- Status HTTP: `503 Service Unavailable`.
- Campo JSON `error`: `controlled_service_failure`.
- Um `trace_id` não nulo, hexadecimal de 32 caracteres, enquanto o rastreamento estiver habilitado.

Registre o horário da requisição (incluindo o fuso horário), o endpoint, o status HTTP
e o `trace_id` exato retornado pela API. Não reutilize um ID de trace de outro exercício.
O ID de trace é a principal chave de correlação no nível da requisição; o timestamp
delimita a janela de busca. Não versione traces ou logs brutos de execução no repositório.

## 2. Identificar o sintoma no nível das métricas no Prometheus

Abra o dashboard `Application Overview` e selecione um intervalo de tempo que inclua
a requisição. Verifique `Requests by Route and Status`, `Error Rate` e `Latency P95`.

No Prometheus ou no Grafana Explore (fonte de dados Prometheus), utilize:

~~~promql
sum by (http_target, http_status_code) (
  increase(
    http_server_duration_milliseconds_count{
      service_name="hybrid-observability-api",
      http_target="/api/v1/scenarios/error",
      http_status_code="503"
    }[5m]
  )
)
~~~

Essa consulta contabiliza ocorrências de HTTP 503 ao longo de cinco minutos,
dependendo das amostras coletadas pelo Prometheus. Compare o resultado com a mesma
rota sem o filtro de status caso a taxa relativa de falhas seja relevante:

~~~promql
sum(
  rate(
    http_server_duration_milliseconds_count{
      service_name="hybrid-observability-api",
      http_target="/api/v1/scenarios/error",
      http_status_code="503"
    }[5m]
  )
)
/
clamp_min(
  sum(
    rate(
      http_server_duration_milliseconds_count{
        service_name="hybrid-observability-api",
        http_target="/api/v1/scenarios/error"
      }[5m]
    )
  ),
  0.000001
)
~~~

A segunda expressão representa uma fração, não um percentual. Multiplique por 100
para exibir o percentual. Se a rota receber apenas uma requisição, os painéis de
taxa ou de histogramas podem não apresentar dados ou apresentar um resultado pouco
informativo até que pelo menos duas coletas estejam disponíveis. O intervalo de
coleta configurado é de 15 segundos. Gere tráfego adicional limitado somente quando
necessário.

**Interpretação:** o Prometheus identifica um sintoma no nível do serviço ou da rota;
ele não identifica o trace de uma requisição HTTP individual. O `trace_id` da resposta
HTTP e dos logs permite realizar essa próxima etapa.

## 3. Localizar o log da requisição no Loki

No Grafana Explore, selecione `Loki`, ajuste o intervalo de tempo à janela da
requisição e execute:

~~~logql
{service_name="hybrid-observability-api"} |= "controlled_scenario_failed"
~~~

Localize o log registrado no horário da requisição. A aplicação emite um aviso
estruturado que contém o nome do evento, `path`, `status_code`, `trace_id` e
`span_id`. Verifique se `path` corresponde a `/api/v1/scenarios/error` e se
`status_code` é `503`.

Para filtrar pelo ID exato retornado pela resposta HTTP, substitua
`TRACE_ID_FROM_RESPONSE` pelo valor hexadecimal de 32 caracteres:

~~~logql
{service_name="hybrid-observability-api"} |= "TRACE_ID_FROM_RESPONSE"
~~~

Confirme que o `trace_id` do log corresponde ao da resposta. A consulta utiliza
intencionalmente um filtro sobre a linha bruta, de modo que permaneça útil mesmo
quando o JSON do log está encapsulado pelo mecanismo de transporte de logs dos
contêineres. A consulta original de logs do dashboard utiliza
`{service_name="hybrid-observability-api"} | json`.

## 4. Inspecionar o trace correspondente no Tempo

Expanda o registro de log correspondente e selecione o link do campo derivado
`TraceID`. A fonte de dados do Loki é provisionada para extrair um `trace_id` de
32 caracteres e abrir esse trace no Tempo.

Como alternativa, abra o Grafana Explore, selecione `Tempo`, altere para o modo
de consulta por ID de trace e cole o valor retornado pela resposta HTTP.

Verifique:

1. O ID de trace é idêntico aos valores da resposta e do log.
2. O span de servidor representa a requisição HTTP para
   `/api/v1/scenarios/error` e registra a resposta de erro.
3. Os timestamps do trace coincidem temporalmente com a janela da requisição e do log.
4. A duração e a hierarquia de spans são coerentes com o comportamento observado
   da requisição.

Um HTTP 503 controlado é tratado na camada da aplicação; não é necessário que ele
produza um span filho separado de dependência. Para uma investigação específica de
dependências, utilize os cenários a seguir.

Na visualização do trace no Tempo, utilize `Logs for this trace`, quando disponível,
para retornar ao Loki e confirmar o log associado da aplicação. O mapeamento
provisionado `tracesToLogsV2` utiliza `service.name` / `service_name` e o ID de
trace para restringir os resultados.

## 5. Opcional: diagnosticar falhas de dependências

Execute um dos cenários utilizando a mesma sequência de métricas, logs e traces:

| Requisição | Status HTTP esperado | Log esperado da aplicação |
| --- | --- | --- |
| `/api/v1/scenarios/dependency?outcome=failure` | 502 | `dependency_failure` |
| `/api/v1/scenarios/dependency?outcome=timeout` | 504 | `dependency_timeout` |

Os cenários de dependências criam um span `dependency.simulated`. Inspecione-o
em conjunto com o span HTTP de servidor, compare o tipo de erro e o tempo
decorrido e identifique o `trace_id` correspondente nos logs estruturados.
São dependências simuladas, não serviços externos de rede.

## 6. Registrar o resultado da investigação

Registre os itens a seguir em uma issue sanitizada, um relatório de teste ou um
conjunto de evidências revisadas **somente após observá-los na plataforma em execução**:

| Evidência | Critério de aceitação |
| --- | --- |
| Resposta HTTP | 503 esperado, código de erro correto, ID de trace não nulo |
| Prometheus | Métrica por rota e status presente na janela de investigação |
| Loki | Log de erro da aplicação com caminho, status e ID de trace correspondentes |
| Tempo | Trace recuperável por esse ID exato, com detalhes correspondentes da requisição |
| Navegação reversa | A navegação do trace para os logs retorna o evento relacionado, se o link estiver disponível |

As capturas de tela podem mostrar os painéis do Grafana, a navegação do log para
o trace e a visualização do trace. Oculte informações sensíveis e não classifique
uma investigação manual não executada como um teste aprovado.

## Diagnóstico de problemas e limitações

- **Ausência de dados de métricas:** verifique o alvo `application-metrics` do
  Prometheus, aguarde múltiplas coletas de 15 segundos e inclua a requisição
  no intervalo de tempo selecionado.
- **Ausência de log de erro:** confirme a fonte de dados do Loki, o seletor de
  streams `{service_name="hybrid-observability-api"}`, o pipeline de logs dos
  contêineres e a saída de logs da aplicação.
- **Ausência de trace ou ID de trace nulo:** confirme `OTEL_SDK_DISABLED=false`,
  a configuração atual de amostragem, os endpoints do Collector e do Tempo,
  o atraso de ingestão e a retenção de traces.
- **Ausência do link TraceID:** verifique a configuração do campo derivado do Loki em
  `observability/grafana/provisioning/datasources/datasources.yaml` e
  inspecione a linha bruta do log em busca de um `trace_id` de 32 caracteres.
- **A navegação do trace para os logs não localiza o evento:** consulte o Loki
  diretamente pelo ID de trace, amplie a janela de tempo e verifique o mapeamento
  `service.name` → `service_name`.
- **HTTP 503 sem span de dependência:** isso é esperado para o endpoint direto de
  erro controlado; utilize `/dependency` para investigar spans aninhados.

Este runbook documenta um procedimento **manual** e reproduzível de correlação.
A verificação automatizada adicional em `scripts/validate-local-stack.py` gera um
novo HTTP 503 e valida o mesmo ID de trace na resposta, no evento do Loki e no
span HTTP de servidor do Tempo. Ela também verifica as métricas agregadas por rota
e status no Prometheus. A lógica auxiliar é coberta por testes unitários offline,
e uma execução local bem-sucedida da stack completa está documentada no
[Registro de validação da correlação HTTP](http-correlation-validation-2026-11-20.pt-BR.md).
Isso confirma a correlação no nível das APIs; o fluxo de navegação manual no Grafana
descrito anteriormente permanece um exercício separado, executado pelo operador.

Execute os testes offline com:

~~~bash
python -m unittest discover -s scripts/tests -v
~~~

Exemplares de métricas, alertas de produção, testes sustentados com k6 e exportação
para a nuvem não são pré-requisitos para este exercício local e não devem ser
descritos como funcionalidades implementadas.

## Referências

- [Observabilidade da aplicação](application-observability.pt-BR.md)
- [Validação da stack local](local-stack-validation.pt-BR.md)
- [Configuração da navegação de traces para logs no Grafana][grafana-trace-to-logs]
- [Consultas LogQL do Grafana Loki](https://grafana.com/docs/loki/latest/query/log_queries/)

[grafana-trace-to-logs]: https://grafana.com/docs/grafana/latest/datasources/tempo/configure-tempo-data-source/configure-trace-to-logs/
