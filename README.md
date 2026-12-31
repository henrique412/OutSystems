# ServiceDesk Inteligente

Aplicação web de gestão e triagem de chamados desenvolvida em **OutSystems**, combinando **Low-Code**, **Arquitetura Canvas**, visualização de dados e **Inteligência Artificial / Automação** para acelerar o atendimento, organizar fluxos de suporte e oferecer rastreabilidade completa.

---

## 🎯 O Problema

Equipes de suporte frequentemente lidam com um alto volume de chamados mal categorizados, descrições longas sem resumo executivo e triagem manual demorada. Isso gera:
- Atraso no atendimento de solicitações críticas;
- Falta de padronização na classificação e nas respostas;
- Baixa visibilidade gerencial sobre gargalos na fila de atendimento.

## 💡 A Solução

O **ServiceDesk Inteligente** centraliza todo o ciclo de vida de um chamado (abertura, atribuição, comentários, mudança de status e auditoria) e incorpora IA diretamente no fluxo operacional para apoiar a triagem, resumir o contexto e sugerir próximos passos — reduzindo o tempo gasto em tarefas repetitivas.

---

## ✨ Funcionalidades Principais

- **Dashboard Operacional:** Visualização de métricas e distribuição de chamados por status (`New`, `InProgress`, `Resolved` e `Closed`) utilizando gráficos do **OutSystems Charts**.
- **Gestão de Tickets:** Criação, listagem com filtros/paginação, edição, detalhamento e atribuição de chamados a usuários.
- **Comentários e Interações:** Histórico organizado de comunicação no chamado, com distinção entre mensagens humanas e sugestões geradas por IA.
- **Logs de Auditoria (`AuditLogs`):** Rastreabilidade automática de ações e alterações relevantes realizadas nos tickets.
- **Controle de Acesso por Perfil (RBAC):** Separação de permissões entre **Admin**, **Agent** e **Requester**.

---

## 🏗️ Arquitetura (Canvas)

A solução segue os princípios da **Arquitetura Canvas**, separando responsabilidades em três camadas para facilitar manutenção, escalabilidade e reuso:

- **Foundation:** Componentes reutilizáveis, tema visual, bibliotecas do OutSystems Forge (como **OutSystems Charts**) e conectores de integrações externas.
- **Core:** Modelagem de dados (`Tickets`, `TicketComments`, `AuditLogs` e entidade estática `Status`), regras de negócio, *Server Actions* e persistência das análises de IA.
- **Interface:** Telas reativas (`Dashboard`, `Tickets`, `Ticket Detail`, `Ticket Edit`, `Ticket Comments`, `Audit Logs`, etc.) responsáveis apenas pela experiência do usuário, sem acoplamento direto a regras pesadas.

### Modelo de Dados (Entidades Principais)
- **`Ticket`:** Dados do chamado, status, categoria, prioridade, sentimento, resumo de IA (`AiSummary`), ação recomendada (`RecommendedAction`) e responsável.
- **`Status` (Estática):** `New`, `InProgress`, `Resolved` e `Closed`.
- **`TicketComment` (1:N com `Ticket`):** Histórico de interações e indicação de sugestão de IA (`IsAiSuggestion`).
- **`AuditLog` (1:N com `Ticket`):** Registro de eventos para auditoria.

---

## 🤖 Recurso de IA e Automação

A Inteligência Artificial é aplicada no ponto de maior atrito do processo — a **triagem inicial e análise do chamado**:
- **Classificação e Resumo:** Ao registrar ou atualizar um ticket, o fluxo estrutura automaticamente categoria, prioridade, sentimento, resumo executivo e recomendação de ação.
- **Persistência em Banco (Sustentabilidade e Desempenho):** Os resultados da IA são salvos diretamente no banco de dados em vez de serem reprocessados toda vez que a tela é aberta, reduzindo latência e consumo desnecessário de recursos/tokens.
- **Contingência (*Fallback*) e Transparência:** Em caso de indisponibilidade da IA, o chamado continua sendo salvo normalmente; sugestões automáticas são sinalizadas visualmente para revisão humana.

---

## 🛠️ Tecnologias Utilizadas

- **OutSystems** (Reactive Web / ODC)
- **OutSystems Mentor** (apoio na estruturação inicial da aplicação)
- **OutSystems Forge — OutSystems Charts** (visualização de dados no Dashboard)
- **Arquitetura Canvas** (Interface, Core e Foundation)
- **Controle de Acesso Baseado em Funções (RBAC)**

---

## 📸 Prints da Aplicação

> Substitua os caminhos abaixo pelos arquivos da pasta `docs/screenshots/` no seu repositório.

### Dashboard e Visão Geral
<img width="1920" height="1080" alt="Desktop Screenshot 2026 12 31 - 14 37 28 85" src="https://github.com/user-attachments/assets/5df26c9a-e50a-4147-8f8a-e660dfaa99f3" />


### Lista e Gestão de Tickets
<img width="1920" height="1080" alt="Desktop Screenshot 2026 12 31 - 14 38 00 62" src="https://github.com/user-attachments/assets/30ab6ad6-2405-41a7-877a-8d83347d6796" />


### Detalhe do Ticket e Comentários

<img width="1920" height="1080" alt="Desktop Screenshot 2026 12 31 - 14 39 48 23" src="https://github.com/user-attachments/assets/a5ae511b-0b50-4d27-a3b1-0f52014dfae5" />


### Logs de Auditoria
<img width="1920" height="1080" alt="Desktop Screenshot 2026 12 31 - 14 40 09 15" src="https://github.com/user-attachments/assets/c5d093d0-20f5-4639-8e2b-63a26a5422f5" />


## 🚀 Como Testar a Solução

### 1. Pré-requisitos
- Acesso a um ambiente **OutSystems (ODC ou O11)** com a biblioteca **OutSystems Charts** instalada via Forge (caso importe o projeto no Studio).
- Navegador atualizado (Chrome, Edge, Firefox ou Opera).

### 2. Acessando a Aplicação Publicada
1. Acesse a URL da aplicação publicada: `[INSIRA_AQUI_O_LINK_DO_APP]`.
2. Faça
