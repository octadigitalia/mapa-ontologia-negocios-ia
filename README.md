# MAPA: Ontologia na Prática para Negócios e IA

Kit gratuito para fazer a IA responder perguntas sobre a sua empresa sem inventar fórmulas e sem misturar dados. Criado por **Matheus Santos ([@matheuz.ia](https://instagram.com/matheuz.ia))**. Edição de dezembro de 2026.

A ideia central: antes de conectar uma IA nos seus dados, escreva um mapa claro do negócio (o que cada termo significa, onde cada dado mora, como as tabelas se ligam e quais regras valem). Esse mapa pode ser um documento simples em Markdown (Nível 1) ou um arquivo YAML validável por máquina (Nível 2).

## O que tem neste repositório

```
.
├── README.md
├── guia/
│   └── guia-ontologia-na-pratica.md          Guia introdutório completo
├── nivel-1-markdown/
│   └── mapa-de-negocio-1-pagina.md           Template do Mapa de Negócio (Nível 1)
└── nivel-2-yaml/
    ├── guia-camada-semantica-ossie.md        Explicação do Nível 2 com os dois YAMLs
    ├── template_camada_semantica_ossie.yaml  Modelo em branco (Nível 2)
    └── exemplo/
        └── exemplo_casa_verde_ossie.yaml     Exemplo preenchido (simulação ilustrativa)
```

| Arquivo | Para que serve |
| --- | --- |
| `guia/guia-ontologia-na-pratica.md` | Explica o que é ontologia no dia a dia, por que a IA erra sem ela, a escada de 4 níveis, o método em 5 etapas, o caso prático, o checklist de validação e as referências. Comece por aqui. |
| `nivel-1-markdown/mapa-de-negocio-1-pagina.md` | Template em Markdown para preencher hoje, sem código. Você anexa o arquivo pronto no contexto da sua IA. |
| `nivel-2-yaml/guia-camada-semantica-ossie.md` | Explica quando usar o Nível 2 e traz os dois YAMLs em blocos de texto, mais como validar. |
| `nivel-2-yaml/template_camada_semantica_ossie.yaml` | Modelo YAML em branco para copiar e adaptar. |
| `nivel-2-yaml/exemplo/exemplo_casa_verde_ossie.yaml` | Exemplo preenchido da Casa Verde Café & Empório. **É uma simulação ilustrativa de empresa fictícia**: nomes, tabelas e valores não são de nenhum negócio real. |

## Nível 1 (Markdown) ou Nível 2 (YAML)?

**Nível 1: Mapa de Negócio em 1 página (Markdown).** Um documento de texto de 1 a 2 páginas, escrito para pessoas e lido pela IA. Não exige código. Serve para quase toda PME, consultoria ou assistente que lê planilhas, CRM ou ERP. Esforço: poucos dias de levantamento e validação.

**Nível 2: Camada semântica executável (YAML).** O mesmo conhecimento em um arquivo estruturado, versionável em Git e validável contra o schema do padrão Apache Ossie. Serve quando vários painéis de BI, consultas SQL ou agentes precisam calcular exatamente as mesmas métricas. Exige apoio técnico (SQL ou BI). Esforço: 1 a 3 semanas.

Regra prática: comece pelo Nível 1. Suba para o Nível 2 só se o Nível 1 deixar de ser suficiente. Os níveis 3 (ações permitidas para agentes) e 4 (ontologia formal e grafo) estão explicados no guia.

Aviso: a especificação Apache Ossie `0.3.0.dev0` ainda é um rascunho em incubação. Nomes de campos podem mudar até a versão estável.

## Como usar, passo a passo

1. Leia `guia/guia-ontologia-na-pratica.md`, ao menos as seções 3 e 4.
2. Escolha um processo doloroso da empresa (por exemplo, fechamento comercial e financeiro) e escreva de 10 a 15 perguntas que a IA precisa responder sem errar.
3. Copie `nivel-1-markdown/mapa-de-negocio-1-pagina.md` para o seu projeto e troque tudo que está entre `[colchetes]` pelos dados reais. Apague as instruções em itálico.
4. Confira com quem conhece os dados: nomes exatos de tabelas e colunas, chaves de cruzamento, cardinalidade, filtros (cancelados, testes, estornos), moeda e fuso horário.
5. Anexe o mapa preenchido no contexto da sua IA e rode 5 perguntas novas, sem o mapa e com o mapa. Compare com o fechamento oficial.
6. Defina quem é o dono do arquivo e quando ele será revisado.
7. Se precisar do Nível 2: copie `nivel-2-yaml/template_camada_semantica_ossie.yaml`, preencha com os nomes físicos da sua base, use o exemplo da Casa Verde como referência e valide contra o [schema oficial do Apache Ossie](https://github.com/apache/ossie/blob/main/core-spec/ossie-schema.json).
8. Antes de liberar para a IA, passe pelo checklist de 10 itens da Seção 6 do guia.

## Avisos

- Nunca coloque uma ontologia gerada só por IA em produção sem revisão humana. O guia explica o risco de transferência negativa.
- Não publique dados reais de clientes ou da empresa em repositórios públicos. Preencha os templates em um repositório privado.
- O guia traz números de estudos citados com nível de evidência e lista as referências na Seção 8.

## Autor

Matheus Santos, [@matheuz.ia](https://instagram.com/matheuz.ia) no Instagram.
