---
type: concept
title: Modelos de parceria da Betha
aliases: [modelos comerciais, RVA, revendas, parceiro de negócio, grandes contas, pequenas contas, parceiro de produto, parceiro de serviço, finders]
tags: [betha, canais, framework]
atualizado: 2026-12-14
---
# Modelos de parceria da Betha

Visão consolidada (jun–nov/2026). Percentuais são os relatados pelo Giuliano; cada contrato pode ter particularidades (aditivos), então confirme no contrato antes de usar em cálculo.

## Parceiros comerciais
| Modelo | Quem contrata com o ente | Responsabilidade do parceiro | Remuneração |
|---|---|---|---|
| **Revenda (RVA)**, ~16 anos | A revenda (participa da licitação) | Comercializa, migra, implanta, treina, dá suporte nos produtos Betha e desenvolve os arquivos de prestação de contas ao TCE | Betha cobra **35% do recorrente** do contrato revenda–ente (**30% royalties + 5% IaaS**) |
| **Parceiro de negócio – pequenas e médias contas** (municípios até 80 mil hab.), ~3 anos | Betha | Comercial e relacionamento, implantação, suporte, arquivos de prestação de contas | Betha fatura 100%; repassa **50% do líquido do recorrente** e **90% do líquido de serviços** |
| **Parceiro de negócio – grandes contas** (acima de 80 mil hab.), menos de 4 anos | Betha | **Só comercial**, até o fim do contrato (correção do Giuliano: tudo o resto fica com a Betha) | Repasse de **15% a 25% do recorrente**; pode ganhar sobre o residual de implantação se a licitação sair acima da cotação Betha |
| **Esfera estadual / capitais** (em teste) | Betha | Igual a grandes contas, com gerência e consultores próprios | Clientes até jun/2026: Florianópolis e Câmara de Curitiba; nenhum contrato estadual assinado |

- Produtos de parceiros (23 na betha.store) não são implantados nem suportados pelas revendas.
- Contratos **tríades**: percentual de 10% ou 15% para a Betha; dúvida em aberto se incide sobre bruto ou líquido da recorrência revenda–entidade (out/2026).

## Parceiros de produto
SaaS de terceiros no portfólio Betha (ver [[parceiros-de-produto]]). Argumento: capilaridade, força de vendas e capacidade de gerar receita da Betha. Dor: produto ganho em licitação e não liberado pelo cliente para implantação.

## Parceiros de serviço
Em estruturação. Para 2027, Canais faz só a governança de credenciamento; capacidade e responsabilidade ficam com as áreas técnica e comercial.

## Ideias de novos modelos
- **Finders**: empresas do mesmo mercado (ex.: digitalização de documentos municipais) que não se encaixam como parceiro comercial nem de produto. Alinhado com o Wellington (jun/2026).

## Por que os modelos existem (história)
1. **Revenda, era desktop**: tabela de preço por módulo, reajuste anual. Revenda fazia comercial, migração, parametrização e treinamento; a Betha cuidava dos arquivos do TCE e capacitava a revenda.
2. **Migração para cloud (a partir de 2017)**: modelo passa a 35% do contrato. Justificativa dada: a tabela pesava na migração dos clientes e o percentual daria visibilidade do que a revenda vendia. Efeito: os arquivos do TCE passaram às revendas (com ferramental Betha), mas a maioria não tinha desenvolvedores. E a Betha ganhou carga de conferência dos contratos revenda–ente.
3. **Grandes contas**: a Betha entendia que revendas não suportavam municípios grandes (ainda há municípios >80 mil atendidos por revendas).
4. **Pequenas contas**: busca de 100% do faturamento na Betha, para a meta do antigo CEO de **R$ 500 milhões em contratos**. Revendas não aderiram (abrir mão de mais de 50% do recorrente e do próprio software).
5. **Capitais e Estado**: o mais recente, em teste.

## Tese em construção (jun/2026)
- Visão do CEO: Betha como **fábrica de software**; parceiros qualificados comercializam, migram, implantam e dão suporte (visão 2030 do Giuliano).
- Ressalva do Giuliano: arquivos de prestação de contas nas mãos da revenda afetam qualidade; se ficarem com ela, a Betha precisa de ferramental que absorva as mudanças anuais do TCE.
- Contrato no nome da Betha com entrega do parceiro: avaliar com cuidado o risco jurídico e de imagem.
- Objetivo jurídico: canal faz comercial e entrega; responsabilidade da Betha **só sobre produto e qualidade da entrega**; zerar ou reduzir ao máximo o resto.
- Falta estrutura de capacitação com certificação técnica e medição de absorção.
- **2026**: nenhuma revenda nova; foco em "separar o joio do trigo" nos canais existentes. **2027**: ampliar revendas atuais, abrir novas revendas e novos modelos comerciais ([[expansao-revendas]]).

## Contexto de mercado
- Betha chegou a ~800 municípios clientes; hoje ~577. A [[ipm-sistemas]] (mesmo estado) estabilizou o cloud antes e ganhou municípios.
- Produto: forte em layout; fraco em processamento, envio de prestação de contas e instabilidade.
- ~45 municípios ainda só com desktop (jun/2026); ver [[encerramento-desktop]].

## Fontes
- [[chatgpt-2026-06-22-ecossitema-octo-modelagem-de-canais]], [[chatgpt-2026-10-21-contratos-triades-percentual-bruto]], [[chatgpt-2026-11-03-analise-de-planos-e-kpis]]

## Atualização 04/12/2026
- **Finder (dez/2026)**: Giuliano estrutura um parceiro que só indica oportunidades (não negocia na prefeitura), com comissão por **12 meses** após a implantação; pode indicar à Betha ou à revenda ([[2026-12-01-g5-belo-horizonte]]). Em 03/12 relatou que o **Wellington não quer mais o modelo atual de Finder para a equipe** ([[2026-12-03-betha-octo]]). ⚠️ Revisar o alinhamento de jun/2026 acima.
- **Grandes contas** passam a ser definidas por **complexidade de projeto**, não por habitantes (relato de 03/12/2026).

## Atualização 14/12/2026 — regras confirmadas por Giuliano
- PN, produto próprio: Betha fatura 100% e repassa 50% do líquido recorrente; premissa informada de impostos 10,5%. Produto terceiro no PN: 15% Betha, 35% PN, 50% parceiro de produto sobre líquido.
- PN, serviço por demanda: 90% do líquido ao parceiro. Serviço contínuo/pacote entra como produto recorrente; não aplicar automaticamente regra de 90%.
- Revenda, produto próprio: referência 35% do bruto (30% royalties + 5% IaaS); Staf opera por tabela fixa, não reconstruir preço final com 35%. Na maioria dos contratos atuais, outros produtos/serviços comercializados na mesma licitação têm royalties de 30%; esta cláusula geral será descontinuada no novo modelo de tabela fixa.
- Produto de parceiro via revenda: Giuliano informa repasse atual de 10% do bruto à Betha e 35% do líquido ao parceiro de negócios; base exata do líquido e fluxo restante precisam de confirmação (não inferir). Novo modelo: diretriz CEO de repasse de 50% do bruto à Betha e posterior repasse de 40% ao parceiro de produto; base dos 40% ainda não confirmada; considerar incidência tributária em cada operação e créditos elegíveis. [Tabela de produtos parceiros](https://docs.google.com/spreadsheets/d/13_V3xgGbBBCB3SedYKv16SYKu6vrY5PqLIoz5N3ME2s/edit) tem percentuais históricos variados, não confundir com nova diretriz. Fonte: Giuliano, 14/12/2026.

## Complemento 14/12/2026 — validações das 23h21
- Giuliano confirmou que os pacotes de serviço PN, inclusive contínuos, devem ser tratados com repasse de 90% do líquido ao parceiro. Exceção à classificação genérica de serviços contínuos como produto. Técnico residente e outros serviços sem regra expressa permanecem pendentes.
- Provimento de Data Center na revenda convencional: 30% royalties atuais, não incorporar automaticamente ao novo modelo fixo.
- Produto parceiro via RVA atual: destinatário dos 35% do líquido é o parceiro de negócio; denominador preciso do líquido ainda a confirmar.
- Novo modelo de produtos de terceiros: Giuliano esclareceu tabela fixa a partir do preço original de referência; exemplo R$ 1.000 → R$ 600 de fornecimento, composto por 50 partes do fabricante parceiro e 10 partes da Betha, com cálculo líquido de impostos. Também respondeu que a base dos 40% anteriormente mencionados é o líquido recebido pela Betha. As duas distribuições divergem: 40% do líquido recebido não equivale a 50/60 (83,33%) desse líquido. Simular ambas, não homologar repasse até conciliar; a tabela bruta de referência de 60% permanece explícita. Fonte: validações de Giuliano em 14/12/2026, 23h21.

## Validação final da distribuição de terceiros — continuação de 14/12/2026
- Giuliano esclareceu: no novo modelo, revenda paga valor fixo de fornecimento à Betha, independente do preço final ao cliente. Deduzir tributos incidentes sobre esse fornecimento e distribuir **90% do líquido ao parceiro de produto e 10% à Betha**. Exemplo: R$ 600, tributos ilustrativos 10,5% (R$ 63), líquido R$ 537, parceiro R$ 483,30, Betha R$ 53,70. Esta regra substitui as hipóteses anteriores de 40% e 50:10. Referência bruta de 60% da tabela original permanece como premissa V5; não equivale ao rateio líquido. Fonte: validação direta de Giuliano na continuação da conversa de 14/12/2026.
- Social Plus Fly desativado, substituído por Assistência Social de parceiro; BI Fly desativado, substituído por BI de parceiro (módulo específico não confirmado). Preservar histórico sem imputar preço ao substituto.
