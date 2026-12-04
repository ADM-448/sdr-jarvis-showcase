# SDR JARVIS — Sales AI & Omnichannel CRM (Architecture Showcase)

> **Showcase de Arquitetura:** Este repositório documenta a arquitetura de eventos, filas e agentes de IA do **SDR JARVIS**. O código-fonte proprietário é mantido em repositório privado.

## Problema Resolvido

Operações comerciais B2B perdem velocidade e taxa de conversão quando prospecção outbound, enriquecimento de dados de empresas, atendimento via WhatsApp, e-mail e telefonia VoIP operam em ferramentas isoladas e sem qualificação inteligente em tempo real.

O **SDR JARVIS** unifica esses canais em um **CRM Multi-tenant em Laravel 11 + Vue 3**, orquestrado por **Laravel Horizon** e **Webhooks**, onde agentes de IA qualificam leads, quebram objeções e conduzem até o agendamento de reuniões.

---

## Arquitetura (Webhooks, Horizon & Agentes de IA)

```mermaid
flowchart TD
    WA[WhatsApp Webhooks Multi-Instância] --> WH[Webhook Controllers]
    GM[Gmail OAuth 2.0] --> WH
    SIP[VoIP / Asterisk AMI] --> WH

    WH -->|Dispatch| HZ[Laravel Horizon / Redis Queues]
    HZ --> AI[AiAgentController & Services/Ai]
    HZ --> ENR[EnrichmentService - CNPJ / Domínio]
    HZ --> CAD[CadenceController - Réguas Outbound]

    AI & ENR & CAD --> TEN[Models + Trait BelongsToTenant]
    TEN --> DB[(MySQL Multi-Tenant)]

    DB --> UI[Vue 3 + Inertia.js: Kanban, JarvisCopilotChat & WebphoneWidget]
```

### Separação de Responsabilidades
- **Multi-tenancy:** Isolamento estrito de leads, instâncias e configurações via trait `BelongsToTenant`.
- **Processamento Orientado a Eventos:** Ingestão de webhooks do WhatsApp e disparos de cadência processados de forma assíncrona via **Laravel Horizon**.
- **Hub Omnichannel:** `WhatsappClientService`, `GmailOAuthController` e `Voip/AsteriskAmiService` integrados ao mesmo funil Kanban.

---

## Stack Utilizada

- **Back-end:** PHP 8+, Laravel 11, Laravel Horizon, Redis Queues, Webhooks, Asterisk AMI (VoIP)
- **Front-end:** Vue 3, Inertia.js, Tailwind CSS, Webphone embutido
- **Inteligência Artificial:** Agentes LLM com gestão de contexto e prompts estruturados (`Services/Ai/`)
- **Banco de Dados & Integrações:** MySQL, WhatsApp Multi-Instância, Gmail OAuth 2.0, APIs de enriquecimento B2B

---

## Funcionalidades-Chave

- **Agente Autônomo de Qualificação (IA):** Atendimento contextual, quebra de objeções e agendamento automático de reuniões.
- **CRM Kanban Multi-Tenant:** Gestão visual do funil de vendas com isolamento completo por cliente.
- **WhatsApp Multi-Instâncias + Webhooks:** Conexão via QR Code com controle de filas e envio/recebimento em tempo real.
- **Motor de Cadências & Enriquecimento B2B:** Sequências outbound automatizadas e consulta de dados cadastrais via CNPJ/domínio.
- **VoIP & E-mail Integrados:** Softphone web (`WebphoneWidget.vue`) via SIP/Asterisk e rastreamento de e-mails corporativos via Gmail OAuth.

---

## Link de Demo / Acesso

- **Status:** Plataforma corporativa privada (arquitetura e fluxos documentados neste showcase; código-fonte restrito).
- **Contato para demonstração técnica:** [linkedin.com/in/ademar-teisen](https://www.linkedin.com/in/ademar-teisen/) | ademarteisen2004@gmail.com
