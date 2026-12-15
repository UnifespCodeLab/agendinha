# 🏥 Agendinha

<p align="center">
  <img src="https://raw.githubusercontent.com/UnifespCodeLab/agendinha-web/main/public/images/agendinha_logo.png" alt="Logo Agendinha" width="220" />
</p>

<p align="center">
  <strong>Aplicativo web progressivo (PWA) para organização, acompanhamento e gestão de consultas, terapias e atendimentos.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Frontend-Nuxt%204%20%7C%20Vue%203-00DC82?style=flat-square&logo=nuxt.js&logoColor=white" alt="Nuxt 4" />
  <img src="https://img.shields.io/badge/Backend-Django%20REST-092E20?style=flat-square&logo=django&logoColor=white" alt="Django" />
  <img src="https://img.shields.io/badge/Database-PostgreSQL%2015-336791?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Vers%C3%A3o-pre--release--v1.0-blue?style=flat-square" alt="Versão pre-release-v1.0" />
  <img src="https://img.shields.io/badge/Organiza%C3%A7%C3%A3o-Unifesp%20CodeLab-blue?style=flat-square" alt="Unifesp CodeLab" />
</p>

---

## 💡 Sobre o Projeto

O **Agendinha** é uma iniciativa extensionista de código aberto desenvolvida pelo **[Unifesp CodeLab](https://www.codelab-unifesp.org/)** (ICT-Unifesp — São José dos Campos/SP) em parceria com a **APARTE**.

Na rotina de uma associação com múltiplos atendimentos e terapias (como Fisioterapia, Hidroterapia e acompanhamento social), o controle manual por fichas e agendas por setor dificulta a comunicação e o acompanhamento dos horários. O **Agendinha** foi criado para centralizar essas informações em um calendário digital acessível pelo celular ou computador, trazendo mais tranquilidade para quem é atendido e mais agilidade para quem gerencia a instituição:

- **Centralização:** Reúne consultas, terapias, locais e orientações em uma interface limpa e acessível via PWA.
- **Prevenção de Faltas:** Envia lembretes automáticos antes das sessões via WhatsApp e notificações push no dispositivo, além de avisar em caso de alterações na agenda.
- **Integração:** Permite exportar e sincronizar agendamentos diretamente com o **Google Calendar**.
- **Agilidade Operacional:** Oferece um painel administrativo para recepção e assistência social registrarem cadastros, encaminhamentos e remarcações em poucos cliques.

---

## 👥 Perfis de Uso e Jornadas

O sistema foi desenhado a partir do mapeamento de três perfis principais envolvidos na rotina de atendimentos:

| Perfil | Papel na Rotina | Principais Necessidades Atendidas |
|---|---|---|
| **Pessoas Atendidas / Responsáveis** (`USER`) | Passam pelo atendimento inicial e realizam terapias e consultas periódicas. | Consultar dias, horários, orientações e encaminhamentos no celular; receber lembretes automáticos; sincronizar com o Google Calendar. |
| **Assistência Social / Secretaria** (`ADMIN`) | Acolhem quem chega, coletam informações, realizam cadastros e encaminhamentos. | Cadastrar usuários/responsáveis, registrar, remarcar ou cancelar agendamentos com rapidez e padronização. |
| **Profissionais de Saúde Especializados** | Conduzem os atendimentos especializados após o encaminhamento inicial. | Visualizar com clareza a agenda diária e semanal de atendimentos e acompanhar os encaminhamentos recebidos. |

### Fluxos Principais
- **Novo usuário:** Cadastro → Atendimento inicial (assistência social identifica necessidades) → Encaminhamento e agendamento do atendimento adequado.
- **Usuário já cadastrado:** Identificação e validação de presença → Atendimento especializado → Novo agendamento/reagendamento quando necessário.

---

## ✨ Principais Funcionalidades

- 📅 **Agenda Digital de Terapias e Atendimentos:** Visualização por dia, semana e mês, com destaque visual por cores para cada tipo de atividade, detalhes de local, profissional e orientações.
- 🔔 **Lembretes e Notificações Multicanal:**
  - Envio automático de lembretes na véspera via **WhatsApp (WuzAPI)** com rotinas agendadas (`cron`).
  - Notificações push no navegador/dispositivo (**Web Push / VAPID**) via service worker do PWA.
  - Central de notificações e alertas de alteração de agenda dentro do aplicativo.
- 📆 **Sincronização com Google Calendar:** Exportação de agendamentos para a agenda pessoal do usuário.
- 🔐 **Autenticação, Perfis e LGPD:**
  - Login tradicional (e-mail e senha) e login social via **Google OAuth2**.
  - Confirmação de cadastro, recuperação de senha e upload de foto de perfil.
  - Controle de acesso por perfil (`USER` e `ADMIN`) e cuidados alinhados à **LGPD** para proteção de dados pessoais e sensíveis de saúde.
- 🖥️ **Painel Administrativo:** Gestão centralizada de usuários, responsáveis, agendamentos e comunicados.
- 📞 **Guia Rápido de Contatos:** Acesso rápido a telefones e contatos institucionais importantes.
- 📱 **Progressive Web App (PWA):** Instalável na tela inicial de dispositivos móveis (Android e iOS) e desktop.

---

## 🏗️ Estrutura do Repositório

Este repositório atua como o **meta-repositório** do projeto Agendinha, integrando o front-end e o back-end por meio de **Git Submodules** configurados na branch `main`:

```text
agendinha/
├── back/          # Submódulo: agendinha-backend-simple (API Django REST)
├── front/         # Submódulo: agendinha-web (Aplicação Nuxt 4 / PWA)
├── .gitmodules    # Configuração dos submódulos (apontando para main)
└── README.md
```

| Módulo | Repositório | Stack Principal | Descrição |
|---|---|---|---|
| **Front-end** | [`agendinha-web`](https://github.com/UnifespCodeLab/agendinha-web) | Nuxt 4, Vue 3, Vuetify 3, Pinia, Vite PWA, TypeScript | Interface mobile-first instalável (PWA) e painel administrativo. |
| **Back-end** | [`agendinha-backend-simple`](https://github.com/UnifespCodeLab/agendinha-backend-simple) | Python 3.10+ (Docker 3.12), Django REST Framework, PostgreSQL 15, Docker | API RESTful com JWT, Google OAuth2, WhatsApp (WuzAPI), Web Push e Swagger/OpenAPI. |

---

## 🛠️ Tecnologias Utilizadas

### Front-end (`front/`)
- **Nuxt 4** & **Vue 3**
- **Vuetify 3** & **MDI Icons** (`@mdi/font`)
- **Pinia** (gerenciamento de estado)
- **`@vite-pwa/nuxt`** (suporte a PWA e service workers)
- **V-Calendar** & **Schedule-X** (visualização de calendários)
- **Google Auth / Google Calendar** & **Vitest / Playwright**

### Back-end (`back/`)
- **Python 3.10+** & **Django REST Framework**
- **PostgreSQL 15**
- **JWT (JSON Web Tokens)** & **BCrypt**
- **WuzAPI** (integração com WhatsApp para lembretes automáticos)
- **Web Push (`pywebpush` / VAPID)**
- **Docker & Docker Compose** (serviços `postgres`, `api` e `cron`)
- **drf-spectacular** (documentação Swagger / OpenAPI 3)

---

## 🚀 Como Executar o Projeto

### Pré-requisitos
- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/) **20.x ou superior** e `npm`
- [Docker](https://www.docker.com/) & Docker Compose *(recomendado para o back-end)* **ou** [Python 3.10+](https://www.python.org/) + [PostgreSQL 14+](https://www.postgresql.org/)

### 1. Clonar o Repositório com Submódulos

```bash
git clone --recurse-submodules https://github.com/UnifespCodeLab/agendinha.git
cd agendinha
```

Se já tiver clonado sem `--recurse-submodules`, inicialize e atualize os submódulos com:

```bash
git submodule update --init --recursive
```

Para atualizar os submódulos para o último commit da `main` remota:

```bash
git submodule update --remote
```

### 2. Configurar e Executar o Back-end (`back/`)

```bash
cd back
cp .env.example .env
```

#### Opção A: Via Docker Compose (Recomendado)

```bash
docker-compose up -d --build
docker-compose exec api python manage.py migrate
```

#### Opção B: Localmente (sem Docker)

```bash
# Crie e ative o ambiente virtual
python -m venv venv
source venv/bin/activate     # Linux/Mac
.\venv\Scripts\activate      # Windows

# Instale as dependências e rode as migrações
pip install -r requirements.txt
cd agendinha
python manage.py migrate
python manage.py runserver 0.0.0.0:8000
```

- **Base URL da API:** `http://localhost:8000/agendinha/api/`
- **Documentação Swagger:** `http://localhost:8000/api/docs/`
- **Documentação ReDoc:** `http://localhost:8000/api/redoc/`

### 3. Configurar e Executar o Front-end (`front/`)

Em outro terminal, acesse a pasta `front`:

```bash
cd front
cp .env.example .env
```

Configure no `.env` a URL da API (e, se aplicável, `NUXT_GOOGLE_CLIENT_ID` e chaves VAPID):

```env
NUXT_PUBLIC_API_BASE=http://localhost:8000/agendinha/api/
```

Instale as dependências e inicie o servidor de desenvolvimento:

```bash
npm install
npm run dev
```

A aplicação estará disponível em `http://localhost:3000`.

---

## 📖 Documentação, Protótipo e Materiais

- **Wiki Técnica:** [Wiki do Agendinha no GitHub](https://github.com/UnifespCodeLab/agendinha/wiki)
- **Protótipo no Figma:** [Design do Agendinha no Figma](https://www.figma.com/design/YcsePD84W6dDpqlqEI1Uij/Prot%C3%B3tipos?node-id=0-1&p=f&t=aCiNfIbbh89TsGnt-0)
- **Project Handbook (Canva):** [project handbook - Agendinha - codelab unifesp](https://www.canva.com/d/j65Scpl-857GVSb)
- **Apresentação do Projeto (Canva):** [project showcase - agendinha](https://www.canva.com/d/8cAD9n0H8lMvdW5)

---

## 👥 Créditos e Organização

Projeto desenvolvido no **[CodeLab-Unifesp](https://www.codelab-unifesp.org/)** (Instituto de Ciência e Tecnologia — UNIFESP, São José dos Campos - SP) em parceria com a **APARTE**.

- **Coordenação e Projeto:** Profª Denise Stringhini / Guilherme Samuel dos Santos
- **Instagram:** [@codelab.unifesp](https://www.instagram.com/codelab.unifesp/)
