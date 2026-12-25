# Template: Camada Semântica Apache Ossie (Nível 2 - YAML)

**Por:** Matheus Santos @matheuz.ia  
**Edição:** Dezembro de 2026  
**Parte do kit:** Guia Introdutório de Ontologia na Prática para Negócios e IA (Nível 2)  
**Base técnica:** Apache Ossie Core Metadata Specification `0.3.0.dev0` (em incubação na Apache Software Foundation desde 22/06/2026; schema oficial em [ossie-schema.json](https://github.com/apache/ossie/blob/main/core-spec/ossie-schema.json))

> **Aviso de maturidade (fato verificado em 23/12/2026):** a especificação Apache Ossie `0.3.0.dev0` ainda está em estágio *draft* (em desenvolvimento). Os dois arquivos YAML deste kit foram validados contra o JSON Schema oficial da especificação atual, mas nomes de campos podem evoluir até a versão estável `0.3.0`.

## Os arquivos deste nível

- [`template_camada_semantica_ossie.yaml`](template_camada_semantica_ossie.yaml): modelo em branco para copiar e adaptar.
- [`exemplo/exemplo_casa_verde_ossie.yaml`](exemplo/exemplo_casa_verde_ossie.yaml): exemplo preenchido da Casa Verde Café & Empório, uma **simulação ilustrativa de empresa fictícia**. Implementa as três tabelas (`clientes_crm`, `pedidos_erp` e `pagamentos_fin`) e as quatro regras de negócio da Seção 5 do guia introdutório.

## Quando usar este nível

Use o Nível 2 quando a empresa já passou do Mapa de Negócio em 1 página (Nível 1) e precisa de um arquivo estruturado e versionado (em Git, por exemplo) para alimentar ferramentas de BI, geradores de SQL, conversores (como dbt ou Snowflake) e agentes de IA a partir de uma única fonte de verdade.

Principais blocos do padrão Apache Ossie:

- **`datasets`**: liga cada entidade lógica à tabela física (`source`) e declara suas colunas/campos (`fields`) e métricas locais (`metrics`).
- **`relationships`**: declara as chaves de cruzamento (`from_columns`, `to_columns`) e a cardinalidade (`ManyToOne`, `OneToOne`, `OneToMany`) usando nomes de campos declarados.
- **`metrics`** (na raiz): métricas que combinam campos de mais de um dataset (usando `dataset.campo`).
- **`ai_context`**: sinônimos, exemplos de perguntas e regras em linguagem natural lidas diretamente por LLMs e agentes.
- **`expression.sql`**: expressão portátil no dialeto padrão `OSSIE_SQL_2026`.

## Como usar

1. Copie `template_camada_semantica_ossie.yaml` e substitua os nomes de exemplo (`sistema`, `esquema`, `coluna_...`) pelos nomes físicos da sua base.
2. Use `exemplo/exemplo_casa_verde_ossie.yaml` como referência de como declarar status, filtros de métricas, cardinalidade e avisos de duplicação por cruzamento.

## Como validar o seu arquivo YAML

1. Salve o arquivo preenchido como `.yaml`.
2. Valide a sintaxe YAML e a conformidade contra o JSON Schema oficial em [apache/ossie, pasta validation](https://github.com/apache/ossie/tree/main/validation) (ou usando o SDK Python do próprio repositório `apache/ossie`).
3. Passe pelos 10 itens do **Checklist de Validação Humana** (Seção 6 do guia introdutório) antes de conectar o arquivo a um agente de IA.
