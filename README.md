<p align="center">
  <img src="docs/images/logo.png" alt="MedGesto Logo" width="200">
</p>

<h1 align="center">MedGesto</h1>

<p align="center">
  <strong>Sistema de Gestão para Clínicas e Consultórios</strong><br>
  Plataforma SaaS multi-tenant completa para gestão clínica, financeira e operacional.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Laravel-12-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" alt="Laravel 12">
  <img src="https://img.shields.io/badge/Filament-4-FBBF24?style=for-the-badge&logo=data:image/svg+xml;base64,..." alt="Filament 4">
  <img src="https://img.shields.io/badge/PHP-8.2+-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP 8.2+">
  <img src="https://img.shields.io/badge/PostgreSQL-13+-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4">
  <img src="https://img.shields.io/badge/Livewire-3-FB70A9?style=for-the-badge&logo=livewire&logoColor=white" alt="Livewire 3">
</p>

<p align="center">
  <a href="#funcionalidades">Funcionalidades</a> &bull;
  <a href="#screenshots">Screenshots</a> &bull;
  <a href="#modulos">Modulos</a> &bull;
  <a href="#stack-tecnologica">Stack</a> &bull;
  <a href="#arquitetura">Arquitetura</a> &bull;
  <a href="#api">API</a> &bull;
  <a href="#planos">Planos</a>
</p>

---

## Sobre o Projeto

O **MedGesto** e uma plataforma SaaS multi-tenant desenvolvida para clinicas, consultorios e empresas da area da saude. Cada clinica opera em seu proprio ambiente isolado, com dados, usuarios, permissoes e configuracoes independentes.

O sistema oferece desde o agendamento de consultas e prontuario eletronico ate gestao financeira completa, controle de estoque, CRM, PDV e muito mais.

---

## Screenshots

<p align="center">
  <img src="docs/images/screenshot-dashboard.png" alt="Dashboard" width="800">
  <br><em>Dashboard com metricas e indicadores em tempo real</em>
</p>

<p align="center">
  <img src="docs/images/screenshot-agenda.png" alt="Agenda" width="800">
  <br><em>Agenda medica com visualizacao por dia, semana e mes</em>
</p>

<p align="center">
  <img src="docs/images/screenshot-prontuario.png" alt="Prontuario" width="800">
  <br><em>Prontuario eletronico do paciente</em>
</p>

<p align="center">
  <img src="docs/images/screenshot-financeiro.png" alt="Financeiro" width="800">
  <br><em>Gestao financeira com contas a pagar e receber</em>
</p>

---

## Funcionalidades

### Clinico
- Cadastro e gestao de pacientes
- Agendamento de consultas com check-in
- Prontuario eletronico com anotacoes clinicas e anexos
- Catalogo de procedimentos com kits e checklists
- Faturamento medico (convenios e particular)
- Relatorios clinicos, financeiros e de estoque

### Financeiro
- Contas a pagar e a receber
- Fluxo de caixa e projecoes
- Conciliacao bancaria
- DRE e analise por categoria
- Contratos e recorrencias
- Documentos fiscais e NF-e

### Estoque
- Produtos, categorias e armazens
- Movimentacoes de entrada e saida
- Pedidos de compra e venda
- Controle de saldo por armazenamento
- Auditoria de suprimentos clinicos

### CRM
- Pipeline de vendas com Kanban
- Gestao de contatos, deals e atividades
- Webhooks e integracoes
- Calendario e relatorios

### PDV (Ponto de Venda)
- Abertura e fechamento de caixa
- Registro de vendas
- Suprimento e sangria
- Leitura X e relatorios diarios

### Suporte / Help Desk
- Tickets com departamentos
- Base de conhecimento
- Atribuicao e SLA

### Projetos
- Gestao de projetos com Kanban
- Sprints e board de tarefas

### CMS
- Paginas, posts, categorias, tags
- Menus, banners, depoimentos, FAQ
- Portfolio e biblioteca de midia

---

## Modulos

O MedGesto possui uma arquitetura modular. Cada plano libera acesso a modulos especificos:

| Modulo | Descricao |
|--------|-----------|
| **Clientes** | Cadastro de clientes, pacientes e entidades |
| **CRM** | Pipeline, contatos, deals e atividades |
| **Estoque** | Produtos, categorias, armazens e movimentacoes |
| **Financeiro** | Contas, transacoes, fluxo de caixa e relatorios |
| **PDV** | Ponto de venda com controle de caixa |
| **Suporte** | Help desk, tickets e base de conhecimento |
| **Projetos** | Gestao de projetos com Kanban e sprints |
| **Contratos** | Gestao de contratos e recorrencias |
| **Clinica - Pacientes** | Cadastro e gestao de pacientes |
| **Clinica - Agenda** | Agendamento de consultas e check-in |
| **Clinica - Procedimentos** | Catalogo, execucao e kits de procedimentos |
| **Clinica - Prontuario** | Prontuario eletronico e anotacoes clinicas |
| **Clinica - Estoque** | Auditoria de suprimentos clinicos |
| **Clinica - Faturamento** | Convenios, particular e cobrancas |
| **Clinica - Relatorios** | Relatorios financeiros, clinicos e de estoque |
| **CMS** | Sistema de gerenciamento de conteudo |
| **Configuracoes** | Configuracoes do sistema e auditoria |

---

## Stack Tecnologica

### Backend

| Tecnologia | Versao | Uso |
|------------|--------|-----|
| **PHP** | 8.2+ | Linguagem principal |
| **Laravel** | 12 | Framework backend |
| **Filament** | 4 | Paineis admin e backoffice |
| **Livewire** | 3 | Componentes reativos |
| **Laravel Sanctum** | 4 | Autenticacao API (tokens Bearer) |
| **Laravel Horizon** | 5 | Gerenciamento de filas |
| **PostgreSQL** | 13+ | Banco de dados principal |
| **Redis** | - | Cache e filas |

### Frontend

| Tecnologia | Versao | Uso |
|------------|--------|-----|
| **Tailwind CSS** | 4 | Framework CSS |
| **Alpine.js** | 3 | Interatividade frontend |
| **Vite** | 7 | Build e bundling |
| **FullCalendar** | 6 | Componente de agenda |
| **Chart.js** | 4 | Graficos e dashboards |

### Testes & Qualidade

| Tecnologia | Versao | Uso |
|------------|--------|-----|
| **Pest** | 4 | Framework de testes |
| **Laravel Dusk** | 8 | Testes de browser |
| **Laravel Pint** | 1 | Code style / formatting |

---

## Arquitetura

```
                    ┌──────────────────────────────────┐
                    │         Load Balancer / Nginx     │
                    └──────────┬───────────────────────┘
                               │
            ┌──────────────────┼──────────────────┐
            │                  │                  │
     ┌──────▼──────┐   ┌──────▼──────┐   ┌──────▼──────┐
     │  /admin     │   │ /backoffice │   │  /api/v1    │
     │  (Sistema)  │   │  (Clinica)  │   │  (REST API) │
     │  Guard: web │   │  Guard: own │   │  Sanctum    │
     └──────┬──────┘   └──────┬──────┘   └──────┬──────┘
            │                 │                  │
            └────────────┬────┘──────────────────┘
                         │
              ┌──────────▼──────────┐
              │   Multi-Tenant Core │
              │   (ManagerTenant)   │
              └──────────┬──────────┘
                         │
         ┌───────────────┼───────────────┐
         │               │               │
    ┌────▼────┐    ┌─────▼─────┐   ┌─────▼─────┐
    │ Postgres │    │   Redis   │   │  Storage  │
    │ (Dados)  │    │  (Cache)  │   │ (Arquivos)│
    └─────────┘    └───────────┘   └───────────┘
```

### Multi-Tenant

- Cada clinica/empresa opera em ambiente isolado
- Dados filtrados automaticamente por tenant via `TenantScope`
- Dominio customizado por tenant
- Tema e logo personalizaveis
- Storage isolado: `tenants/{uuid}/`

### ACL (Controle de Acesso)

```
Tenant (Clinica)
  └── Plano (Trial, Controle, Profissional, Empresarial)
       └── Modulos habilitados
            └── Perfis de acesso
                 └── Permissoes granulares

Permissoes do usuario = Permissoes do Plano ∩ Permissoes do Cargo
```

### Padrao Repository + Service

```
Controller / Filament Resource
        │
   Service Layer (logica de negocio)
        │
   Repository (acesso a dados)
        │
   Eloquent Model
```

---

## API

API REST completa com versionamento (`/api/v1/`) e autenticacao via **Laravel Sanctum** (Bearer Token).

### Endpoints Principais

| Grupo | Endpoints | Descricao |
|-------|-----------|-----------|
| **Auth** | `/auth/login`, `/auth/register`, `/auth/me` | Autenticacao e perfil |
| **Pacientes** | `/clinic/patients` | CRUD de pacientes |
| **Agenda** | `/clinic/appointments` | Agendamento de consultas |
| **Prontuario** | `/clinic/medical-records` | Prontuario eletronico |
| **Financeiro** | `/financial/*` | Contas, transacoes, relatorios |
| **Estoque** | `/stock/*` | Produtos, movimentacoes, pedidos |
| **CRM** | `/crm/*` | Contatos, deals, pipeline |
| **PDV** | `/pdv/*` | Caixa, vendas, relatorios |
| **Suporte** | `/support/*` | Tickets, base de conhecimento |

### Exemplo de Uso

```bash
# Login
curl -X POST https://api.medgesto.com.br/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "usuario@clinica.com", "password": "senha"}'

# Listar pacientes
curl https://api.medgesto.com.br/api/v1/clinic/patients \
  -H "Authorization: Bearer {token}" \
  -H "Accept: application/json"
```

---

## Planos

| Plano | Preco Mensal | Modulos | Destaque |
|-------|-------------|---------|----------|
| **Teste Gratis** | R$ 0 (14 dias) | Todos | Avaliacao completa |
| **Controle** | R$ 39,90 | Financeiro | Gestao financeira |
| **Profissional** | R$ 89,97 | Financeiro + Projetos | Mais vendido |
| **Empresarial** | R$ 329,90 | Todos | Completo |

---

## Requisitos

- PHP >= 8.2
- PostgreSQL >= 13
- Redis
- Node.js >= 18
- Composer >= 2

---

## Contato

- **Empresa:** Sistelia
- **Email:** contato@sistelia.com.br
- **Website:** [sistelia.com.br](https://sistelia.com.br)

---

<p align="center">
  Desenvolvido com ❤️ por <strong>Sistelia</strong>
</p>
