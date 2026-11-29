# ADR 0003: Manter a telemetria local efêmera

**Idioma:** [English (US)](0003-store-telemetry-locally.md) | **Português (Brasil)**

- **Status:** Aceito
- **Data:** 2026-08-21

## Contexto

A plataforma produz dados de execução cujo volume cresce continuamente. O projeto precisa de um histórico suficiente para demonstrações e investigações de problemas, mas não de armazenamento para arquivamento de longo prazo. O crescimento ilimitado dos dados pode esgotar o espaço em disco local e aumentar os custos de nuvem.

## Decisão

Armazenar a telemetria de rotina em volumes Docker pertencentes ao projeto, com períodos de retenção explícitos:

| Back-end | Meta inicial |
|---|---:|
| Prometheus | 48 horas |
| Loki | 24 horas |
| Tempo | 24 horas |
| CloudWatch Logs, quando habilitado | 1 dia |

A telemetria de execução, os bancos de dados dos back-ends e os resultados gerados pelos testes de carga não são versionados no Git. Apenas painéis revisados, configurações, dados de teste (fixtures) e evidências sanitizadas devem fazer parte do repositório.

A retenção é combinada com amostragem de traces, controle dos níveis de log, limites de cardinalidade, duração limitada dos testes e monitoramento do armazenamento. Os comandos de limpeza devem atingir exclusivamente os volumes pertencentes a este projeto Docker Compose.

## Consequências

**Benefícios**

- uso previsível do espaço de armazenamento da estação de trabalho;
- menor exposição de dados coletados acidentalmente;
- cenários reproduzíveis substituem conjuntos de dados mantidos por longos períodos;
- demonstrações na nuvem permanecem orientadas ao controle de custos.

**Contrapartidas**

- a telemetria histórica expira;
- as evidências precisam ser revisadas e exportadas de forma deliberada;
- o comportamento da retenção varia conforme a versão de cada back-end e deve ser testado.

## Validação

- as configurações de retenção estão presentes na configuração efetiva de execução;
- os dados expirados tornam-se indisponíveis de acordo com o comportamento documentado de cada back-end;
- o uso do disco permanece dentro do limite definido para os testes;
- a limpeza remove os dados do projeto sem afetar volumes Docker não relacionados.
