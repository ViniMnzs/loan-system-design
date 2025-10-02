# 🏦 Fintech Payments & Loans — Arquitetura & Design

Este repositório contém a proposta arquitetural para uma plataforma de **cadastro de usuários, análise de crédito, solicitação/liberação de empréstimos e orquestração de pagamentos**.  

---

## 📌 Objetivo
Construir uma solução robusta que suporte:
- Cadastro e autenticação de usuários (mobile app).
- Upload e validação documental.
- Análise de crédito orquestrada (integração com fontes externas).
- Solicitação, aprovação e liberação de empréstimos.
- Recebimento e emissão de pagamentos orquestrados pelo servidor (automático + auditável).
- Resiliência, observabilidade e operações (reprocessos, DLQ).

---

## 🏗️ Visão Geral da Arquitetura (conforme `architecture.drawio` - recomenda-se abrir o arquivo no site draw.io com tema escuro ou extensão do draw.io no VsCode)

A solução é organizada em **camadas públicas/privadas** e usa padrões serverless / microservices + filas/event-bus para orquestração:

**Principais componentes inseridos no diagrama**
- **APP (Mobile)** — cliente iOS/Android.
- **Proxy / BFF** — Backend-for-Frontend que trata adaptações/aggregations para o app.
- **Auth**:
  - **Cognito** (ou equivalente) para autenticação.
  - **Secrets Manager** para chaves (ex.: JWT private key).
  - JWT para sessão/autenticação.
- **Storage & Files**:
  - **S3** para upload de documentos (CNH, comprovantes).
- **Bancos / Persistência**:
  - **RDS (MySQL)** — dados relacionais (usuários, contratos, instruções).
  - **DynamoDB** — dados de formulário para evitar perdas do lado do cliente ao fechar o app.
  - **MongoDB** — armazenamento de documentos semi-estruturados / logs ou histórico.
- **Mensageria / Fila**:
  - **SQS** para enfileirar tarefas assíncronas.
  - **SNS** para notificações (push, alertas).
- **Orquestração**:
  - **AWS Step Functions** (workflow de análise de crédito).
  - Step Functions chama tasks (validação documento, consulta Receita, Open Finance etc.) com retry/catch.
- **Integrações externas**:
  - **BACEN API**, **Serasa**, **Serpro**, **Open Finance**, e PSPs/Payment Brokers.
- **Payment Broker / Payment Flow**:
  - Serviço/Adapter que envia ordens a PSPs, recebe callbacks, salva pagamento e atualiza saldo do usuário.
- **Operações & Reprocessamento**:
  - Lógica de `try/catch`, salvar logs para retry, `trigger to retry step functions`.
  - Job diário de reprocessamento para análises que falharam.
- **Observability**:
  - Ferramenta de Trace/APM (` não consta no desenho, mas orquestraria uma ferramenta de APM + logs de aplicação diretamente na imagem/config das aplicações (Dynatrace, Datadog ou Elastic `)
  - Logs de histórico (`save logs and history of orders`).
  - Notificações para app (`notify app user`).
  - Estados: `initial`, `pending`, `finished`, `err` — com atualizações de status e retrys.

> Arquivo fonte do diagrama: `architecture.drawio`

---

## 🔄 Fluxos principais (mapeados no diagrama)

### 1) Fluxo de Login / Criação de Conta
- APP → Proxy / BFF → Auth (Cognito).
- Após criação: salvar perfil em **RDS**, armazenar documentos em **S3** e emitir **JWT**.
- Estado inicial: `savestatus: initial`.

### 2) Análise de Crédito (orquestrada)
- **Start** → Step Functions workflow:
  - Steps típicos extraídos do diagrama: `validate cnpj`, checar `documents` (S3), `open finance`.
  - Cada step usa retrys (retry/backoff) e `Catch` para enviar a análise para `Revisão Manual` ou salvar logs para reprocesso.
  - Estados intermediários registrados em **DynamoDB** / **RDS**: `pending`, `finished`, `err`.
  - Em caso de erro persistente: `save log to retry` → `trigger to retry step functions` ou job de reprocessamento diário (`Roda 1x por dia reprocessando todas as análises que foram int...`).

### 3) Solicitação de Empréstimo
- APP envia `payload` de solicitação → Loan Service (verifica `check if credit analysis allow to get loan`).
- Se `true` → prossegue para formalização e *emissão* (payout) do valor; se `false` → retorna `negado` / `exception`.
- A decisão depende do resultado do workflow Step Functions.

### 4) Recebimento e Orquestração de Pagamentos (fluxo detalhado no diagrama)
- **Emissão (payout)**:
  - `send payment order` → `payment broker` → `queue` → `execute payment`.
  - Após execução: `save payment` → `save logs and history of orders` → `notify app user` → `payment finished`.
  - Atualização do saldo/conta interna: `update user balance` / `update operation`.
  - Em falhas: política de retry / DLQ / revisão manual.
- **Recebimento (cobranças / callbacks)**:
  - PSP → POST webhook para endpoint (validação HMAC/assinatura) → `save payment` / `update operation` → notificações e reconciliação posterior.
- O diagrama mostra consumidores assíncronos (`consumer`) e uso de filas/queues para garantir processamento confiável.

---

## 🧭 Estados e tratamento de erro (visível no diagrama)
- Fluxo de tratamento:
  - `try / catch` → `save log to retry` → `trigger to retry step functions` (ou consumer reprocessa).
  - Reprocessamento agendado (`Roda 1x por dia...`) para recuperar análises que deram erro temporário.

---

## ✅ Observações finais / Próximos passos
- O diagrama prioriza **orquestração (Step Functions)**, **filas (SQS)** e **persistência híbrida** (RDS + DynamoDB + MongoDB).  

---

## Autor
Diagrama original e proposta: **Vinicius Menezes** (arquivo: `architecture.drawio`).