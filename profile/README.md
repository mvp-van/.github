# VanFácil

O **VanFácil** é uma plataforma para **contratação e gestão de serviços de transporte (vans/rotas)**, com uma jornada digital completa: **cadastro → contratação → pagamento → assinatura eletrônica → ativação e gestão**.

---

## Visão do Produto

O VanFácil centraliza a experiência do cliente e a operação interna em um fluxo único e rastreável, automatizando etapas críticas como **pagamento** e **formalização contratual** por meio de integrações.

### Objetivos
- Reduzir atrito na contratação (self-service Web/Mobile)
- Garantir rastreabilidade ponta a ponta (status e auditoria)
- Automatizar conciliação de pagamentos e assinatura de documentos
- Suportar operação/backoffice com visão operacional e atendimento

### Público-alvo
- **Clientes finais** via **Web** e **Mobile**
- **Operação/Admin (Backoffice)** via **Web**

### Capacidades (alto nível)
- Autenticação e perfis de usuários
- Criação e acompanhamento de pedidos/contratações
- Pagamentos online via **Pagar.me**
- Assinatura digital de documentos via **ClickSign**
- Painel administrativo (backoffice)
- Auditoria de eventos e mudanças de estado

---

## Arquitetura (alto nível)

A arquitetura segue um modelo **API-centric**, onde Web e Mobile consomem uma **API** responsável por regras de negócio e orquestração. Integrações externas (pagamentos e assinatura) notificam a API de forma **assíncrona via Webhooks**. A persistência principal é feita em **MongoDB**.

### Componentes
- **Web**: Portal do cliente e/ou backoffice  
- **Mobile**: Aplicativo do cliente  
- **API**: Núcleo de negócio e integrações  
- **MongoDB**: Persistência (usuários, pedidos, contratos, status, logs)  
- **Pagar.me**: Pagamentos (criaç��o de cobranças/transações)  
- **ClickSign**: Assinatura eletrônica (documentos e evidências)  
- **Webhooks**: Recebimento de eventos externos (pagamento/assinatura)  

### Diagrama

```mermaid
flowchart LR
  W[Web] -->|HTTPS| API[API]
  M[Mobile] -->|HTTPS| API

  API -->|CRUD/Queries| DB[(MongoDB)]

  API -->|Criar cobrança / transação| PAY[Pagar.me]
  PAY -->|Webhook: status pagamento| API

  API -->|Criar documento / coletar assinatura| SIGN[ClickSign]
  SIGN -->|Webhook: status assinatura| API
```

---

## Fluxos principais

### 1) Contratação e Pagamento
1. Web/Mobile cria uma contratação/pedido via **API**
2. A API persiste os dados no **MongoDB**
3. A API cria a cobrança/transação na **Pagar.me**
4. A **Pagar.me** envia atualizações de status via **Webhook**
5. A API atualiza o status do pedido no **MongoDB** e aciona a próxima etapa

### 2) Assinatura Digital
1. Conforme a regra (ex.: após pagamento aprovado), a API cria um documento no **ClickSign**
2. O **ClickSign** envia eventos via **Webhook** (assinado/recusado/expirado)
3. A API atualiza o status e armazena evidências/metadata no **MongoDB**

---

## Boas práticas (recomendadas)

### Webhooks
- Validar autenticação/assinatura do provedor (secret/token)
- Implementar **idempotência** (reprocessar o mesmo evento sem duplicar efeitos)
- Registrar logs e trilha de auditoria para suporte e compliance

### Integrações externas
- Isolar integrações em uma camada de *adapters/clients*
