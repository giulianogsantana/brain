---
type: project
title: Modelo de receita por consumo da plataforma (APIs e Estúdio)
aliases: [consumo da plataforma, cobrança de APIs, Estúdio de Aplicações, data lake]
tags: [produto, receita, parceiros]
status: ativo
atualizado: 2026-12-18
---
# Consumo da plataforma: APIs, Estúdio e governança de parceiros
Definir como cobrar pelo consumo de APIs/Estúdio e como governar o acesso de parceiros aos dados.

## Situação atual (nov/2026)
- Proposta inicial: planos por cotas (hits mensais e simultâneos), Starter só de consulta, escrita cobrada à parte, valor por domínio. Concorrentes não cobram. [[2026-11-09-modelo-receita-consumo-plataforma]]
- Governança: hoje não há critérios para aprovar acessos de parceiros; propostas de premissas, justificativa obrigatória e licença/cobrança. [[2026-11-11-datalake-barramento-ia]]
- Caso concreto: parceiro de BI **Sistemática** com alto volume de requisições (4 municípios, 3 projetos), alerta do [[fabio-canabarro]] em 10/11. Tratativa: não confirmada.
- Data lake (Klaus Boeing): reduzir leitura no banco transacional; conector para parceiros.

## Próximos passos
- [ ] Klaus: dados de consumo por município e apresentação do data lake
- [x] Remarcar "Consumo da Plataforma - Modelos de Cobrança" (20/11 é feriado, segundo Samanta) → 23/11
- [ ] Definir critérios de liberação de acesso de parceiros (inferido)

## Relações
- [[integracao-banco-do-brasil]], [[parceiros-de-produto]]

## Atualização 20/11/2026
- Reunião "Consumo da Plataforma - Modelos de Cobrança" remarcada para **23/11, 11h**; [[samanta-souza]] (Jurídico) recusou o convite (17/11).
- Sysdata (16/11): cobrança de mensagens de WhatsApp entraria na nova tabela de preços da Beth; Talita revisa a tabela do próximo ano. [[2026-11-16-sysdata]]

## Atualização 27/11/2026
- Reunião "Consumo da Plataforma - Modelos de Cobrança" aparece na agenda em **30/11, 14h** (não houve registro em 23/11; remarcada, inferido).
- Beth + WhatsApp: tabelas de preço por mensagem assinadas em 27/11 (ver [[parceiros-de-produto]]). SI-7619: obrigatoriedade do Pacote de Mensagens no CRM removida em 25/11 até a divulgação; reativar quando avisado.

## Atualização 04/12/2026
- 03/12: reunião "Consumo da Plataforma - Modelos de Cobrança" ([[2026-12-03-consumo-plataforma-cobranca]]). **Decidido**: cobrança por **faixas de consumo** (não mensalidade fixa), dirigida ao **município** (controlador dos dados; plataforma como operadora); cobrar uso antes de novos pacotes; **prazo para a precificação: 31/12/2026**. Softplan = 80–90% do consumo; custo de infraestrutura não cobrado > R$ 1 mil/mês; interesse de SPC e Boa Vista nos dados.
- Origem: apontamento nº 19 da auditoria (ausência de padronização do modelo de cobrança), segundo o convite de 08/12.
- Beth/WhatsApp: 01/12 [[ana-carla-langer]] criou a "Tabela - Pacote de Mensagens" (progressão simples; faixas de 2 mil a 100 mil mensagens/mês citadas na thread). Soluções Internas: não precisa de chamado, pois o ente escolhe comprar da Meta ou pela Betha. 03/12 [[leiz]] reforçou o pedido de validação; MRKT-744 (lançamento) com a [[paloma]].
- Agenda: 08/12, 13h30, "Consumo da Plataforma - Studio Aplicação (Dados de Consumo)".
- [ ] [[klaus-boeing]]: dados de consumo para 08/12
- [ ] Giuliano: apresentar a precificação ao [[wellington-biagio]] (até 31/12)
- [ ] Giuliano/Débora: validar a regra de compra direta da Meta e o cadastro das tabelas no CRM (pedido de 27/11)

## Atualização 11/12/2026
- 08/12: reunião com dados de consumo ([[2026-12-08-consumo-plataforma-studio]]): conta WS concentra a maioria dos clientes; direção de **pacotes independentes** (interface × APIs), **starter simbólico até 100 mil requisições**, cobrança acompanhando o crescimento; app com identidade Betha é outro produto. Pendências: pesquisa de mercado e delimitar quantitativos.
- 09/12: permissão de integração sem aprovação retirada da [[geosimples]] (AP-11947; liberações existentes mantidas). Adler Cachuba listou a mesma exceção em Delta, FAEE, Seven Stations e Alcance Tecnologia; **Giuliano: "Sim, pode aplicar"** — mesma regra para todos os parceiros, de produto ou comerciais.
- [x] [[klaus-boeing]]: dados de consumo (08/12)
- [ ] Pesquisa de mercado e quantitativos antes de precificar
- [ ] Giuliano: apresentar a precificação ao [[wellington-biagio]] (até 31/12)
- [ ] Giuliano/Débora: regra de compra direta da Meta e cadastro das tabelas no CRM (pedido de 27/11)

## Atualização 18/12/2026
- 14/12: MCP da Betha em construção, lançamento previsto no 1º trimestre de 2027; hoje o cliente consulta as APIs de integração (relato na demo de Formiga, [[2026-12-15-segura-demo-formiga]]).
- AP-11921 (expiração de acessos técnicos de revendas): ver [[revisoes-contratuais]].
- Precificação ao CEO até 31/12: sem registro na semana.
