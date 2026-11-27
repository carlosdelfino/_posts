---
title: "Novo Projeto Open Source: Calculadora da Reforma Tributária do Consumo — Regime Regular em Node.js"
tags: [reforma-tributaria, rtc, ibs, cbs, imposto-seletivo, nodejs, open-source, receita-federal, tributacao]
categories: [educacao]
layout: article
share: true
toc: true
comments: true
coinbase:
  show: false
google:
  plusone: true
ads:
  show: true
tagcloud: true
---

Anuncio o início de um novo projeto **open source**: a **Calculadora RTC — Regime Regular em Node.js**, um port para JavaScript/TypeScript do projeto oficial em Java mantido pela Receita Federal do Brasil e pelo SERPRO. O projeto está **aberto a contribuições** — se você quer ajudar a portar a lógica de cálculo para Node.js ou construir o frontend da calculadora, este post é o seu convite.

<!--more-->

## O que é a Reforma Tributária do Consumo

A **Reforma Tributária do Consumo (RTC)**, instituída pela **Emenda Constitucional nº 132/2023**, substitui o modelo atual de tributação sobre o consumo por um IVA dual cobrado no destino:

- **CBS** (Contribuição sobre Bens e Serviços) — substitui PIS/Cofins, administrada pela União/Receita Federal;
- **IBS** (Imposto sobre Bens e Serviços) — substitui ICMS e ISS, compartilhado entre Estados, DF e Municípios via Comitê Gestor (CGIBS);
- **Imposto Seletivo (IS)** — sobre bens e serviços prejudiciais à saúde ou ao meio ambiente.

A regulamentação está na **LC 214/2025** (institui IBS, CBS e IS) e na **LC 227/2026** (institui o CGIBS). O **Regime Regular** é a regra geral de incidência: tributação não cumulativa, ampla e uniforme, com direito a crédito pleno e cobrança no destino.

## O projeto

O **propósito** é disponibilizar uma implementação aberta, em Node.js, da calculadora do Regime Regular — permitindo que qualquer pessoa, sistema ou órgão público calcule IBS e CBS conforme a legislação, com transparência sobre as regras aplicadas.

**Origem:** o projeto é um **port do projeto oficial em Java** desenvolvido pela Receita Federal do Brasil em parceria com o SERPRO, publicado em [ReceitaFederal/calculadora-rtc-regime-regular](https://github.com/ReceitaFederal/calculadora-rtc-regime-regular). A implementação Java permanece a referência funcional — este port busca paridade de cálculo e contratos, levando a solução para o ecossistema JavaScript.

**Licença:** [MIT](https://github.com/carlosdelfino/calculadora-rtc-regime-regular-node/blob/main/LICENSE) — código aberto, livre para usar, estudar e contribuir.

### Arquitetura em monorepo com submódulos

| Componente | Repositório | Stack |
|---|---|---|
| **Monorepo** | [calculadora-rtc-regime-regular-node](https://github.com/carlosdelfino/calculadora-rtc-regime-regular-node) | Orquestração, documentação, governança |
| **Backend** | [node-backend](https://github.com/carlosdelfino/calculadora-rtc-regime-regular-node-backend) | Node.js 22 — API do cálculo |
| **Frontend** | [node-frontend](https://github.com/carlosdelfino/calculadora-rtc-regime-regular-node-frontend) | Vite + TypeScript + React Router + Redux Toolkit + Refine |

## Como contribuir

O projeto está **aberto a pessoas que queiram ajudar** nas frentes:

- **Port para Node.js** — traduzir a lógica de cálculo do Java para o backend, mantendo paridade com a implementação de referência;
- **Frontend** — construir a SPA da calculadora (Vite + TypeScript + React Router + Redux Toolkit + Refine);
- **Documentação, testes e revisão** — tudo ajuda.

O fluxo de trabalho é simples e rastreável: abra uma issue descrevendo o que pretende fazer, crie uma branch convencional (`feature/`, `fix/`...), faça commits no formato [Conventional Commits](https://www.conventionalcommits.org/pt-br/v1.0.0-beta.4/) e abra o PR vinculando a issue. O [guia de contribuição](https://github.com/carlosdelfino/calculadora-rtc-regime-regular-node/blob/main/CONTRIBUTING.md) detalha todo o processo, e há templates de issues para bugs, novos recursos, dúvidas e sugestões.

Issues marcadas como `good first issue` e `help wanted` são ótimos pontos de partida. Venha calcular o futuro da tributação brasileira com a gente!
