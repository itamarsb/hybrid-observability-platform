# ADR 0002: Utilizar uma stack local de observabilidade com Grafana

**Idioma:** [English (US)](0002-use-prometheus-instead-of-mimir.md) | **Português (Brasil)**

- **Status:** Aceito
- **Data:** 2026-08-21

## Contexto

A versão inicial é um ambiente de desenvolvimento de nó único, destinado a demonstrações reproduzíveis e investigações
de curta duração. Não exige escalabilidade horizontal, multitenancy (multi-inquilino) ou armazenamento de longo prazo.

## Decisão

Utilizar Prometheus para métricas, Loki para logs, Tempo para traces e Grafana para visualização e correlação. Executar
a stack localmente com Docker Compose e versões fixadas das imagens.

O Prometheus é preferido ao Mimir como back-end inicial de métricas porque a carga de trabalho prevista pode ser
atendida por uma única instância e não justifica os serviços adicionais e o custo operacional do Mimir.

## Estado de implementação

A stack local e as fontes de dados provisionadas estão implementadas. A execução
de integração documentada de 2026-11-20 verifica métricas no nível da rota e a
correlação da mesma requisição entre a resposta, os logs do Loki e um trace no
Tempo. Os exemplares de métricas do Prometheus não são necessários nem validados
por essa verificação. A navegação por links no Grafana, a navegação reversa e a
persistência após reinicialização exigem evidências separadas. Os critérios de
validação abaixo descrevem a aceitação pretendida. Consulte o
[Registro de validação da correlação HTTP](../operations/http-correlation-validation-2026-11-20.pt-BR.md).

## Consequências

### Benefícios

- linguagens de consulta e fluxos de trabalho operacionais amplamente utilizados;
- baixo custo de implantação para um laboratório de nó único;
- separação clara entre coleta, armazenamento e visualização;
- um caminho prático para o uso de exemplares (exemplars) e a navegação entre sinais de telemetria.

### Contrapartidas

- ausência de alta disponibilidade e escalabilidade horizontal;
- os volumes locais são descartáveis e não constituem um backup;
- a capacidade é limitada pelo host que executa o Docker.

## Validação

- cada serviço passa por uma verificação de saúde ou de prontidão;
- as fontes de dados do Grafana são provisionadas a partir de arquivos versionados;
- uma requisição de teste pode ser rastreada a partir de uma métrica ou de um exemplar até um trace e seus logs
  relacionados;
- testes de reinicialização confirmam o comportamento de persistência documentado.

## Quando reavaliar a decisão

Considerar o Mimir ou outro back-end escalável somente se os requisitos medidos incluírem multitenancy, alta
disponibilidade, retenção de longo prazo ou um volume de ingestão superior à capacidade de uma única instância do
Prometheus.
