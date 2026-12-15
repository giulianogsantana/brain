---
type: project
title: Análise de mercado GRP e saúde do canal indireto
aliases: [análise GRP, carteira de municípios, diagnóstico canal indireto]
tags: [analise, mercado]
status: ativo
atualizado: 2026-12-14
---
# Mercado GRP e saúde do canal
- Base de municípios com faturamento Betha; recorrência total **R$ 16.731.437,27** (set/2026), composição mista (ver [[dre-modelos-comerciais]]).
- Porte: pequeno até 25 mil hab., médio 25–80 mil, grande acima de 80 mil; população via IBGE; por UF e Brasil, sem duplicidade (jun/2026).
- Análise de 577 registros de clientes por porte e canal (direto × revenda): dashboard com "régua de porte".
- 17 revendas ativas classificadas em Crítico / Atenção / Saudável por ticket por conta e adoção de cloud. Achado: baixa governança comercial do canal indireto.
- Integrada à apresentação do [[planejamento-canais-2027]].
- Fontes: [[chatgpt-2026-09-21-analise-de-mercado-grp]], [[chatgpt-2026-06-10-classificacao-de-municipios-cnm]], [[chatgpt-2026-06-22-ecossitema-octo-modelagem-de-canais]]; planilhas "Clientes Betha - Geral/Revendas.xlsx", "faturamento recorrente revendas.csv"

## Atualização 14/12/2026 — estudo da tabela de fornecimento
- Giuliano aprovou metodologia nacional por produto, porte e entidade, calibrada por evidências regionais; sem meta prévia de 45% nem restrição de preservação da receita histórica. Impacto de migração será medido depois, não usado para calibrar preço.
- Bases CRM de 14/12/2026: revendas convencionais (preço final quando confirmado, referência de 35% para produtos próprios), Staf (fornecimento fixo, preço final desconhecido), PN (Betha fatura integralmente). Não misturar denominadores ou aplicar percentuais de produtos próprios a terceiros/serviços.
- Entidades: prefeitura; câmara e instituto de previdência; todas as demais em Outras Entidades, inclusive consórcios (população do município sede). Cortesias com tabela zero permanecem zero; cobranças existentes são reportadas à parte.
- Equivalências de legados, fornecedor ambíguo e classificação de contas precisam de validação antes de incorporar na calibração. Usar dispersão, porte, amostra por município e preços comparáveis; sem extrapolar tabela fora da faixa sem regra aprovada.
- Piso econômico Betha e teto de viabilidade da revenda aprovados como critérios. Custos unitários, DRE das revendas, preços finais Staf e regimes fiscais por empresa ainda não disponíveis; cenários de mercado não são custos reais. DRE interna [Pequenas Contas e Revendas](https://docs.google.com/spreadsheets/d/1Zo5lmFa7RdFzYHEbV4uBjPEyr8ZFpFoJ0Mpyh8wXRO0/edit). Fonte: orientação direta de Giuliano em 14/12/2026; ver [[revisoes-contratuais]] e [[modelos-de-parceria-betha]].

## Resultado experimental V4 — 14/12/2026 (não homologado)
- Auditoria das duas exportações CRM: 19.583 registros reconciliados por conta, produto e valor; recálculo independente da tabela própria CM-RGT-E-094 Rev.05 sem divergência material nos itens antes comparados com mesmas premissas. 10.081 observações comerciais elegíveis (RVA/PN) e 2.093 de fornecimento fixo Staf; pendências cadastrais, cortesias condicionais e equivalências legadas isoladas.
- DRE interno Jan–Mai/2026: custo variável médio mensal por produto ativo estimado em R$ 144,72 nas revendas e R$ 82,50 no PN; margem de contribuição sobre ROL ponderada de 47,56% e 39,09%, respectivamente. Escala em milhares inferida pela conciliação dos tickets; DRE agregado não prova custo unitário. Fonte: DRE Pequenas Contas e Revendas (link acima).
- V4: mediana dos índices comerciais por município, agrupada por região/produto/entidade/porte; mínimo exploratório de 5 municípios e 10 registros; fallback nacional declarado. Staf é referência independente de fornecimento, não preço ao cliente. Proxy de custo: 50% uniforme e 50% proporcional à tabela; cenários de custo/tributação/margem assumidos explicitamente, não metas aprovadas.
- 6.210 pontos experimentais, 3.285 avaliáveis com evidência comercial; 2.715 com intervalo central viável e 1.455 com intervalo comum aos três cenários. Preço experimental = ponto médio do intervalo; sem preço se intervalo vazio. Impacto da migração calculado somente após calibração, não é restrição.
- Pendências: validar rateio de custos e DRE individual por CNPJ, equivalências Fly/Cloud, cortesias condicionais, sede de consórcios não identificados, serviços contínuos e base do 40% de produto terceiro. Dados de concorrentes ainda não acessados; solicitar exportação sem credenciais. Dashboard V4 e CSVs produzidos na conversa de 14/12/2026; não armazenar carteira no git.

## Resultado experimental V5 — 14/12/2026, 23h21 (não homologado)
- Giuliano autorizou substituição de Fly pelos equivalentes Cloud a partir de 01/01/2027; outras equivalências devem ser validadas individualmente. 264 registros com correspondência conhecida; 3 contas com Fly e Cloud sobrepostos (6 registros) segregadas; Social Plus Fly e BI Fly sem equivalente inequívoco não imputados.
- Auditoria reconciliada novamente com 19.583 linhas originais, sem alterar valores. V5: 10.312 observações comerciais e 2.113 de fornecimento fixo Staf comparáveis. Matriz de 6.210 pontos: 2.721 viáveis cenário central, 1.481 com intervalo comum aos três cenários, 564 sem intervalo central, 675 sem evidência, 810 cortesias e 1.440 N/A. Rateio custo proxy e cenários mantidos, impacto calculado após precificação sem restrição de preservar receita.
- DRE jan–mai/2026: custo variável médio mensal por produto ativo estimado em R$ 144,72 (revendas), R$ 82,50 (PN), agregado não unitário. Dados e cenários disponíveis nos CSVs/dashboard V5 da conversa; não copiar carteira para git. Referência de produtos parceiros: tabela fixa de 60% do preço original, distribuição líquida pendente de conciliação (ver [[modelos-de-parceria-betha]]).

## V6 — continuação de 14/12/2026
- Regra de terceiros confirmada: 90% do líquido do fornecimento fixo ao fabricante, 10% à Betha. Catálogo de 141 linhas e 282 extremos de faixa recalculados, com conciliação de centavos; tributo ilustrativo de 12,5% no CSV. Simulador permite editar fornecimento e tributo.
- Social Plus Fly (16 registros) e BI Fly (9) desativados; substitutos de terceiros Assistência Social e BI (módulo a identificar). Preservar natureza e valor históricos, registrar substituição futura separadamente, não imputar preço ao substituto. Matriz própria V5 permanece inalterada: nenhum dos 25 registros participava da calibração. Fonte: validação direta de Giuliano e auditoria V6.
