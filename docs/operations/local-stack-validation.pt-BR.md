# Validação da stack local

**Idioma:** [English (US)](local-stack-validation.md) | **Português (Brasil)**

## Finalidade

O validador da stack local oferece uma verificação reproduzível de ponta a ponta
do Hybrid Observability Platform. Ele verifica não apenas se os contêineres estão
em execução, mas também se a aplicação consegue emitir métricas, logs e traces e
se cada sinal chega ao back-end local correspondente.

O validador foi projetado para executar de forma consistente no Windows, Linux,
macOS e GitHub Actions. Utiliza apenas a biblioteca padrão do Python e a CLI do Docker.

## Pré-requisitos

- Python 3.12 ou posterior;
- Docker Engine ou Docker Desktop com Docker Compose v2;
- daemon do Docker em execução;
- portas TCP de loopback do host `3000`, `3100`, `3200`, `4317`, `4318`, `8000`,
  `8888`, `8889`, `9090`, `13133` e `24224` disponíveis, além da porta UDP `24224`;
- permissão para construir imagens e iniciar contêineres.

O validador é executado independentemente da restrição de versão do Python do pacote da aplicação.
Execute todos os comandos a partir da raiz do repositório.

## Executar a validação

Windows PowerShell:

```powershell
python .\scripts\validate-local-stack.py
```

Linux ou macOS:

```bash
python3 ./scripts/validate-local-stack.py
```

Os back-ends de telemetria apresentam consistência eventual. Por padrão, o validador
aguarda até 60 segundos para que a telemetria gerada fique disponível para consulta.
Aumente esse intervalo em estações de trabalho ou executores de CI mais lentos:

```powershell
python .\scripts\validate-local-stack.py --telemetry-timeout 120
```

## Testes unitários offline de correlação

As verificações do parser são independentes do Docker e podem ser executadas em
qualquer máquina com Python 3.12 ou posterior:

```bash
python -m unittest discover -s scripts/tests -v
```

Os testes offline rejeitam IDs, eventos de erro, rotas, status e serviços
divergentes. Eles não verificam se o Collector em execução entrega a telemetria.
O workflow da aplicação no GitHub Actions executa esses testes sempre que o código
da aplicação ou dos scripts é alterado.

## Sequência de validação

As verificações são executadas em uma ordem fixa e interrompidas na primeira falha:

1. validar a configuração resolvida do Docker Compose;
2. construir e iniciar a stack local com Docker Compose;
3. confirmar que os seis serviços do Compose estão em execução e saudáveis;
4. consultar o endpoint de saúde do OpenTelemetry Collector;
5. consultar o endpoint de saúde do Prometheus;
6. consultar o endpoint de prontidão do Loki;
7. consultar o endpoint de prontidão do Tempo;
8. consultar o endpoint de saúde do Grafana;
9. consultar o endpoint de liveness da aplicação;
10. consultar o endpoint de readiness da aplicação;
11. confirmar que os alvos de coleta do Prometheus estão disponíveis;
12. gerar requisições determinísticas da aplicação, de latência e de erro controlado;
13. confirmar que as métricas personalizadas da aplicação chegaram ao Prometheus;
14. confirmar que os logs estruturados da aplicação chegaram ao Loki;
15. confirmar que os traces da aplicação chegaram ao Tempo;
16. emitir outra requisição HTTP 503 controlada, exigir seu `trace_id` na
    resposta JSON, confirmar a métrica por rota e status no Prometheus e
    verificar um log estruturado de erro no Loki e um span HTTP de servidor
    correspondente no Tempo com esse ID de trace exato.

O décimo sexto item é **uma verificação composta de correlação**. As 15
primeiras verificações e a verificação composta totalizam 16 verificações. As métricas do Prometheus são agregadas por
rota;
a correlação por requisição é estabelecida pela resposta, pelo Loki e pelo Tempo.
O novo parser de correlação é coberto por testes unitários offline. Uma execução
local de integração bem-sucedida, com 16/16 verificações aprovadas em 2026-11-20,
está documentada no
[Registro de validação da correlação HTTP](http-correlation-validation-2026-11-20.pt-BR.md).

O erro controlado gerado durante a validação é intencional. Uma resposta HTTP `503`
nesse cenário é esperada e utilizada para validar a telemetria de erros.

## Resultado bem-sucedido

Uma execução bem-sucedida termina com:

```text
Validation completed successfully: 16/16 checks passed.
The stack remains running and all named volumes are preserved.
```

O código de saída `0` significa que todas as verificações foram aprovadas.
O código de saída `1` significa que um pré-requisito estava ausente ou que uma
verificação de validação falhou.

O validador não interrompe a plataforma nem remove a telemetria após a conclusão.
Isso disponibiliza os sinais gerados para investigação no Grafana. Uma execução
local completa retornou `16/16 checks passed` em 2026-11-20; consulte o
[registro dessa execução](http-correlation-validation-2026-11-20.pt-BR.md).
A captura de tela de validação atualmente versionada pertence a uma execução anterior
e não deve ser apresentada como comprovação da verificação de correlação mais recente.

## Inspecionar a plataforma em execução

Após uma execução bem-sucedida, as principais interfaces locais são:

| Componente | URL |
| --- | --- |
| Documentação da API da aplicação | <http://127.0.0.1:8000/docs> |
| Grafana | <http://127.0.0.1:3000> |
| Prometheus | <http://127.0.0.1:9090> |

No modo local, o Grafana utiliza `admin` / `admin` por padrão, a menos que
`GRAFANA_ADMIN_USER` e `GRAFANA_ADMIN_PASSWORD` estejam definidos no ambiente.

## Interromper a stack com segurança

Interrompa e remova os contêineres e a rede do projeto, preservando todos os volumes nomeados:

```powershell
docker compose down
```

Não adicione `--volumes` ou `-v` quando os bancos de dados de telemetria e a configuração
do Grafana precisarem ser preservados. A remoção dos volumes nomeados exclui
permanentemente as métricas do Prometheus, os logs do Loki, os traces do Tempo e o
estado do Grafana armazenados localmente.

## Diagnóstico de problemas

### Docker indisponível

Confirme que o Docker Desktop ou o Docker Engine está em execução:

```powershell
docker version
docker compose version
```

### Um contêiner não está saudável

Inspecione o estado dos serviços e os logs recentes:

```powershell
docker compose ps
docker compose logs --tail 100 <service-name>
```

Substitua `<service-name>` por `app`, `otel-collector`, `prometheus`, `loki`, `tempo` ou
`grafana`.

### Telemetria não encontrada antes do timeout

Execute o validador com um timeout de telemetria maior:

```powershell
python .\scripts\validate-local-stack.py --telemetry-timeout 120
```

Se a falha persistir, inspecione os logs da aplicação e do Collector:

```powershell
docker compose logs --tail 100 app otel-collector
```

### Uma porta local já está em uso

Interrompa o processo ou a stack em conflito antes de tentar novamente. No Windows,
identifique o processo que utiliza uma porta com:

```powershell
Get-NetTCPConnection -LocalPort <port-number>
```
