# ADR 0004: Tornar opcional a exportação para a AWS

**Idioma:** [English (US)](0004-make-cloudwatch-export-optional.md) | **Português (Brasil)**

- **Status:** Aceito
- **Data:** 2026-08-21

## Contexto

A integração com CloudWatch e X-Ray demonstra um cenário híbrido útil, mas a exportação permanente acrescentaria custos,
necessidade de credenciais, dependência do fornecedor e duplicação do armazenamento ao fluxo normal de desenvolvimento.

## Decisão

O modo local é o padrão e não exige credenciais da AWS. O modo híbrido é habilitado explicitamente e acrescenta
exporters selecionados para CloudWatch e X-Ray, enquanto o pipeline local permanece ativo.

A habilitação do modo híbrido não deve exigir alterações no código-fonte da aplicação. O Terraform é responsável pelo
gerenciamento dos recursos da AWS, da retenção, das tags e da remoção dos recursos. A exportação é limitada por
amostragem, filtragem, controles de cardinalidade e janelas curtas de teste.

A presença de credenciais da AWS nunca deve habilitar a exportação automaticamente.

## Estado de implementação

Somente o modo local está implementado. O repositório atualmente não contém
infraestrutura AWS em Terraform nem exporters AWS habilitados. O design híbrido
aceito e seus critérios de validação abaixo permanecem planejados; não se
declara aqui nenhum resultado de testes de integração AWS, custos, falhas de
exporters ou limpeza de recursos.

## Consequências

### Benefícios

- o desenvolvimento de rotina permanece livre de dependências da nuvem e de cobranças por ingestão;
- a mesma instrumentação atende aos destinos locais e da AWS;
- a integração com a AWS permanece real, reproduzível e passível de remoção.

### Contrapartidas

- os dois modos de operação exigem validações separadas;
- a telemetria pode ser duplicada durante as execuções híbridas;
- as cotas e permissões da AWS e o comportamento dos exporters introduzem novos modos de falha.

## Validação

- o modo local não realiza chamadas às APIs da AWS;
- o modo híbrido exporta apenas os sinais e atributos aprovados;
- uma falha na AWS não interrompe a coleta local;
- a execução de `terraform destroy` e um inventário posterior à remoção confirmam a limpeza dos recursos;
- o custo e o volume de ingestão são revisados após cada janela de demonstração.

## Alternativas consideradas

- **CloudWatch como back-end principal:** rejeitada por entrar em conflito com a prioridade dada à operação local.
- **Exportação dupla permanentemente ativa:** rejeitada devido ao custo e à duplicação desnecessária.
- **Ausência de integração com a AWS:** rejeitada porque a observabilidade híbrida faz parte do escopo do projeto.
