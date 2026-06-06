# Dashboard Operacional no Notion — Tráfego Pago
## Arquitetura Completa para Gestão de Múltiplos Clientes

> **Objetivo:** Em menos de 5 minutos por dia, saber exatamente onde agir.

---

## ÍNDICE

1. [Visão Geral do Sistema](#1-visão-geral-do-sistema)
2. [Arquitetura e Fluxo de Dados](#2-arquitetura-e-fluxo-de-dados)
3. [Databases — Estrutura Completa](#3-databases--estrutura-completa)
4. [Dashboards — Construção e Lógica](#4-dashboards--construção-e-lógica)
5. [Integrações por Ferramenta](#5-integrações-por-ferramenta)
6. [Automações](#6-automações)
7. [Rotina de Uso](#7-rotina-de-uso)
8. [Ordem de Implementação](#8-ordem-de-implementação)
9. [O que NÃO colocar no Dashboard](#9-o-que-não-colocar-no-dashboard)
10. [Recomendações Finais](#10-recomendações-finais)

---

## 1. VISÃO GERAL DO SISTEMA

### Princípio Fundamental

O dashboard não substitui as ferramentas — ele **filtra o que importa** e entrega apenas o que exige ação. O gerenciador de anúncios vai continuar existindo. O ClickUp vai continuar existindo. O que muda é que você não abre mais 12 abas para descobrir onde está o problema: o Notion te entrega isso em uma tela.

### Problema que esse sistema resolve

| Situação hoje | Depois do sistema |
|---|---|
| Abrir 6+ ferramentas para saber o estado da operação | 1 tela, 5 minutos |
| Descobrir tarde que uma conta zerou saldo | Alerta aparece automaticamente |
| Esquecer de enviar relatório de cliente | Pendência visível na fila operacional |
| Não saber qual cliente precisa de ação urgente | Dashboard HOME mostra por prioridade |
| Misturar tráfego + atendimento + reuniões na cabeça | Cada dimensão tem seu painel |

### Lógica de Três Camadas

```
CAMADA 1 — FONTES DE DADOS
Meta Ads | Google Ads | WhatsApp | ClickUp | TickTick | Planilhas

       ↓  (integração via Make/Zapier ou preenchimento manual)

CAMADA 2 — BANCO CENTRAL (Google Sheets)
Dados brutos de performance | Leads | Vendas | Tarefas | Alertas

       ↓  (sync automático ou importação manual)

CAMADA 3 — NOTION (Painel de Decisão)
Dashboard HOME | Performance | Alertas | Fila Operacional
Atendimento | Inovações | Página Individual por Cliente
```

---

## 2. ARQUITETURA E FLUXO DE DADOS

### Estrutura de Páginas no Notion

```
📁 OPERAÇÃO — TRÁFEGO PAGO
│
├── 🏠 00 — HOME (Dashboard principal)
├── 📊 01 — Performance
├── 🚨 02 — Alertas
├── 📋 03 — Fila Operacional
├── 💬 04 — Atendimento
├── 💡 05 — Inovações
├── 📅 06 — Reuniões
├── 📄 07 — Relatórios
│
├── 👥 CLIENTES
│   ├── [Cliente 1] — Página Individual
│   ├── [Cliente 2] — Página Individual
│   └── ...
│
└── 🗄️ DATABASES (ocultas na sidebar, acessadas via views)
    ├── DB: Clientes
    ├── DB: Performance
    ├── DB: Alertas
    ├── DB: Tarefas / Demandas
    ├── DB: Reuniões
    ├── DB: Relatórios
    ├── DB: Atendimento
    ├── DB: Inovações
    ├── DB: Criativos
    └── DB: Contas de Anúncio
```

### Regra de ouro para navegação

- As **databases ficam escondidas** na sidebar (marcar como "Hidden")
- Os **dashboards são páginas** que incorporam views filtradas dessas databases
- Você nunca abre a database diretamente no dia a dia — apenas os dashboards

---

## 3. DATABASES — ESTRUTURA COMPLETA

### DB 01 — Clientes

**Objetivo:** Registro mestre de todos os clientes. É a âncora central — todas as outras databases se relacionam com esta.

| Propriedade | Tipo | Descrição |
|---|---|---|
| Nome do Cliente | Título | Nome comercial |
| Status | Select | Ativo / Pausado / Cancelado / Prospecto |
| Status Geral | Select | ✅ Saudável / ⚠️ Atenção / 🔴 Crítico |
| Prioridade | Select | Alta / Média / Baixa |
| País | Select | Brasil / Portugal / Outro |
| Cidade | Texto | Cidade principal |
| Nicho | Select | Pet / Moda Infantil / Fotografia / Automotivo / Saúde / Educação / etc. |
| Plataformas | Multi-select | Meta Ads / Google Ads / TikTok Ads |
| Objetivo Principal | Select | Mensagens / Leads / Vendas / Alcance / Reconhecimento |
| Investimento Mensal | Number (R$/€) | Total investido por mês |
| Meta Principal | Texto | Meta numérica (ex: 50 leads/mês) |
| Ticket Médio | Number | Valor médio de venda |
| Responsável | Person | Gestor responsável |
| Conta Meta ID | Texto | ID da conta no Meta |
| Conta Google ID | Texto | ID da conta no Google |
| Link Gerenciador | URL | Link direto para o gerenciador |
| Link Drive | URL | Link para pasta de criativos |
| Link Planilha | URL | Link para planilha de leads/vendas |
| Última Otimização | Date | Data da última otimização |
| Último Feedback | Date | Última vez que cliente deu feedback |
| Próxima Reunião | Date | Próxima call agendada |
| Obs. Comerciais | Texto | Notas sobre o perfil comercial do cliente |
| Performance (Rel) | Relation | → DB Performance |
| Alertas (Rel) | Relation | → DB Alertas |
| Tarefas (Rel) | Relation | → DB Tarefas |
| Reuniões (Rel) | Relation | → DB Reuniões |
| Relatórios (Rel) | Relation | → DB Relatórios |
| Atendimento (Rel) | Relation | → DB Atendimento |
| Inovações (Rel) | Relation | → DB Inovações |
| Criativos (Rel) | Relation | → DB Criativos |

**Fórmulas úteis:**
- `Dias sem otimização` → `dateBetween(now(), prop("Última Otimização"), "days")`
- `Dias sem feedback` → `dateBetween(now(), prop("Último Feedback"), "days")`
- `Dias para reunião` → `dateBetween(prop("Próxima Reunião"), now(), "days")`

**Views recomendadas:**
- `Todos os Clientes` — Tabela, sem filtro
- `Clientes Ativos` — Tabela, filtro: Status = Ativo
- `Críticos e Atenção` — Tabela, filtro: Status Geral ≠ Saudável, ordenar por Status Geral
- `Alta Prioridade` — Board por Prioridade
- `Por País` — Tabela, filtro: País = Portugal / Brasil
- `Por Nicho` — Board por Nicho
- `Gallery — Visão Cards` — Gallery view com foto do cliente (útil para apresentações)

---

### DB 02 — Performance

**Objetivo:** Armazenar os dados de resultado de cada cliente por período. Cada linha é uma entrada semanal ou por campanha.

| Propriedade | Tipo | Descrição |
|---|---|---|
| Título | Título | Auto: [Cliente] — [Semana/Data] |
| Cliente | Relation | → DB Clientes |
| Plataforma | Select | Meta Ads / Google Ads / TikTok |
| Período | Date | Data de início do período |
| Tipo de Campanha | Select | Mensagens / Leads / Vendas / Alcance / Tráfego |
| Objetivo da Campanha | Texto | Descrição do objetivo |
| Resultado Principal | Number | Número do resultado (leads, mensagens, vendas, visitas) |
| Nome do Resultado | Select | Leads / Mensagens / Vendas / Visitas / Alcance |
| Custo por Resultado | Number | CPL, CPM, CPA, etc. |
| Investimento | Number | Total gasto no período |
| Impressões | Number | Total de impressões |
| Alcance | Number | Total de pessoas alcançadas |
| Cliques | Number | Total de cliques no link |
| CTR | Number (%) | Taxa de clique |
| CPC | Number | Custo por clique |
| CPM | Number | Custo por mil impressões |
| Conversões | Number | Conversões rastreadas |
| Campanhas Ativas | Number | Quantidade de campanhas ativas |
| Campanhas Pausadas | Number | Quantidade pausadas |
| Status | Select | Dentro da meta / Abaixo da meta / Acima da meta |
| Prioridade de Ação | Select | Urgente / Normal / Monitorar |
| Última Otimização | Date | Data da última ação feita |
| Ação Realizada | Texto | O que foi feito na última otimização |
| Próxima Ação | Texto | O que precisa ser feito |
| Atualizado em | Date | Data da última atualização |
| Atualizado por | Select | Automático (Make) / Manual |

**Fórmulas úteis:**
- `ROI` → `(prop("Conversões") * prop("Ticket Médio") - prop("Investimento")) / prop("Investimento") * 100`
- `Taxa de Conversão` → `prop("Conversões") / prop("Cliques") * 100`
- `Label de Resultado` → concatenação de Nome do Resultado + Custo por Resultado (para exibição no dashboard)

**Views recomendadas:**
- `Tabela Geral` — Tabela com todos campos visíveis
- `Resumo Semanal` — Tabela agrupada por Cliente, período atual
- `Abaixo da Meta` — Filtro: Status = Abaixo da meta
- `Por Plataforma` — Board por Plataforma
- `Urgente` — Filtro: Prioridade = Urgente

---

### DB 03 — Alertas

**Objetivo:** Centralizar todos os problemas que precisam de ação. É a database mais crítica para operação diária.

| Propriedade | Tipo | Descrição |
|---|---|---|
| Título | Título | Descrição curta do alerta |
| Cliente | Relation | → DB Clientes |
| Tipo de Alerta | Select | Ver lista abaixo |
| Descrição | Texto | Detalhamento (ex: "Saldo disponível: €8,36") |
| Prioridade | Select | 🔴 Alta / 🟡 Média / 🟢 Baixa |
| Ação Recomendada | Texto | O que fazer (ex: "Fazer recarga") |
| Status | Select | Pendente / Em andamento / Resolvido / Ignorado |
| Data de Criação | Date | Quando o alerta foi criado |
| Data de Resolução | Date | Quando foi resolvido |
| Tarefa Gerada | Relation | → DB Tarefas (vincula ao item de ação) |
| Origem | Select | Automático / Manual |

**Tipos de Alerta (Select):**
- Saldo baixo
- Saldo esgotado
- Campanha pausada
- Nenhuma campanha ativa
- CPL acima da média
- CPM muito alto
- CTR muito baixo
- Sem resultado nos últimos 3 dias
- Criativo possivelmente fatigado
- Cliente sem feedback comercial
- Atendimento atrasado
- Pendência vencida
- Reunião sem pauta
- Relatório não enviado
- Conta suspensa
- Pixel com problema
- Budget limitado (Google)
- Novo criativo necessário

**Regra de prioridade:**
- Alta: impacto direto na campanha (saldo, suspensão, 0 campanha ativa)
- Média: impacto em performance (CPL alto, CTR baixo, fatiga)
- Baixa: operacional/relacionamento (relatório, pauta, feedback)

**Views recomendadas:**
- `Alertas Ativos` — Filtro: Status = Pendente, ordenar por Prioridade
- `Alta Prioridade` — Filtro: Prioridade = Alta e Status = Pendente
- `Por Cliente` — Agrupado por Cliente
- `Histórico` — Filtro: Status = Resolvido

---

### DB 04 — Tarefas / Demandas

**Objetivo:** Fila operacional de tudo que precisa ser feito. Conectada a clientes e alertas.

| Propriedade | Tipo | Descrição |
|---|---|---|
| Título | Título | Descrição da tarefa |
| Cliente | Relation | → DB Clientes |
| Alerta Relacionado | Relation | → DB Alertas (se a tarefa veio de um alerta) |
| Tipo | Select | Ver lista abaixo |
| Status | Select | Urgente / Hoje / Esta semana / Aguardando cliente / Aguardando equipe / Resolvido |
| Prioridade | Select | Alta / Média / Baixa |
| Prazo | Date | Data limite |
| Responsável | Person | Quem executa |
| Descrição | Texto | Detalhamento da tarefa |
| Estimativa | Select | 5 min / 15 min / 30 min / 1h / +1h |
| ClickUp ID | Texto | ID da tarefa no ClickUp (para referência) |
| Concluída em | Date | Data de conclusão |

**Tipos de Tarefa (Select):**
- Recarga de conta
- Subir campanha
- Pausar campanha
- Revisar campanha
- Criar criativo
- Aprovar criativo
- Enviar relatório
- Cobrar feedback
- Montar pauta de reunião
- Revisar atendimento
- Atualizar planilha
- Criar inovação
- Configurar pixel
- Responder cliente
- Análise de dados
- Outro

**Views recomendadas:**
- `Fila do Dia` — Filtro: Status = Urgente ou Hoje, ordenar por Prioridade
- `Board Kanban` — Board por Status
- `Atrasadas` — Filtro: Prazo < hoje e Status ≠ Resolvido
- `Aguardando` — Filtro: Status = Aguardando cliente ou Aguardando equipe
- `Por Cliente` — Agrupado por Cliente
- `Semana Atual` — Filtro: Prazo dentro da semana atual

---

### DB 05 — Reuniões

**Objetivo:** Registrar todas as calls com clientes, incluindo pauta, notas e ações geradas.

| Propriedade | Tipo | Descrição |
|---|---|---|
| Título | Título | Ex: "Reunião Mensal — Fauna Criadouro" |
| Cliente | Relation | → DB Clientes |
| Data | Date | Data e hora da reunião |
| Tipo | Select | Mensal / Quinzenal / Emergencial / Onboarding / Encerramento |
| Status | Select | Agendada / Pauta criada / Realizada / Cancelada |
| Participantes | Person | Quem participa |
| Link da Call | URL | Link Zoom/Meet/Teams |
| Pauta | Texto | Tópicos a discutir |
| Notas | Texto | O que foi discutido |
| Ações Geradas | Relation | → DB Tarefas (tarefas que surgiram da reunião) |
| Próxima Reunião | Date | Agendamento da próxima |
| Gravação | URL | Link da gravação |

**Views recomendadas:**
- `Reuniões Hoje` — Filtro: Data = hoje
- `Esta Semana` — Filtro: Data dentro da semana
- `Sem Pauta` — Filtro: Status = Agendada e Pauta está vazia
- `Histórico` — Filtro: Status = Realizada, ordenar por Data desc
- `Calendário` — Calendar view por Data

---

### DB 06 — Relatórios

**Objetivo:** Controlar o envio e status de relatórios por cliente.

| Propriedade | Tipo | Descrição |
|---|---|---|
| Título | Título | Ex: "Relatório Maio — Fauna Criadouro" |
| Cliente | Relation | → DB Clientes |
| Período | Select | Semanal / Quinzenal / Mensal |
| Mês/Ano de Referência | Date | Mês do relatório |
| Status | Select | Não iniciado / Em produção / Enviado / Aprovado |
| Data de Envio | Date | Quando foi enviado |
| Data Limite | Date | Prazo para enviar |
| Link do Relatório | URL | Link para o documento/apresentação |
| Canal de Envio | Select | WhatsApp / E-mail / Notion / Drive |
| Feedback do Cliente | Texto | Resposta do cliente sobre o relatório |
| Dados de Performance | Relation | → DB Performance |

**Fórmula:**
- `Atrasado` → `and(prop("Data Limite") < now(), prop("Status") != "Enviado")`

**Views recomendadas:**
- `Pendentes` — Filtro: Status ≠ Enviado
- `Atrasados` — Filtro: Atrasado = true
- `Esta Semana` — Filtro: Data Limite dentro da semana
- `Por Cliente` — Agrupado por Cliente

---

### DB 07 — Atendimento

**Objetivo:** Monitorar gargalos no processo comercial e de atendimento dos leads gerados pelos anúncios.

| Propriedade | Tipo | Descrição |
|---|---|---|
| Título | Título | Ex: "Atendimento — Fauna Criadouro — Jun/25" |
| Cliente | Relation | → DB Clientes |
| Canal | Select | WhatsApp / Instagram DM / E-mail / Telefone / CRM |
| Responsável pelo Atendimento | Texto | Nome do atendente do cliente |
| Último Feedback | Date | Quando o cliente deu retorno sobre atendimento |
| Leads Gerados | Number | Total no período |
| Vendas Confirmadas | Number | Total de vendas |
| Taxa de Conversão | Formula | Vendas / Leads * 100 |
| Tempo Médio de Resposta | Select | < 5 min / 5–30 min / 30 min–1h / +1h / Não monitora |
| Problemas Identificados | Multi-select | Ver lista abaixo |
| Necessita Ação | Checkbox | Sim/Não |
| Próxima Ação Comercial | Texto | O que deve ser feito |
| Data da Análise | Date | Quando essa linha foi avaliada |
| Observações | Texto | Notas livres |
| Performance (Rel) | Relation | → DB Performance |

**Problemas de Atendimento (Multi-select):**
- Demora na resposta
- Falta de follow-up
- Lead sem retorno
- Atendimento apenas envia preço
- Não registra venda
- Não preenche planilha
- Baixa conversão
- Falta de sondagem
- Abordagem não consultiva
- Lead de baixa qualidade
- Horário de atendimento limitado
- Sem script/processo definido

**Views recomendadas:**
- `Necessita Ação` — Filtro: Necessita Ação = true
- `Baixa Conversão` — Filtro: Taxa de Conversão < 10%
- `Por Cliente` — Agrupado por Cliente
- `Com Problemas` — Filtro: Problemas Identificados não está vazio

---

### DB 08 — Inovações

**Objetivo:** Banco de ideias e melhorias estratégicas por cliente. Transforma insights em ações rastreáveis.

| Propriedade | Tipo | Descrição |
|---|---|---|
| Título | Título | Nome da inovação |
| Cliente | Relation | → DB Clientes |
| Tipo | Select | Ver lista abaixo |
| Descrição | Texto | O que é a inovação e por que faz sentido |
| Status | Select | Ideia / Aprovado / Em execução / Implementado / Descartado |
| Impacto Esperado | Select | Alto / Médio / Baixo |
| Esforço Necessário | Select | Alto / Médio / Baixo |
| Score | Formula | Impacto - Esforço (para priorização) |
| Responsável | Person | Quem executa |
| Data Prevista | Date | Quando deve ser implementado |
| Data de Implementação | Date | Quando foi efetivamente feito |
| Resultado Observado | Texto | O que aconteceu após implementar |
| Tarefas Relacionadas | Relation | → DB Tarefas |

**Tipos de Inovação (Select):**
- Criativos
- Oferta
- Landing Page
- Atendimento
- Remarketing
- Google Meu Negócio
- CRM
- Automação
- Conteúdo
- Campanha sazonal
- Prova social
- Segmentação
- Funil
- Copy / Hook
- Teste A/B
- Novo formato (Reels, Stories, etc.)

**Views recomendadas:**
- `Backlog Geral` — Tabela, ordenar por Score desc
- `Em Execução` — Filtro: Status = Em execução
- `Por Cliente` — Agrupado por Cliente
- `Alto Impacto` — Filtro: Impacto = Alto, ordenar por Esforço asc
- `Board por Status` — Kanban por Status

---

### DB 09 — Criativos

**Objetivo:** Banco de criativos por cliente — rastrear performance e fadiga.

| Propriedade | Tipo | Descrição |
|---|---|---|
| Título | Título | Nome do criativo |
| Cliente | Relation | → DB Clientes |
| Formato | Select | Imagem / Vídeo / Carrossel / Stories / Reels |
| Copy (Título) | Texto | Manchete do anúncio |
| Copy (Corpo) | Texto | Texto principal |
| CTA | Select | Enviar mensagem / Saiba mais / Comprar / Cadastrar |
| Status | Select | Em produção / Ativo / Pausado / Fatigado / Arquivado |
| Data de Lançamento | Date | Quando foi ao ar |
| CTR | Number (%) | Taxa de clique |
| CPM | Number | Custo por mil |
| Resultado | Number | Resultado gerado |
| Gasto | Number | Quanto foi investido neste criativo |
| Dias Ativos | Formula | dateBetween(now(), prop("Data de Lançamento"), "days") |
| Plataforma | Select | Meta / Google |
| Link do Arquivo | URL | Link para o Drive/arquivo |
| Observações | Texto | Notas de performance |

**Views recomendadas:**
- `Ativos por Cliente` — Filtro: Status = Ativo, agrupado por Cliente
- `Fatigados` — Filtro: Status = Fatigado
- `Melhores Criativos` — Tabela, ordenar por CTR desc
- `Produção Pendente` — Filtro: Status = Em produção

---

### DB 10 — Contas de Anúncio

**Objetivo:** Controle financeiro e de saúde das contas de anúncio.

| Propriedade | Tipo | Descrição |
|---|---|---|
| Nome da Conta | Título | Nome da conta no gerenciador |
| Cliente | Relation | → DB Clientes |
| Plataforma | Select | Meta Ads / Google Ads |
| ID da Conta | Texto | ID numérico da conta |
| Moeda | Select | BRL / EUR / USD |
| Saldo Disponível | Number | Saldo atual |
| Limite de Crédito | Number | Limite da conta |
| Status | Select | Ativa / Saldo baixo / Sem saldo / Suspensa / Pausada |
| Método de Pagamento | Select | Cartão / Boleto / Pré-pago / Pós-pago |
| Próxima Cobrança | Date | Data prevista de cobrança |
| Alerta de Saldo Mínimo | Number | A partir de qual valor gerar alerta |
| Último Acesso | Date | Última vez que a conta foi verificada |
| Observações | Texto | Notas sobre a conta |

**Fórmula:**
- `Saldo Crítico` → `prop("Saldo Disponível") <= prop("Alerta de Saldo Mínimo")`

**Views recomendadas:**
- `Todas as Contas` — Tabela
- `Saldo Baixo / Esgotado` — Filtro: Status = Saldo baixo ou Sem saldo
- `Por Plataforma` — Agrupado por Plataforma
- `Por Cliente` — Agrupado por Cliente

---

## 4. DASHBOARDS — CONSTRUÇÃO E LÓGICA

### DASHBOARD 00 — HOME

**Como montar essa tela:**

A página HOME é construída com blocos de texto, callouts e views embutidas de databases. Não use gráficos. Use tabelas filtradas e callouts coloridos.

**Estrutura visual da página:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🏠  OPERAÇÃO — [DATA DE HOJE]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 ESTADO GERAL                    [Atualizado: hoje]
┌─────────────────────────────────────────┐
│  Clientes Ativos: XX                    │
│  ✅ Saudáveis: XX                       │
│  ⚠️  Atenção: XX                        │
│  🔴 Críticos: XX                        │
└─────────────────────────────────────────┘

🚨 ALERTAS CRÍTICOS                [View: Alta Prioridade]
[View embutida da DB Alertas — filtro: Alta + Pendente]

📋 FILA DO DIA                     [View: Urgente + Hoje]
[View embutida da DB Tarefas — filtro: Urgente ou Hoje]

📅 CALLS DE HOJE                   [View: Reuniões Hoje]
[View embutida da DB Reuniões — filtro: Data = hoje]

🔴 CONTAS SEM SALDO / SALDO BAIXO  [View: Contas Críticas]
[View embutida da DB Contas — filtro: Status crítico]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📝 ANOTAÇÕES DO DIA
[Bloco de texto livre para notas rápidas]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Blocos específicos a usar:**

1. **Callout colorido** para estado geral (não é database — é um bloco manual ou atualizado pelo Make)
2. **Linked Database View** da DB Alertas com filtro: Prioridade = Alta, Status = Pendente, máximo 5 linhas visíveis
3. **Linked Database View** da DB Tarefas com filtro: Status = Urgente ou Hoje
4. **Linked Database View** da DB Reuniões com filtro: Data = hoje
5. **Linked Database View** da DB Contas com filtro: Status = Sem saldo ou Saldo baixo
6. **Bloco de texto livre** para anotações do dia

**Colunas recomendadas para as views no HOME:**
- Alertas: Cliente | Tipo de Alerta | Prioridade | Ação Recomendada
- Tarefas: Tarefa | Cliente | Status | Prazo | Estimativa
- Reuniões: Cliente | Data | Status
- Contas: Cliente | Plataforma | Saldo | Status

**O que NÃO colocar no HOME:**
- Gráficos
- Métricas de performance detalhadas
- Histórico de tarefas concluídas
- Inovações (tem painel próprio)

---

### DASHBOARD 01 — PERFORMANCE

**Objetivo:** Visão consolidada de todos os clientes com a métrica correta por objetivo de campanha.

**Estrutura visual:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📊  PERFORMANCE — SEMANA ATUAL
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[View: DB Performance — Tabela Resumo Semanal]

Colunas exibidas:
Cliente | Plataforma | Objetivo | Resultado | Custo/Resultado |
Investimento | CPM | CTR | Status | Última Otimização
```

**Lógica de métricas por objetivo (crítico):**

| Objetivo | Coluna "Resultado" | Coluna "Custo/Resultado" | Colunas de Apoio |
|---|---|---|---|
| Mensagens | Nº de mensagens | Custo por mensagem | CTR, CPC |
| Leads | Nº de leads | Custo por lead (CPL) | CTR, CPC |
| Vendas | Nº de vendas | Custo por venda (CPA) | CTR, Conversão |
| Alcance / Reconhecimento | Visitas ou Alcance | Custo por visita / CPM | CPM, Alcance |
| Tráfego | Cliques | CPC | CTR, Cliques |

**Exemplo de linha para campanha de alcance (Fauna Criadouro):**
```
Fauna Criadouro | Meta Ads | Alcance | 4.200 visitas | R$ 0,08/visita | R$340 | CPM: R$18,50 | ✅ Dentro da meta
```

**Views no dashboard de Performance:**
- `Semana Atual` (padrão ao abrir a página)
- `Abaixo da Meta` — filtro: Status = Abaixo da meta
- `Por Plataforma` — agrupado por Plataforma
- `Última Otimização` — ordenado por data de última otimização asc (mais antigos primeiro = mais urgente)

**Como puxar os dados:**
- Preenchimento semanal via automação (Make → Sheets → Notion)
- Ou preenchimento manual toda segunda-feira com dados dos últimos 7 dias
- Usar uma data fixa de período (ex: "Sem 01/06 a 07/06") para filtrar por semana

---

### DASHBOARD 02 — ALERTAS

**Objetivo:** Lista de problemas ativos, ordenados por urgência, com ação recomendada.

**Estrutura visual:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🚨  ALERTAS ATIVOS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[🔴 Alta Prioridade]
[View filtrada: Prioridade = Alta, Status = Pendente]

[🟡 Média Prioridade]
[View filtrada: Prioridade = Média, Status = Pendente]

[🟢 Baixa Prioridade]
[View filtrada: Prioridade = Baixa, Status = Pendente]
```

**Colunas das views:**
Cliente | Tipo de Alerta | Descrição | Ação Recomendada | Status | Data de Criação

**Como transformar alerta em tarefa:**
1. Ao criar o alerta (automático ou manual), há um botão "Gerar Tarefa" via Notion Button (recurso nativo)
2. Ou criar manualmente na DB Tarefas e vincular via propriedade "Alerta Relacionado"
3. Quando a tarefa é resolvida, marcar o alerta como Resolvido

**Regra operacional:**
- Alerta de Alta ativa → deve ter uma tarefa correspondente obrigatoriamente
- Alerta Médio → tarefa opcional, mas monitorado
- Alerta Baixo → registrado para não perder, não bloqueia o dia

---

### DASHBOARD 03 — FILA OPERACIONAL

**Objetivo:** Painel de execução. O que fazer, em que ordem, para qual cliente.

**Estrutura visual (Kanban por Status):**

```
| URGENTE | HOJE | ESTA SEMANA | AGUARDANDO CLIENTE | AGUARDANDO EQUIPE | RESOLVIDO |
```

**Como configurar o Kanban:**
- View tipo Board na DB Tarefas
- Agrupado por Status
- Colunas: Urgente / Hoje / Esta semana / Aguardando cliente / Aguardando equipe / Resolvido
- Esconder coluna Resolvido por padrão (só ver quando quiser revisar)
- Mostrar no card: Cliente | Tipo de Tarefa | Prazo | Estimativa de tempo

**View adicional — Lista do Dia (para uso na manhã):**
- Tipo: Tabela
- Filtro: Status = Urgente ou Hoje
- Ordenar: Prioridade desc, Prazo asc
- Colunas: Tarefa | Cliente | Status | Prazo | Estimativa

**Conexão com Alertas:**
- Todo alerta de Alta prioridade deve gerar uma tarefa no status "Urgente"
- A propriedade "Alerta Relacionado" na DB Tarefas conecta os dois registros

**Conexão com Reuniões:**
- Ao registrar uma reunião como "Realizada", as ações dela devem ir para a DB Tarefas automaticamente (ou manualmente)

---

### DASHBOARD 04 — ATENDIMENTO

**Objetivo:** Mapa de gargalos comerciais. Onde os leads chegam mas não viram vendas.

**Estrutura visual:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
💬  ATENDIMENTO — VISÃO POR CLIENTE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[🚨 Necessita Ação]
[View filtrada: Necessita Ação = true]

[Tabela Geral]
[Todos os clientes, ordenado por Taxa de Conversão asc]
```

**Colunas da view:**
Cliente | Leads | Vendas | Taxa de Conversão | Problemas | Tempo de Resposta | Próxima Ação | Data da Análise

**Como cruzar atendimento com performance:**
- Na página individual de cada cliente, mostrar lado a lado:
  - View de Performance (anúncios gerando leads)
  - View de Atendimento (o que acontece com esses leads)
- Isso deixa evidente quando o problema não é o anúncio — é o atendimento

**Uso em reuniões:**
1. Antes da call: abrir a linha do cliente no dashboard de Atendimento
2. Preencher "Problemas Identificados" com o que foi discutido
3. Definir "Próxima Ação Comercial" com prazo
4. Isso vira pauta da próxima reunião automaticamente

---

### DASHBOARD 05 — INOVAÇÕES

**Objetivo:** Banco estratégico. Nenhuma ideia fica solta — cada uma tem um cliente, um tipo, um impacto esperado e um responsável.

**Estrutura visual:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
💡  INOVAÇÕES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[Em Execução] → Board por Status
[Backlog Priorizado] → Tabela ordenada por Score (Impacto - Esforço)
```

**Regra de priorização (Score):**
- Alto impacto + Baixo esforço = Score 4 → fazer primeiro
- Alto impacto + Alto esforço = Score 2 → planejar
- Baixo impacto + Baixo esforço = Score 2 → fazer quando sobrar tempo
- Baixo impacto + Alto esforço = Score 0 → descartar

**Como não deixar ideias soltas:**
- Sempre que surgir uma ideia (reunião, análise, benchmarking), abrir o Notion e criar uma linha na DB Inovações em menos de 1 minuto
- Preencher só: Cliente, Tipo, Título, Impacto esperado
- Refinar depois (descrição, data, responsável)
- Revisar o backlog toda semana

---

### DASHBOARD 06 — PÁGINA INDIVIDUAL POR CLIENTE

**Template da página de cliente:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[LOGO] NOME DO CLIENTE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 INFORMAÇÕES GERAIS
Nicho | País | Cidade | Responsável
Plataformas | Objetivo | Investimento | Ticket Médio
Links: Gerenciador | Drive | Planilha | WhatsApp

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🚨 ALERTAS ATIVOS
[View filtrada da DB Alertas: Cliente = este cliente, Status = Pendente]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📊 PERFORMANCE — ÚLTIMAS 4 SEMANAS
[View filtrada da DB Performance: Cliente = este cliente]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📋 TAREFAS ABERTAS
[View filtrada da DB Tarefas: Cliente = este cliente, Status ≠ Resolvido]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
💬 ATENDIMENTO
[View filtrada da DB Atendimento: Cliente = este cliente]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
💡 INOVAÇÕES
[View filtrada da DB Inovações: Cliente = este cliente]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📅 REUNIÕES
[View filtrada da DB Reuniões: Cliente = este cliente]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📄 RELATÓRIOS
[View filtrada da DB Relatórios: Cliente = este cliente]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🎨 CRIATIVOS ATIVOS
[View filtrada da DB Criativos: Cliente = este cliente, Status = Ativo]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📝 HISTÓRICO DE DECISÕES
[Bloco de texto ou toggle list com decisões importantes]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📋 OBSERVAÇÕES COMERCIAIS
[Bloco de texto livre]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Como criar o template:**
1. Criar a primeira página de cliente do zero
2. Configurar todos os blocos e views filtradas
3. Usar "Duplicate" para criar páginas de novos clientes
4. Atualizar apenas o filtro das views (Cliente = [novo cliente])

---

## 5. INTEGRAÇÕES POR FERRAMENTA

### Meta Ads → Google Sheets → Notion

**O que puxar:**

| Métrica | Frequência | Como |
|---|---|---|
| Investimento | Diário | API Meta via Make |
| Impressões / Alcance | Diário | API Meta via Make |
| Cliques / CTR / CPC / CPM | Diário | API Meta via Make |
| Leads (form / instant) | Diário | API Meta via Make |
| Mensagens iniciadas | Diário | API Meta via Make |
| Compras (pixel) | Diário | API Meta via Make |
| Custo por resultado | Calculado no Sheets | Fórmula |
| Campanhas ativas/pausadas | Diário | API Meta via Make |
| Saldo da conta | Diário | API Meta via Make |

**Fluxo técnico:**
```
Meta Ads API → Make (Scenario) → Google Sheets (aba "Meta Raw")
→ Aba "Consolidado" (fórmulas de agregação)
→ Notion via Make (atualiza DB Performance)
```

**Campos que não vêm da API (preenchimento manual):**
- Ação realizada (o que você otimizou)
- Próxima ação prevista
- Status do cliente (saudável/atenção/crítico)
- Observações qualitativas

---

### Google Ads → Google Sheets → Notion

**O que puxar:**

| Métrica | Frequência |
|---|---|
| Investimento | Diário |
| Cliques / CTR / CPC | Diário |
| Conversões / Custo por conversão | Diário |
| Campanhas limitadas por orçamento | Diário |
| Campanhas ativas / pausadas | Diário |

**Diferença importante:** Google Ads tem integração nativa com Google Sheets via add-on "Google Ads" — use isso antes de precisar do Make. Configure relatórios automáticos que atualizam a planilha diariamente.

---

### WhatsApp → Atendimento (manual ou semi-automático)

**O que é possível automatizar:**
- Tempo de resposta (via ferramentas como Wati, ZapSign, Kommo, Hubspot)
- Volume de conversas abertas
- Leads sem resposta (se usar CRM integrado ao WhatsApp)

**O que provavelmente será manual:**
- Qualidade do atendimento (análise qualitativa)
- Motivos de perda
- Taxas de conversão (se o cliente não usa CRM)
- Problemas identificados

**Recomendação prática:**
- Pedir ao cliente uma planilha simples toda semana: Leads recebidos | Respostas | Vendas | Perdas
- Integrar essa planilha com o Notion via Make ou preenchimento manual mensal
- Reservar 15 minutos por semana para analisar o atendimento de cada cliente

---

### ClickUp → Notion

**Cenário de integração:**
```
ClickUp → Make → Notion (DB Tarefas)
```

**O que sincronizar:**
- Tarefas abertas por cliente (filtradas por lista/projeto)
- Tarefas vencidas
- Status das tarefas
- Prazo

**Alternativa mais simples:**
- Usar ClickUp apenas para tarefas de equipe/colaboração
- Usar o Notion como painel de visão — não duplicar tarefas
- Regra: se a tarefa tem colaboradores → ClickUp; se é sua sozinho → Notion

---

### TickTick vs ClickUp — Como dividir o uso

| Ferramenta | Uso ideal |
|---|---|
| TickTick | Rotina pessoal, lembretes, hábitos, tarefas rápidas |
| ClickUp | Tarefas de projeto com equipe, prazos formais, delegação |
| Notion (DB Tarefas) | Visão operacional de clientes — o que precisa ser feito hoje |

**Regra de ouro:** Não tente sincronizar as 3 ferramentas. O Notion DB Tarefas é para gestão de clientes. O TickTick é para sua rotina pessoal. O ClickUp é para projetos com equipe. Cada uma tem um papel diferente.

---

### Google Sheets — Papel Central

As planilhas são o **banco de dados intermediário** do sistema. Elas recebem dados brutos das plataformas e os transformam antes de entrar no Notion.

**Estrutura sugerida para a planilha central:**

| Aba | Conteúdo |
|---|---|
| Meta Raw | Dados brutos da API Meta (um cliente por aba filha) |
| Google Raw | Dados brutos do Google Ads |
| Consolidado | Métricas agregadas por cliente e por semana |
| Leads | Registro de leads por cliente (manual ou integrado) |
| Vendas | Registro de vendas confirmadas (manual) |
| Atendimento | Dados de conversão por cliente |
| Histórico | Dados mensais consolidados |

**O Notion lê da aba "Consolidado"** — esta aba tem fórmulas que processam os dados brutos e entregam apenas o que importa (custo por resultado, totais, comparativos).

---

## 6. AUTOMAÇÕES

### Prioridade 1 — Implementar primeiro (alto impacto, viável rapidamente)

#### 1. Alerta automático de saldo baixo
```
Trigger: diário às 8h
Fonte: API Meta / Google Ads
Ação: se saldo < R$XX → criar linha na DB Alertas com prioridade Alta
Ferramenta: Make
Tempo de setup: 2-4h
```

#### 2. Alerta de campanha pausada
```
Trigger: diário às 8h
Fonte: API Meta / Google Ads
Ação: se campanhas_ativas = 0 → criar alerta
Ferramenta: Make
Tempo de setup: 2-3h
```

#### 3. Atualização diária de performance
```
Trigger: diário às 7h (antes de você abrir o dashboard)
Fonte: API Meta → Google Sheets → Notion
Ação: atualizar DB Performance com dados do dia anterior
Ferramenta: Make
Tempo de setup: 4-8h
```

---

### Prioridade 2 — Implementar depois de estabilizar o básico

#### 4. Relatório de meta em risco
```
Trigger: toda segunda-feira às 9h
Ação: verificar quais clientes estão abaixo de 70% da meta semanal → criar alerta
Ferramenta: Make + Sheets (cálculo) → Notion
```

#### 5. Lembrete de reunião sem pauta
```
Trigger: 48h antes da reunião
Ação: se Pauta estiver vazia → criar tarefa "Montar pauta de reunião"
Ferramenta: Notion Automations (nativo) ou Make
```

#### 6. Alerta de relatório não enviado
```
Trigger: diário
Ação: se Data Limite < hoje e Status ≠ Enviado → criar alerta
Ferramenta: Notion Automations (nativo)
```

---

### Prioridade 3 — Automações avançadas (para quando o sistema estiver maduro)

#### 7. Alerta de fadiga de criativo
```
Trigger: semanal
Ação: se CTR do criativo caiu >30% vs semana anterior → criar alerta
Ferramenta: Sheets + Make + Notion
```

#### 8. Resumo semanal automático
```
Trigger: toda segunda-feira às 8h
Ação: compilar dados dos últimos 7 dias e criar uma entrada semanal na DB Performance
Ferramenta: Make + Sheets
```

#### 9. Sincronização bidirecional ClickUp ↔ Notion
```
Trigger: mudança de status no ClickUp
Ação: atualizar status na DB Tarefas do Notion
Ferramenta: Make (Webhooks)
Observação: alta complexidade — só implementar se realmente necessário
```

---

### O que NÃO automatizar (por enquanto)

- Análise qualitativa de criativos (requer julgamento humano)
- Classificação de problemas de atendimento
- Prioridade de inovações (requer contexto estratégico)
- Histórico de decisões
- Notas de reunião

**Regra de ouro da automação:** Automatize apenas o que é repetitivo, baseado em dados e não requer julgamento. Tudo que exige análise → manual.

---

### Stack tecnológica recomendada

| Camada | Ferramenta | Custo |
|---|---|---|
| Integração e automação | Make (ex-Integromat) | ~R$50-150/mês |
| Banco intermediário | Google Sheets | Grátis |
| Dashboard e gestão | Notion | ~R$50/mês (Plus) |
| Alternativa ao Make | n8n (self-hosted) | Grátis (requer servidor) |

---

## 7. ROTINA DE USO

### Rotina Diária — 25 a 40 minutos

```
⏱️ 08:00 — Abertura do Dashboard HOME (5 min)
├── Ver alertas críticos (Alta Prioridade)
├── Checar contas sem saldo / saldo baixo
├── Ver campanhas pausadas
└── Ler a fila de tarefas urgentes do dia

⏱️ 08:05 — Ação imediata em alertas críticos (15 min)
├── Contatar cliente sobre saldo (WhatsApp)
├── Reativar campanha pausada se autorizado
└── Escalar problemas urgentes

⏱️ 08:20 — Revisão de performance (10 min)
├── Abrir Dashboard de Performance
├── Verificar clientes "Abaixo da Meta"
├── Verificar criativos com CTR em queda
└── Anotar próximas otimizações na DB Tarefas

⏱️ 08:30 — Execução das tarefas do dia
├── Seguir a Fila Operacional (Urgente → Hoje)
├── Atualizar status de cada tarefa ao concluir
└── Registrar o que foi feito em "Ação Realizada" na DB Performance

⏱️ Final do dia — Fechamento (5 min)
├── Mover tarefas não concluídas de "Hoje" para "Esta semana" ou "Urgente"
├── Registrar novos alertas identificados durante o dia
└── Anotar insights rápidos no bloco de "Notas do Dia"
```

---

### Rotina Semanal — Segunda-feira (45 a 60 min)

```
⏱️ Segunda cedo — Revisão semanal

1. Abrir Dashboard de Performance
   └── Ver resumo dos últimos 7 dias por cliente
   └── Identificar clientes abaixo da meta

2. Verificar e fechar alertas da semana anterior
   └── Marcar como Resolvido os que foram tratados
   └── Escalar os que continuam pendentes

3. Revisar relatórios da semana
   └── Verificar quais precisam ser enviados
   └── Criar tarefas para os relatórios pendentes

4. Revisar atendimento
   └── Contato com clientes sobre feedback comercial
   └── Atualizar DB Atendimento com novidades

5. Planejar inovações da semana
   └── Abrir Dashboard de Inovações
   └── Selecionar 1-2 inovações para implementar
   └── Criar tarefas relacionadas

6. Preparar pautas das reuniões da semana
   └── Ver calls agendadas no Dashboard HOME
   └── Criar pauta na DB Reuniões para cada call
```

---

### Rotina Mensal — Primeiro dia útil do mês (2-3 horas)

```
⏱️ Revisão Mensal

1. Performance mensal
   └── Consolidar dados do mês no Dashboard de Performance
   └── Comparar mês atual vs mês anterior por cliente
   └── Identificar clientes que evoluíram / regrediram

2. Revisão de prioridades
   └── Atualizar Status Geral (Saudável / Atenção / Crítico)
   └── Revisar prioridade de cada cliente
   └── Atualizar metas se necessário

3. Análise de atendimento mensal
   └── Revisar taxa de conversão de cada cliente
   └── Identificar padrões de problemas
   └── Definir ações para o próximo mês

4. Revisão de inovações
   └── Ver o que foi implementado
   └── Registrar resultados observados
   └── Definir novas inovações para o mês

5. Relatórios mensais
   └── Confirmar envio de todos os relatórios
   └── Coletar feedbacks dos clientes

6. Revisão do próprio dashboard
   └── O que está funcionando bem?
   └── O que precisa ser ajustado?
   └── Alguma database que não está sendo usada?
```

---

## 8. ORDEM DE IMPLEMENTAÇÃO

### Fase 1 — Fundação (Semana 1-2)

**Objetivo:** Ter o básico funcionando antes de automatizar qualquer coisa.

```
Dia 1: Criar a estrutura de páginas no Notion
├── Criar a hierarquia de pastas
├── Criar as 10 databases com propriedades básicas
└── Testar relações entre databases

Dia 2-3: Cadastrar todos os clientes
├── Preencher a DB Clientes com todos os dados
├── Criar as páginas individuais de cada cliente
└── Configurar os links importantes

Dia 4-5: Montar os dashboards manualmente
├── HOME: criar a estrutura e adicionar as views
├── Performance: montar a tabela com dados do último período
└── Alertas: cadastrar os alertas existentes manualmente

Dia 6-7: Montar os dashboards restantes
├── Fila Operacional: migrar tarefas urgentes do ClickUp/TickTick
├── Atendimento: preencher dados básicos de cada cliente
└── Inovações: registrar ideias que já existem "na cabeça"
```

---

### Fase 2 — Refinamento (Semana 3-4)

**Objetivo:** Usar o sistema diariamente e ajustar o que não funciona.

```
Semana 3: Usar o dashboard todos os dias
├── Abrir o HOME toda manhã
├── Registrar alertas manualmente quando identificar
├── Atualizar tarefas diariamente
└── Anotar o que falta ou está difícil de usar

Semana 4: Ajustar com base no uso real
├── Remover propriedades que não usou
├── Adicionar campos que percebeu que faltam
├── Criar views adicionais que precisou
└── Simplificar o que ficou complexo demais
```

---

### Fase 3 — Automação (Mês 2)

**Objetivo:** Automatizar apenas o que já está funcionando manualmente.

```
Semana 1-2 do Mês 2:
├── Configurar Make: alerta de saldo baixo (Meta + Google)
├── Configurar Make: alerta de campanhas pausadas
└── Configurar Make: atualização diária de performance (Sheets → Notion)

Semana 3-4 do Mês 2:
├── Configurar Notion Automations: lembrete de relatório
├── Configurar Notion Automations: lembrete de reunião sem pauta
└── Ajustar automações com base no que veio errado
```

---

### Fase 4 — Expansão (Mês 3+)

**Objetivo:** Adicionar inteligência e automações avançadas.

```
├── Alerta de fadiga de criativo
├── Resumo semanal automático
├── Dashboard de comparativo mensal
├── Integração com WhatsApp Business API (se cliente usa CRM)
└── Relatórios automáticos para clientes
```

---

## 9. O QUE NÃO COLOCAR NO DASHBOARD

### Métricas de vaidade a evitar

| Métrica | Por que evitar |
|---|---|
| Total de impressões globais | Não indica resultado — use só por cliente quando relevante |
| Número de posts no Instagram | Não é gestão de tráfego pago |
| Seguidores ganhos | Fora do escopo operacional |
| Engajamento orgânico | Não está sendo pago — não pertence aqui |
| Score de qualidade de anúncio | Relevante apenas no gerenciador |
| Frequência de anúncio | Só útil no contexto de fadiga — deixe na DB Criativos |

---

### Blocos que poluem o HOME

- Gráficos de linha com evolução histórica (útil em relatórios, não no dia a dia)
- Tabela com todas as métricas de todos os clientes (use filtros, não mostre tudo)
- Calendário editorial de redes sociais (outro escopo)
- Lista de tarefas concluídas (só mostrar ativas)
- Badges e emblemas de "cliente do mês" (decorativo, não operacional)
- Inovações pendentes (tem painel próprio)
- Histórico de reuniões antigas (só as próximas)

---

### Erros comuns a evitar

1. **Criar uma database para cada coisa pequeníssima** — 10 databases são o limite. Se surgir necessidade de uma 11ª, veja se cabe em uma existente.

2. **Automatizar antes de validar manualmente** — Automatize só o que já provou que funciona na mão.

3. **Mostrar o mesmo dado em 3 lugares diferentes** — Escolha onde cada dado vive e use views filtradas para mostrar em outros dashboards.

4. **Propriedades que nunca são preenchidas** — Revise mensalmente. Se uma propriedade ficou vazia 3 meses seguidos, delete.

5. **Dashboard bonito mas lento** — Notion fica lento com muitas views na mesma página. Se ficar pesado, separe em abas ou sub-páginas.

6. **Misturar ClickUp e Notion para tarefas** — Escolha um para cada coisa e não tente espelhar tudo em ambos.

7. **Não usar o sistema por 3 dias e abandonar** — O sistema só funciona se for aberto toda manhã. Crie um hábito antes de adicionar automações.

---

## 10. RECOMENDAÇÕES FINAIS

### Os 3 dashboards que você vai abrir todo dia

1. **HOME** — Para saber onde agir
2. **Fila Operacional** — Para executar
3. **Performance** — Para validar se as ações estão funcionando

Os outros (Atendimento, Inovações, Reuniões) são abertos por demanda — antes de uma call, ao identificar um problema, ao querer explorar oportunidades.

---

### O ciclo operacional em 4 passos

```
1. VER → HOME mostra o problema
2. ENTENDER → Página do cliente mostra o contexto
3. AGIR → Fila Operacional registra e organiza a ação
4. REGISTRAR → Performance e Alertas são atualizados
```

---

### Quando o sistema está funcionando bem

Você vai saber que o sistema está funcionando quando:
- Você abre o Notion pela manhã e em 5 minutos já sabe o que vai fazer
- Um cliente liga perguntando sobre a conta e você responde sem abrir o gerenciador
- Na reunião mensal você consegue falar sobre performance, atendimento e próximas inovações com dados na tela
- Você para de abrir 12 abas e começa a agir com mais clareza

---

### Ferramenta não é estratégia

O Notion organiza. A estratégia é sua. O dashboard vai te mostrar que a Fauna Criadouro tem CPM alto — mas será você quem vai decidir se muda a segmentação, troca o criativo ou reduz o orçamento. O sistema aumenta sua velocidade de decisão. A qualidade da decisão depende do seu conhecimento técnico.

---

### Versão mínima viável do dashboard (se quiser começar pequeno)

Se o plano completo parecer grande demais para começar, implemente apenas:

1. **DB Clientes** (com propriedades básicas)
2. **DB Alertas** (com preenchimento manual)
3. **DB Tarefas** (como lista diária)
4. **HOME** (com 3 views: alertas, tarefas do dia, clientes críticos)

Isso já elimina 80% da perda de contexto e resolve o problema central: saber onde agir hoje.

---

*Documento gerado como arquitetura de referência para implementação no Notion.*
*Versão 1.0 — Estrutura completa para operação de tráfego pago com múltiplos clientes.*
