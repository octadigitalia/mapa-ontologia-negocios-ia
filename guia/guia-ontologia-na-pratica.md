# Guia Introdutório: Ontologia na Prática para Negócios e IA

**Por:** Matheus Santos @matheuz.ia  
**Edição:** Dezembro de 2026  
**Para quem é este guia:** gestores, donos de PMEs, consultores de negócio e líderes técnicos dando os primeiros passos com IA sobre dados da própria empresa  
**Base de evidências:** síntese de 22 fontes primárias (artigos revisados, benchmarks independentes e especificações técnicas até dezembro de 2026, listadas na Seção 8)

---

## Como ler e usar este guia

Este guia existe para resolver um problema concreto: fazer a IA responder perguntas sobre a sua empresa e executar tarefas operacionais com precisão, sem inventar fórmulas nem misturar dados errados. Ele foi desenhado para quem está começando do zero, sem exigir formação em ciência da computação nem compra de plataformas caras.

Ao longo do texto, mantemos uma separação clara entre:

- **Fato:** resultado verificado em artigo revisado, benchmark ou documentação oficial (sempre com o nível de evidência indicado).
- **Inferência:** conclusão prática tirada diretamente das fontes.
- **Recomendação:** sugestão prática de método para aplicar em PMEs e operações reais.

Junto com este guia, você recebe dois templates separados, prontos para copiar e adaptar para a sua empresa:

1. **Template: Mapa de Negócio em 1 Página (Nível 1 - Markdown)**, para começar hoje mesmo sem código (`nivel-1-markdown/`).
2. **Template: Camada Semântica Apache Ossie (Nível 2 - YAML)** (acompanhado dos arquivos `.yaml` prontos para copiar), para times que já usam SQL, BI ou agentes conectados a bancos de dados (`nivel-2-yaml/`).

---

## 1. O que é ontologia no dia a dia de uma empresa

**Fato (base conceitual sólida).** Na computação e na IA, uma ontologia é "uma especificação formal e explícita de uma conceitualização compartilhada" (Gruber, 1993; Studer, Benjamins e Fensel, 1998). Guarino (1998) resume a ideia como um artefato de engenharia formado por um vocabulário e regras explícitas sobre o significado de cada termo.

Traduzindo para a rotina de uma empresa: **ontologia é um acordo escrito sobre quais coisas existem no negócio, como elas se chamam, como se ligam umas às outras, onde moram nos sistemas e quais regras precisam obedecer**, em um formato que tanto pessoas quanto a IA leem do mesmo jeito.

Sem esse acordo, cada área fala uma língua. O comercial chama de "cliente ativo" quem comprou nos últimos 90 dias; o CRM marca como "ativo" todo cadastro que não foi excluído; o financeiro conta apenas quem pagou boleto no mês. Quando você conecta uma IA nesses dados, ela não sabe qual dessas versões é a oficial e chuta uma delas em silêncio.

### Glossário, taxonomia, ontologia e grafo não são a mesma coisa

| Conceito | O que faz, em uma frase | Exemplo simples (cafeteria / empório) |
| --- | --- | --- |
| **Glossário** | Lista termos e definições em texto livre | "Cliente ativo: cliente com pedido faturado nos últimos 90 dias" |
| **Taxonomia** | Organiza categorias em árvore ("é um tipo de") | Produto > Café > Café Especial em Grãos |
| **Ontologia** | Define conceitos, relações variadas, regras e onde cada dado mora | Cliente *faz* Pedido; Pedido *tem* Status; Pagamento *quita* Pedido (N:1); Receita Líquida = Bruto menos Desconto, só em pedidos `faturado` |
| **Grafo de conhecimento** | Os dados reais da empresa preenchidos segundo a ontologia (Hogan et al., 2021) | Padaria Aurora *fez* Pedido 5001 em 05/11/2026; Parcela 901 *quitou* parte do Pedido 5001 |

**Inferência.** A ontologia é o mapa das regras; o grafo é o território preenchido com dados reais. Para começar a colher resultados com IA em uma PME, você quase sempre precisa do mapa bem feito, e raramente precisa montar um banco de grafo completo logo na largada.

---

## 2. Por que modelos de IA de ponta continuam errando sem ontologia

Uma dúvida comum em 2026 é: "Os modelos novos já não são inteligentes o bastante para ler minhas planilhas e bancos direto?" As evidências empíricas recentes mostram que não.

- **Fato (evidência moderada, independente).** No benchmark independente *OntologyBench* (Gao et al., dez. 2026, arXiv:2612.10226), avaliado em 311 perguntas sobre 109 bases corporativas reais, fornecer uma ontologia validada por humanos elevou o acerto em todas as cinco configurações de agentes de ponta testadas em **+8,2 a +13,2 pontos percentuais** (p < 0,05), chegando a 95,2% (Codex + GPT-6.1-sol) e 96,5% (Claude Code + Claude Opus 5.5).
- **Fato (evidência fraca a moderada, conflito de interesse por ser estudo de fornecedor).** Em um teste pareado publicado pela Cube (Rumiantsau e Fokeev, abr. 2026, arXiv:2604.25149), um único documento Markdown de 4 KB com definições de negócio elevou o acerto de Claude Opus 4.7, Claude Sonnet 4.6 e GPT-5.4 de **45,5% a 50,5%** para **67,7% a 68,7%** (+17 a +23 pontos percentuais, p < 0,01). O documento explicou muito mais da melhora do que trocar de modelo.
- **Fato (evidência moderada, independente).** Em 332 tarefas do Spider 2.0-Lite (Khoeurn et al., nov. 2026, arXiv:2611.41327), bastou trocar nomes amigáveis de colunas por códigos crípticos (como acontece em quase todo ERP) para derrubar o acerto do Gemini 3.1 Pro de **76,8% para 22,2%**.
- **Fato (evidência fraca a moderada, coautoria comercial).** No estudo *AgentOnto* (Pan et al., out. 2026, arXiv:2610.23317), usar ontologia para validar consultas e recusar pedidos sem suporte derrubou o **erro semântico silencioso** (quando a IA devolve um número errado com cara de certo, sem dar erro técnico) de **80,1% para 5,5%**.
- **Fato (evidência moderada, independente).** A grande virada de 2026 é o alerta de **transferência negativa**: no *OntologyBench* (Gao et al., dez. 2026), ontologias geradas apenas por IA, sem curadoria humana, não deram ganho estatístico e frequentemente **pioraram** o agente em perguntas que ele acertaria nos dados brutos. Mais de um terço da diferença para o resultado humano veio de erros induzidos pela ontologia automática (especialmente quando a precisão dos cruzamentos entre tabelas ficou abaixo de 80%). O estudo também mostrou que o que mais pesa é a **ancoragem física** (nomes exatos de tabelas, colunas e ligações) e não abstrações filosóficas bonitas.

### O que a evidência ainda NÃO provou (transparência obrigatória)

**Fato.** Até dezembro de 2026, não existe estudo independente revisado por pares medindo retorno financeiro (ROI em reais ou dólares) de ontologias ou grafos de conhecimento em empresas, menos ainda em PMEs. Os números de ROI que circulam no mercado (como "320% em 3 anos" ou "67% dos projetos abandonados") vêm de material de fornecedores, amostras minúsculas ou blogs sem fonte primária auditável. **Recomendação:** adote ontologia para reduzir erro operacional, retrabalho e risco de decisão baseada em número errado, nunca a partir de promessas mágicas de ROI percentual.

---

## 3. A Escada de Complexidade: comece pequeno, suba só se precisar

**Recomendação (baseada em OntologyBench 2026, Vidal et al. 2026 e Kumar et al. 2026).** O erro mais caro de quem começa com ontologia é pular direto para ferramentas complexas de grafo ou padrões formais pesados. Use a escada de quatro níveis abaixo e pare no degrau mais simples que resolve suas perguntas.

| Nível | Formato prático | Quando usar | Esforço inicial típico* |
| --- | --- | --- | --- |
| **Nível 1: Mapa de Negócio em 1 página** | Documento Markdown estruturado (1 a 2 páginas) | Ponto de partida para quase toda PME, consultoria ou assistente de IA que lê planilhas, CRM ou ERP | Baixo (alguns dias de levantamento e validação) |
| **Nível 2: Camada Semântica Executável** | Arquivo YAML padronizado (ex.: Apache Ossie ou dbt MetricFlow) | Quando vários painéis de BI, consultas SQL ou agentes precisam calcular exatamente as mesmas métricas sem divergência | Médio (1 a 3 semanas com apoio técnico) |
| **Nível 3: Camada Operacional para Agentes** | Regras de objetos + ações permitidas + travas de permissão | Quando agentes não apenas leem dados, mas executam ações (criar pedido, atualizar status, emitir cobrança) | Médio (por fluxo automatizado) |
| **Nível 4: Ontologia Formal e Grafo** | RDF, OWL, SHACL e, em textos longos, GraphRAG | Apenas para integração pesada entre muitos sistemas heterogêneos, exigência regulatória forte ou acervos imensos com raciocínio em múltiplos saltos implícitos | Alto (meses e manutenção dedicada) |

*Nota: os prazos da tabela são estimativas práticas de planejamento sem estudo empírico de referência; o modelo ONTOCOM (Simperl et al., 2012, evidência moderada pré-LLM) mostra que o esforço cresce principalmente com a complexidade do domínio e o tempo para alinhar consenso entre especialistas.*

### Entendendo o Nível 3 sem comprar plataforma cara

Na documentação corporativa da Palantir Foundry (material de fornecedor, evidência fraca para resultados, mas útil como desenho conceitual), uma ontologia operacional separa três camadas:

1. **Semântica (os substantivos):** quais objetos existem, seus atributos e como se ligam (ex.: Cliente, Pedido, Pagamento).
2. **Cinética (os verbos):** quais ações pessoas ou agentes podem executar sobre esses objetos (ex.: aprovar orçamento, cancelar pedido).
3. **Dinâmica (as travas):** quem pode ver, aprovar ou alterar cada coisa, e sob qual condição.

**Inferência (apoiada em OGDA, Zhang et al., nov. 2026).** No benchmark KramaBench, restringir explicitamente onde o agente pode mexer e quais dados ele acessa respondeu por 12,06 dos 16,60 pontos de ganho total. Você não precisa de uma plataforma milionária para aplicar isso: basta uma tabela clara de permissões e regras por agente ligada ao seu Mapa de Negócio.

### Por que NÃO começar pelo Nível 4 (GraphRAG, RDF e OWL)

- **Fato (evidência moderada a forte, independente).** Uma auditoria aceita no ECIR 2027 (Kumar et al., dez. 2026, arXiv:2612.35738) mostrou que busca vetorial comum (RAG denso) empata com frameworks sofisticados de GraphRAG (como HippoRAG 2) em três de cinco benchmarks multi-hop clássicos; o grafo só compensa em cadeias seriais com dois ou mais saltos implícitos de informação.
- **Fato (evidência fraca a moderada).** Outro estudo recente (Lightfoot, Allu, dez. 2026, arXiv:2611.11010v4) mostrou o custo escondido de manter grafos automáticos: apagar apenas 10% de uma base de 11.402 trechos consumiu 3,7 horas e 2.187 chamadas de LLM no LightRAG.
- **Fato (verificado em w3.org em 23/12/2026).** As atualizações W3C RDF 1.2, SPARQL 1.2 e SHACL 1.2 ainda estavam em fase de rascunho/candidato, sem status de Recomendação final.

### 5 sinais de que você NÃO precisa de uma ontologia agora

1. A empresa tem apenas uma planilha ou um sistema único bem organizado, sem conflito de termos entre áreas.
2. As perguntas para a IA são buscas simples de texto ("qual é a política de devolução?"): RAG comum resolve mais barato (Han et al., 2025; Xiang et al., ICLR 2026).
3. Ninguém na empresa será dono de atualizar o documento quando mudar uma regra ou uma coluna no ERP.
4. O processo interno muda toda semana e nem a diretoria concorda sobre o que é uma venda fechada (resolva o acordo humano antes de documentar para a IA).
5. A motivação é "ter um grafo porque está na moda", sem uma lista concreta de decisões ou perguntas que hoje dão erro.

---

## 4. Método passo a passo em 5 etapas (do zero ao mapa pronto)

Este roteiro combina o que há de mais prático em três metodologias consolidadas:

- **Ontology Development 101** (Noy e McGuinness, 2001, Stanford): começar pelo escopo e pelas *perguntas de competência* em vez de tentar modelar a empresa inteira.
- **LOT Methodology** (Poveda-Villalón et al., 2022): ciclos curtos e iterativos guiados por um documento enxuto de requisitos (ORSD).
- **SABiO** (Falbo, 2014, UFES, Brasil): separar primeiro a *ontologia de referência* (acordo humano em linguagem clara) da *ontologia operacional* (o arquivo técnico que o sistema lê).

### Etapa 1: Defina o escopo e liste 10 a 15 perguntas de competência

Não tente mapear toda a empresa de uma vez. Escolha um processo doloroso (por exemplo: fechamento comercial e financeiro mensal). Escreva de 10 a 15 perguntas reais que o gestor faz toda semana e que hoje geram divergência ou trabalho manual.

Exemplos bons de perguntas de competência:

- "Qual foi a receita líquida do mês passado, separada por B2B e B2C?"
- "Quantos clientes ativos temos hoje?"
- "Qual foi o valor efetivamente recebido em caixa neste mês?"

Regra de ouro: se um termo ou tabela não ajuda a responder nenhuma das perguntas da lista, ele **fica de fora** da primeira versão.

### Etapa 2: Reaproveite antes de inventar do zero

**Fato.** O segundo passo clássico do *Ontology Development 101* é checar modelos já prontos. Para empresas, duas referências abertas ajudam muito como inspiração estrutural sem burocracia:

- **gist** (Semantic Arts, licença aberta CC BY 4.0): ontologia corporativa minimalista com cerca de 100 conceitos universais (Pessoas, Organizações, Contratos, Compromissos, Eventos, Ofertas e Medidas), ótima para não misturar conceitos parecidos.
- **Schema.org** (Guha, Brickley e Macbeth, 2016): vocabulário leve já adotado na web para produtos, serviços, ofertas e avaliações.

Você não precisa copiar esses padrões em código OWL na primeira semana; use-os como referência de clareza para separar coisas diferentes (por exemplo: um *Pedido* é um acordo comercial; um *Pagamento* é um evento financeiro ligado a ele).

### Etapa 3: Feche o acordo de negócio no papel (Ontologia de Referência)

Seguindo o princípio do SABiO, antes de abrir qualquer banco de dados, alinhe entre os responsáveis das áreas:

- Quais são as entidades centrais (geralmente 3 a 6 na primeira versão: Cliente, Pedido, Produto, Pagamento).
- Quais apelidos e sinônimos a equipe usa ("faturamento líquido", "vendas líquidas", "receita de produtos").
- Qual é a definição exata de cada métrica, incluindo **o que entra e o que fica de fora** (frete, descontos, cancelamentos, estornos, pedidos de teste).

### Etapa 4: Faça a ancoragem física (onde cada dado mora de verdade)

**Fato (OntologyBench, dez. 2026).** Esta é a etapa que separa um glossário inútil de uma camada semântica que realmente melhora a IA. Para cada conceito e métrica da Etapa 3, anote com precisão cirúrgica:

- **Fonte oficial (sistema e tabela/planilha):** qual sistema manda quando dois lugares discordam.
- **Nome exato das colunas físicas:** exatamente como aparecem no arquivo ou banco (`st_ped`, `vl_bruto`, `cod_cli`).
- **Chaves de cruzamento e cardinalidade:** quais colunas ligam uma tabela à outra e se a relação é 1 para 1, N para 1 ou 1 para N. É aqui que se evita multiplicar valores por acidente.
- **Filtros obrigatórios, moeda e fuso horário:** por exemplo, `st_ped = 'faturado'`, valores em `BRL`, datas em `America/Sao_Paulo`.

### Etapa 5: Valide com humanos, teste "antes e depois" e nomeie um dono

Nunca coloque uma ontologia gerada por IA direto em produção. Revise cada coluna e cada cruzamento com quem conhece os dados (a Seção 6 deste guia traz o checklist completo). Em seguida, rode 5 perguntas novas (que não foram usadas como exemplo durante a montagem) na IA **sem** o mapa e **com** o mapa, comparando o resultado com o fechamento oficial da empresa. Por fim, defina quem atualiza o arquivo sempre que o ERP ou uma regra comercial mudar.

---

## 5. Caso prático ponta a ponta: Casa Verde Café & Empório (simulação ilustrativa)

Para sair da teoria, veja uma simulação ilustrativa completa de uma PME fictícia que vende café para empresas (B2B) e consumidores finais (B2C). Ela opera com três bases típicas de pequena empresa (que podem ser três tabelas SQL ou três planilhas exportadas):

### As 3 tabelas brutas da empresa

**1. `clientes_crm` (Cadastro no CRM)**

| cod_cli | nm_razao | tipo_seg | cad_ativo | dt_cad |
| --- | --- | --- | --- | --- |
| 101 | Padaria Aurora | B2B | 1 | 2025-03-10 |
| 102 | Bistrô Central | B2B | 1 | 2025-05-22 |
| 103 | Mercado Sol | B2B | 1 | 2024-11-05 |
| 104 | Mariana Silva | B2C | 1 | 2026-01-14 |
| 105 | Café do Bairro | B2B | 0 | 2024-08-01 |
| 106 | Hotel Serra | B2B | 1 | 2025-07-19 |

**2. `pedidos_erp` (Pedidos no ERP)**

| id_ped | cod_cli | dt_emis | st_ped | vl_bruto (BRL) | vl_desc (BRL) | vl_frete (BRL) |
| --- | --- | --- | --- | --- | --- | --- |
| 5001 | 101 | 2026-11-05 | faturado | 4.200,00 | 200,00 | 150,00 |
| 5002 | 102 | 2026-11-12 | faturado | 3.100,00 | 100,00 | 120,00 |
| 5003 | 104 | 2026-11-18 | faturado | 650,00 | 50,00 | 30,00 |
| 5004 | 101 | 2026-11-24 | faturado | 2.500,00 | 0,00 | 100,00 |
| 5005 | 102 | 2026-11-26 | cancelado | 5.000,00 | 0,00 | 150,00 |
| 5006 | 103 | 2026-11-28 | orcamento | 3.800,00 | 300,00 | 100,00 |
| 4990 | 101 | 2026-10-10 | faturado | 2.000,00 | 0,00 | 100,00 |
| 4810 | 103 | 2026-07-15 | faturado | 1.800,00 | 0,00 | 80,00 |

**3. `pagamentos_fin` (Parcelas no Financeiro)**  
*Cada pedido faturado gera 1 ou 2 parcelas de boleto, e o boleto inclui o frete.*

| id_pag | id_ped | parcela | dt_pag | vl_pago (BRL) | st_pag |
| --- | --- | --- | --- | --- | --- |
| 901 | 5001 | 1 | 2026-11-05 | 2.075,00 | liquidado |
| 902 | 5001 | 2 | 2026-12-05 | 2.075,00 | aberto |
| 903 | 5002 | 1 | 2026-11-12 | 1.560,00 | liquidado |
| 904 | 5002 | 2 | 2026-12-12 | 1.560,00 | aberto |
| 905 | 5003 | 1 | 2026-11-18 | 630,00 | liquidado |
| 906 | 5004 | 1 | 2026-11-24 | 1.300,00 | liquidado |
| 907 | 5004 | 2 | 2026-12-24 | 1.300,00 | aberto |

### As 4 armadilhas escondidas nesses dados

1. **Status misturados na tabela de pedidos:** `pedidos_erp` guarda pedidos `faturado`, `cancelado` e `orcamento` juntos.
2. **Fórmula da Receita Líquida:** na Casa Verde, Receita Líquida é `vl_bruto - vl_desc` (sem frete), apenas para `st_ped = 'faturado'`.
3. **Duplicação por cruzamento (erro de cardinalidade / fan-out):** `pagamentos_fin` tem várias parcelas para o mesmo `id_ped`. Quem junta `pedidos_erp` direto com `pagamentos_fin` e soma `vl_bruto - vl_desc` duplica os pedidos parcelados em duas vezes.
4. **Falso "cliente ativo" no CRM:** a coluna `cad_ativo = 1` apenas indica que o cadastro não foi arquivado. Na regra comercial da empresa, cliente ativo é quem tem pelo menos 1 pedido `faturado` nos últimos 90 dias (em 01/12/2026, compras a partir de 02/09/2026).

### O que acontece na prática: Antes vs. Depois do Mapa de Negócio

**Pergunta do gestor (em 01/12/2026):** *"Qual foi nossa receita líquida, nosso ticket médio e quantos clientes ativos temos em novembro de 2026? Quanto entrou de caixa no mês?"*

| Indicador (nov/2026) | Sem ontologia (erros silenciosos típicos da IA) | Com Mapa de Negócio validado | Desvio evitado |
| --- | --- | --- | --- |
| **Receita Líquida** | **R$ 19.250,00** (somando `vl_bruto` de todas as 6 linhas de nov, com cancelado e orçamento) | **R$ 10.100,00** (B2B: R$ 9.500,00 / 94,1%; B2C: R$ 600,00 / 5,9%) | +90,6% de erro |
| **Receita Líquida (se IA cruza pedidos + pagamentos sem agrupar)** | **R$ 19.600,00** (pedidos 5001, 5002 e 5004 somados 2x por terem 2 parcelas) | **R$ 10.100,00** (regra proíbe somar pedidos após join direto com parcelas) | +94,1% de erro |
| **Ticket Médio** | **R$ 3.208,33** (R$ 19.250,00 dividido por 6 linhas) | **R$ 2.525,00** (R$ 10.100,00 dividido por 4 pedidos faturados) | +27,1% de erro |
| **Clientes Ativos (em 01/12/2026)** | **5 clientes** (usando `cad_ativo = 1` no CRM, incluindo quem não compra desde julho ou nunca comprou) | **3 clientes** (cod_cli 101, 102 e 104, com pedido faturado nos últimos 90 dias) | +66,7% de erro |
| **Caixa Recebido em nov/2026** | Confundido com faturamento ou somando parcelas em aberto | **R$ 5.565,00** (soma de `vl_pago` onde `st_pag = 'liquidado'` e `dt_pag` em nov/2026) | Separa competência de caixa |

Repare no ponto mais perigoso: em nenhum dos erros da segunda coluna o sistema travou ou mostrou mensagem de falha. Todos os números pareciam plausíveis. Esse é exatamente o **erro semântico silencioso** que a literatura de 2026 documenta.

### Como esse exemplo fica nos Níveis 1, 2 e 3

- **No Nível 1 (Markdown de 1 página):** você escreve essas regras em texto estruturado (as fontes oficiais, os nomes exatos das colunas, a regra `st_ped = 'faturado'`, o aviso de cardinalidade N:1 de `pagamentos_fin` para `pedidos_erp` e a fórmula da receita líquida) e entrega o arquivo no contexto da IA. O modelo pronto para preencher está em `nivel-1-markdown/mapa-de-negocio-1-pagina.md`.
- **No Nível 2 (YAML Apache Ossie):** as mesmas regras viram um arquivo versionado e validável por máquina (`casa_verde_comercial_financeiro`), com `datasets`, `fields`, `relationships` (`cardinality: ManyToOne`), `metrics` e blocos `ai_context`. O modelo completo, validado contra o JSON Schema oficial do Apache Ossie `0.3.0.dev0`, está em `nivel-2-yaml/exemplo/exemplo_casa_verde_ossie.yaml`, e o modelo em branco em `nivel-2-yaml/template_camada_semantica_ossie.yaml`.
- **No Nível 3 (Operação com agentes):** você acopla uma matriz simples de ações permitidas:

| Agente | Pode ler | Pode executar sozinho | Exige aprovação humana | Proibido |
| --- | --- | --- | --- | --- |
| **Agente Comercial** | `clientes_crm`, `pedidos_erp` | Criar rascunho de `orcamento` | Converter orçamento em `faturado` | Alterar preço ou apagar pedido |
| **Agente Financeiro** | `pedidos_erp`, `pagamentos_fin` | Enviar lembrete de parcela `aberto` | Dar baixa manual ou conceder desconto | Alterar cadastro fiscal ou cancelar nota |

---

## 6. Checklist de validação humana (antes de liberar para a IA)

**Recomendação (derivada diretamente das falhas de transferência negativa observadas no OntologyBench, dez. 2026).** Se uma IA ajudou a gerar o primeiro rascunho do seu mapa, passe por estes 10 itens antes de colocá-lo em uso:

1. **Conferência física de nomes:** 100% dos nomes de tabelas, abas e colunas no mapa batem letra por letra com o sistema real?
2. **Fonte oficial definida:** para cada entidade (Cliente, Pedido, Pagamento), está escrito qual sistema vence se houver conflito entre duas bases?
3. **Chaves de cruzamento auditadas:** toda ligação entre tabelas indica as duas colunas exatas e a cardinalidade (`1:1`, `N:1` ou `1:N`)?
4. **Proteção contra duplicação (fan-out):** todo relacionamento onde um registro se multiplica (como Pedido para Parcelas ou Pedido para Itens) tem aviso explícito para não somar valores da tabela "pai" após o cruzamento?
5. **Filtros de exclusão declarados:** pedidos cancelados, orçamentos, estornos, devoluções e contas de teste estão explicitamente excluídos das métricas oficiais?
6. **Fórmulas sem ambiguidade:** cada métrica deixa claro se entra ou sai frete, imposto, desconto e taxa de cartão?
7. **Unidade, moeda e fuso horário:** está declarado se os valores são em BRL (reais ou centavos), percentuais (0 a 1 ou 0 a 100) e qual fuso horário define o fechamento do mês?
8. **Sinônimos e falsos amigos mapeados:** colunas com nomes enganosos (como `cad_ativo` no CRM) têm aviso expresso explicando o que elas **não** significam?
9. **Teste cego com 5 perguntas novas:** o mapa foi testado em 5 perguntas reais que não entraram nos exemplos, comparando a resposta da IA com o número auditado pelo gestor?
10. **Dono e data de revisão:** existe uma pessoa responsável e uma cadência (ex.: revisão mensal ou a cada mudança no ERP) para manter o mapa vivo?

---

## 7. Glossário rápido

- **Ancoragem física:** ligação exata entre um conceito de negócio ("Receita Líquida") e as tabelas, colunas, filtros e chaves onde o dado realmente existe.
- **Camada semântica:** tradutor estruturado entre os termos do negócio e os sistemas de dados, usado por pessoas, painéis de BI e agentes de IA.
- **Cardinalidade:** regra que diz quantos registros de uma tabela se ligam a quantos da outra (por exemplo, muitos pagamentos para um pedido, `ManyToOne`).
- **Erro semântico silencioso:** quando a IA entrega uma resposta numericamente errada sem acusar erro técnico, porque interpretou mal uma coluna, um filtro ou um cruzamento.
- **Fan-out (duplicação por cruzamento):** erro de soma que ocorre ao cruzar uma tabela principal com uma tabela filha de múltiplas linhas (como parcelas ou itens) sem agrupar antes.
- **Ontologia de referência vs. operacional:** separação proposta pelo método SABiO entre o modelo conceitual de entendimento humano (no papel) e o artefato técnico lido por sistemas.
- **Pergunta de competência:** pergunta concreta de negócio que a ontologia precisa ser capaz de responder; define o escopo do projeto.
- **Transferência negativa:** fenômeno medido em 2026 no qual uma ontologia imprecisa (em especial gerada só por IA) faz o agente acertar menos do que se consultasse os dados brutos.

---

## 8. Referências verificadas

1. **Gruber, T. R. (1993).** A Translation Approach to Portable Ontology Specifications. *Knowledge Acquisition*, 5(2), 199-220. https://tomgruber.org/writing/ontolingua-kaj-1993/
2. **Guarino, N. (1998).** Formal Ontology and Information Systems. *Proceedings of FOIS'98*, IOS Press, 3-15. https://www.loa.istc.cnr.it/wp-content/uploads/2020/03/FOIS98.pdf
3. **Studer, R., Benjamins, V. R., & Fensel, D. (1998).** Knowledge Engineering: Principles and Methods. *Data & Knowledge Engineering*, 25(1-2), 161-197. https://core.ac.uk/download/148656454.pdf
4. **Noy, N. F., & McGuinness, D. L. (2001).** *Ontology Development 101: A Guide to Creating Your First Ontology*. Stanford Knowledge Systems Laboratory Technical Report KSL-01-05. https://protege.stanford.edu/publications/ontology_development/ontology101.html
5. **Simperl, E., Bürger, T., Hangl, S., Wörgl, S., & Popov, I. (2012).** ONTOCOM: a reliable cost estimation method for ontology development projects. *Journal of Web Semantics*, 16, 1-16. https://eprints.soton.ac.uk/351593
6. **Falbo, R. A. (2014).** SABiO: Systematic Approach for Building Ontologies. *Proceedings of the 1st Joint Workshop ONTO.COM / ODISE on Ontologies in Conceptual Modeling and Information Systems Engineering (CEUR-WS Vol. 1301)*.
7. **Guha, R. V., Brickley, D., & Macbeth, S. (2016).** Schema.org: Evolution of Structured Data on the Web. *Communications of the ACM*, 59(2), 44-51. https://doi.org/10.1145/2844544
8. **Hogan, A., Blomqvist, E., Cochez, M., et al. (2021).** Knowledge Graphs. *ACM Computing Surveys*, 54(4), art. 71. https://doi.org/10.1145/3447772
9. **Poveda-Villalón, M., Fernández-Izquierdo, A., Fernández-López, M., & García-Castro, R. (2022).** LOT: An industrial oriented ontology engineering framework. *Engineering Applications of Artificial Intelligence*, 111, 104755. https://doi.org/10.1016/j.engappai.2022.104755 (Portal e template ORSD: https://lot.linkeddata.es/ e https://github.com/oeg-upm/LOT-resources/tree/master/ORSD)
10. **Semantic Arts.** *gist: Minimalist Upper Ontology for the Enterprise* (CC BY 4.0). https://github.com/semanticarts/gist
11. **Palantir Technologies.** *Foundry Ontology Documentation* (documentação de fornecedor). https://palantir.com/docs/foundry/ontology/overview/
12. **Han, H., Ma, L., Wang, Y., et al. (2025).** RAG vs. GraphRAG: A Systematic Evaluation and Key Insights. https://arxiv.org/abs/2502.11371
13. **Xiang, Z., Wu, C., Zhang, Q., et al. (2026).** When to use Graphs in RAG: A Comprehensive Analysis for Graph Retrieval-Augmented Generation. *ICLR 2026*. https://arxiv.org/abs/2506.05690
14. **Vidal, V. M. P., et al. (mar. 2026).** Incremental Semantic Views (pay-as-you-go). *Journal of Information and Data Management (JIDM/SBC)*, 17(1). https://doi.org/10.5753/jidm.2026.5971
15. **Rumiantsau, A., & Fokeev, P. (abr. 2026).** Estudo pareado sobre camada semântica em Markdown de 4 KB (Cube, conflito de interesse). https://arxiv.org/abs/2604.25149
16. **Pan, et al. (out. 2026).** AgentOnto: agentes com validação ontológica e redução de erro semântico silencioso (coautoria comercial). https://arxiv.org/abs/2610.23317
17. **Zhang, et al. (nov. 2026).** OGDA: Ontology-Guided Data Agents no KramaBench. https://arxiv.org/abs/2611.12114
18. **Khoeurn, et al. (nov. 2026).** Ablação de ferramentas e mapeamento semântico no Spider 2.0-Lite. https://arxiv.org/abs/2611.41327
19. **Allu (dez. 2026).** Lightfoot: custo de exclusão e manutenção em GraphRAG/LightRAG. https://arxiv.org/abs/2611.11010v4
20. **Gao, et al. (dez. 2026).** OntologyBench: avaliação independente de ontologias humanas vs. geradas por IA. https://arxiv.org/abs/2612.10226
21. **Kumar, et al. (dez. 2026, aceito ECIR 2027).** Auditoria de benchmarks multi-hop em GraphRAG vs. busca vetorial densa. https://arxiv.org/abs/2612.35738
22. **Apache Ossie (incubating).** Core Metadata Specification (`0.3.0.dev0`, draft em incubação desde 22/06/2026). https://github.com/apache/ossie
