# Template: Mapa de Negócio em 1 Página (Nível 1 - Markdown)

**Por:** Matheus Santos @matheuz.ia  
**Edição:** Dezembro de 2026  
**Parte do kit:** Guia Introdutório de Ontologia na Prática para Negócios e IA (Nível 1)

Como usar: copie este documento, substitua o texto entre `[colchetes]` pelos dados reais da sua empresa e apague as instruções em itálico. Mantenha o arquivo enxuto (idealmente 1 a 2 páginas, em torno de 3 a 8 KB). Você pode anexar o documento preenchido diretamente no contexto do seu assistente ou agente de IA.

Base metodológica: *Ontology Development 101* (perguntas de competência), *LOT/ORSD* (escopo enxuto), *SABiO* (acordo de negócio antes da ferramenta) e achados do *OntologyBench* (dez. 2026, foco em ancoragem física validada por humanos).

---

## 1. Identificação e Escopo

- **Empresa / Área:** `[Nome da empresa e área coberta, ex.: Comercial e Financeiro]`
- **Versão e última revisão:** `[v1.0, DD/MM/AAAA]`
- **Responsável pela manutenção (dono):** `[Nome e cargo de quem aprova mudanças]`
- **Moeda padrão, fuso horário e formato de data:** `[ex.: BRL em reais com centavos; America/Sao_Paulo; AAAA-MM-DD]`
- **O que entra neste mapa:** `[ex.: pedidos, faturamento líquido, carteira de clientes ativos e caixa recebido]`
- **O que fica de fora (por enquanto):** `[ex.: estoque, logística detalhada, folha de pagamento]`

### Perguntas de competência (o que a IA precisa responder sem errar)

*Liste de 5 a 15 perguntas reais de decisão. Só modele nas seções abaixo o que ajuda a responder esta lista.*

1. `[Ex.: Qual foi a receita líquida do mês passado, separada por canal B2B e B2C?]`
2. `[Ex.: Quantos clientes ativos temos hoje segundo a regra comercial?]`
3. `[Ex.: Qual foi o ticket médio dos pedidos faturados no trimestre?]`
4. `[Ex.: Qual valor efetivamente entrou em caixa no mês passado?]`
5. `[Adicione outras perguntas críticas aqui]`

---

## 2. Fontes Oficiais de Dados (Onde cada dado mora de verdade)

*Se dois sistemas tiverem informações parecidas, declare aqui qual deles é a fonte oficial (fonte de verdade).*

| Entidade de negócio | Sistema oficial | Tabela / Planilha / Aba exata | Chave única (ID) | Periodicidade de atualização |
| --- | --- | --- | --- | --- |
| `[Ex.: Cliente]` | `[CRM]` | `[clientes_crm]` | `[cod_cli]` | `[Diária]` |
| `[Ex.: Pedido]` | `[ERP]` | `[pedidos_erp]` | `[id_ped]` | `[Tempo real / Diária]` |
| `[Ex.: Pagamento]` | `[Financeiro]` | `[pagamentos_fin]` | `[id_pag]` | `[Diária]` |

---

## 3. Entidades, Sinônimos e Colunas Essenciais

*Escreva o nome físico exato da coluna entre crases. Marque falsos amigos (colunas cujo nome parece uma coisa mas significa outra).*

### Entidade 1: `[Nome, ex.: Cliente]`

- **Sinônimos usados pela equipe:** `[ex.: comprador, conta, carteira]`
- **Definição oficial:** `[ex.: pessoa física ou jurídica cadastrada no CRM]`
- **Colunas essenciais:**
  - `[cod_cli]`: identificador único do cliente.
  - `[tipo_seg]`: segmento comercial (`B2B` ou `B2C`).
  - `[cad_ativo]`: **atenção (falso amigo):** indica apenas se o cadastro não foi arquivado (`1` ou `0`). Não define cliente comercialmente ativo.

### Entidade 2: `[Nome, ex.: Pedido]`

- **Sinônimos usados pela equipe:** `[ex.: venda, ordem]`
- **Definição oficial:** `[ex.: solicitação comercial registrada no ERP; só vira receita quando faturada]`
- **Colunas essenciais:**
  - `[id_ped]`: identificador único do pedido.
  - `[dt_emis]`: data oficial de competência do pedido.
  - `[st_ped]`: valores possíveis (`faturado`, `cancelado`, `orcamento`).
  - `[vl_bruto]`, `[vl_desc]`, `[vl_frete]`: valores em BRL.

### Entidade 3: `[Nome, ex.: Pagamento]`

- **Sinônimos usados pela equipe:** `[ex.: parcela, recebimento, boleto]`
- **Definição oficial:** `[ex.: parcela financeira associada a um pedido]`
- **Colunas essenciais:**
  - `[id_pag]`: identificador único da parcela.
  - `[id_ped]`: chave que liga ao pedido.
  - `[dt_pag]`: data da liquidação ou vencimento.
  - `[vl_pago]`: valor da parcela em BRL (informar se inclui frete ou juros).
  - `[st_pag]`: valores possíveis (`liquidado`, `aberto`, `inadimplente`).

---

## 4. Regras de Cruzamento (Como ligar as tabelas sem duplicar valores)

*Atenção máxima aqui: erros de cruzamento (especialmente multiplicar linhas) são a principal causa de números inflados pela IA.*

| De (tabela) | Para (tabela) | Colunas exatas de ligação | Cardinalidade | Regra obrigatória para a IA |
| --- | --- | --- | --- | --- |
| `[pedidos_erp]` | `[clientes_crm]` | `pedidos_erp.cod_cli = clientes_crm.cod_cli` | `Muitos para 1 (N:1)` | `[Cada pedido tem 1 cliente; seguro cruzar para segmentar receita por B2B/B2C]` |
| `[pagamentos_fin]` | `[pedidos_erp]` | `pagamentos_fin.id_ped = pedidos_erp.id_ped` | `Muitos para 1 (N:1)` | `[Um pedido pode ter várias parcelas. Nunca some valores de pedidos_erp após cruzar diretamente com pagamentos_fin sem agregar pagamentos antes]` |

---

## 5. Métricas Oficiais (Fórmulas, Filtros e Exclusões)

| Métrica (e sinônimos) | Definição de negócio | Fórmula física exata | Filtros obrigatórios (o que entra e o que sai) | Fonte oficial |
| --- | --- | --- | --- | --- |
| **Receita Líquida** *(faturamento líquido, vendas líquidas)* | `[Valor de produtos vendidos após desconto, sem frete]` | `SUM(vl_bruto - vl_desc)` | `[Apenas st_ped = 'faturado'. Excluir 'cancelado', 'orcamento' e frete]` | `pedidos_erp` |
| **Ticket Médio** | `[Receita líquida média por pedido faturado]` | `Receita Líquida / COUNT(DISTINCT id_ped)` | `[Apenas st_ped = 'faturado']` | `pedidos_erp` |
| **Cliente Ativo** | `[Cliente com compra efetiva recente]` | `COUNT(DISTINCT cod_cli)` | `[Pelo menos 1 pedido com st_ped = 'faturado' nos últimos 90 dias por dt_emis. Não usar cad_ativo]` | `pedidos_erp` |
| **Caixa Recebido** *(entradas liquidadas)* | `[Dinheiro efetivamente recebido no mês]` | `SUM(vl_pago)` | `[Apenas st_pag = 'liquidado', filtrado por dt_pag]` | `pagamentos_fin` |

---

## 6. Armadilhas Conhecidas (O que a IA NUNCA deve fazer)

- `[Nunca misture regime de competência (dt_emis em pedidos_erp) com regime de caixa (dt_pag em pagamentos_fin) na mesma soma.]`
- `[Nunca conte linhas de pedidos cancelados, orçamentos ou clientes de teste internos.]`
- `[Se uma pergunta pedir uma métrica ou coluna que não existe neste mapa, informe a lacuna em vez de inventar uma fórmula.]`

---

## 7. Opcional (Nível 3): Ações Permitidas para Agentes

*Preencha esta tabela apenas se agentes de IA forem alterar registros ou enviar comunicações, além de ler dados.*

| Agente / Fluxo | Pode ler | Pode executar sozinho | Exige aprovação humana | Proibido |
| --- | --- | --- | --- | --- |
| `[Ex.: Agente Comercial]` | `[clientes_crm, pedidos_erp]` | `[Criar rascunho de orçamento]` | `[Faturar pedido ou dar desconto acima de X%]` | `[Apagar registros ou alterar tabela de preços]` |

---

## 8. Registro de Validação Humana (Assinatura antes de ir para produção)

- [ ] Todos os nomes de tabelas e colunas foram conferidos na base real.
- [ ] Todas as chaves de cruzamento e cardinalidades foram auditadas (sem risco de duplicação).
- [ ] Filtros de cancelados, testes e estornos estão declarados em todas as métricas.
- [ ] O mapa foi testado com 5 perguntas novas e os números bateram com o fechamento oficial.
- [ ] Validado por: `[Nome]` em `[DD/MM/AAAA]`.
