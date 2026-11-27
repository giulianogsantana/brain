---
type: project
title: Modelo de receita por consumo da plataforma (APIs e Estúdio)
aliases: [consumo da plataforma, cobrança de APIs, Estúdio de Aplicações, data lake]
tags: [produto, receita, parceiros]
status: ativo
atualizado: 2026-11-27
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
