# 🚗 Plataforma de Aluguel de Veículos — Arquitetura e Inteligência de Dados

Projeto acadêmico desenvolvido para a disciplina ministrada pelo **Prof. Vander** no **Curso Superior de Tecnologia em Desenvolvimento de Software Multiplataforma** da **Fatec Osasco – Prefeito Hirant Sanazar** (Centro Paula Souza).

## 📌 Introdução

Este trabalho tem como intuito projetar a modernização da infraestrutura de dados de uma **Plataforma de Aluguel de Veículos**. O desafio proposto trata de uma operação que depende de um banco de dados relacional tradicional com limitações de escalabilidade conforme o número de usuários cresce. A proposta organiza essa evolução em quatro etapas principais: escolha de bancos de dados NoSQL, escalabilidade em sistemas distribuídos, inteligência de dados e segurança da informação.

## 🎯 Resumo dos Desafios Propostos

* **Escala e Operação em Picos:** Lidar com dados variados (catálogo de veículos e acessórios, sessões e reservas temporárias, e relações entre clientes, veículos e agências) e suportar picos de até **100x mais acessos** em feriados prolongados sem quedas e sem reservar o mesmo veículo para duas pessoas ao mesmo tempo.
* **Identificar Perfis de Locatários:** Usar **Agrupamento (Clustering)** sobre o histórico de locações para separar clientes com hábitos parecidos e apoiar campanhas de marketing direcionadas.
* **Descobrir Categorias de Veículos e Acessórios Contratados Juntos:** Usar **Regras de Associação** para identificar combinações frequentes na mesma locação, criando combos e orientando o estoque de acessórios nas agências.
* **Segurança e Conformidade com a LGPD:** Proteger dados pessoais e financeiros contra acessos indevidos e atender ao Direito ao Esquecimento sem alterar os números históricos de faturamento no Data Warehouse.

## 📋 Sobre o Projeto

Este trabalho projeta a modernização da infraestrutura de dados de uma **Plataforma de Aluguel de Veículos** (Tema 15). O objetivo é superar as limitações de um banco de dados relacional tradicional — que sofre com lentidão e travamentos quando o volume de acessos cresce em feriados prolongados — e estruturar uma base histórica para apoiar decisões estratégicas do negócio.

## 👤 Autor

**Felipe da Silva Rodrigues**

Fatec Osasco – Prefeito Hirant Sanazar | 2026