<div align="center">

# IA Entrevistador: simulador de entrevista técnica (Backend)

**Exercício de engenharia de prompt: uma IA configurada como recrutador técnico para simular uma entrevista de backend, com perguntas sequenciais e feedback ao final.**

![Google Gemini](https://img.shields.io/badge/Google_AI_Studio-Gemini-2ee59d?style=flat-square&logo=googlegemini&logoColor=white&labelColor=0b1220)
![Engenharia de prompt](https://img.shields.io/badge/Engenharia_de_prompt-exercício-2ee59d?style=flat-square&labelColor=0b1220)

</div>

## Sobre

Entrega do desafio "IA Entrevistador". Usei o **Google AI Studio (Gemini)** com uma *system instruction* própria para simular uma entrevista técnica de backend e treinar para processos seletivos de engenharia de software.

Este repositório documenta o prompt, os temas discutidos e as respostas que dei. Não há código: o conteúdo é o registro da simulação.

> Trata-se de uma simulação com IA para estudo. O feedback abaixo foi gerado pelo modelo e não equivale a uma avaliação de um processo seletivo real.

## O prompt (system instruction)

A IA foi configurada para atuar como um **recrutador técnico sênior** exigente, focado em arquitetura de software, escalabilidade e cultura de engenharia.

**Regras da simulação**

- Perguntas sequenciais, uma por vez.
- Foco em resolução de problemas e *system design*.
- Avaliação de habilidades técnicas e comportamentais.

## Temas da simulação

### 1. Integridade de dados e concorrência

**Desafio:** como evitar registros duplicados (*race conditions*) em um sistema de sinistros com alto tráfego?

**Minha resposta:** *optimistic locking* (JPA `@Version`) combinado com *idempotency keys* na API e transações ACID com isolamento adequado.

### 2. Gestão de conflitos (comportamental)

**Desafio:** divergência técnica sobre arquitetura (microsserviços vs. monolito).

**Minha resposta:** aplicar o princípio **YAGNI** (*You Aren't Gonna Need It*), defendendo uma arquitetura simples e evolutiva, decidida com base em dados e *trade-offs*, para evitar *over-engineering*.

### 3. System design

**Desafio:** ranking global em tempo real para 50 milhões de usuários com latência abaixo de 50 ms.

**Minha resposta:** **Redis Sorted Sets (ZSET)** para ordenação em memória (operações em O(log N)), com padrão *write-behind* para persistir de forma assíncrona em banco relacional.

## Feedback gerado pela IA

Ao final, o recrutador virtual produziu um relatório. Trecho:

> *"O candidato possui o equilíbrio necessário entre profundidade técnica em Backend e visão sistêmica de produto. Demonstrou resiliência sob pressão (...)"*

Pontos fortes apontados pelo modelo:

- Domínio de conceitos de consistência (ACID, *optimistic locking*).
- Pragmatismo nas decisões de arquitetura.
- Resolução de problemas de escala (Redis ZSET).

## Tecnologias abordadas

- Java / Spring Boot (JPA)
- Redis (cache e estruturas de dados)
- SQL (transações e *locks*)
- Engenharia de prompt

---

<div align="center">

[Quorix Solutions](https://quorix.com.br)

</div>
