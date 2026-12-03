# Manual do Desenvolvedor – Sistema de Gestão e Área do Usuário

## 1. Visão Geral da Arquitetura
O projeto está dividido em duas aplicações principais (estrutura de monorepo):
- **`user-area-back`**: API REST desenvolvida em Node.js com **NestJS 11**, ORM **Prisma**, banco de dados relacional **PostgreSQL** e autenticação via **Keycloak (OIDC/JWT)**.
- **`user-area-front`**: Aplicação de interface web em **React + Vite + TypeScript**, utilizando uma arquitetura modular por domínio (`src/modules/`) e controle de acesso baseado em papéis (*roles*).

O fluxo de dados segue uma direção única (compartilhado → módulo → app), garantindo alta coesão e isolamento entre os domínios de negócio.

---

## 2. Principais Módulos e Funções
- **Camada de Backend (`user-area-back/src/modules/`)**:
  - Organizado em módulos independentes contendo controladores, serviços de regra de negócio e integração com o Prisma Client.
  - Validação rigorosa de payloads de entrada utilizando **Zod**.
  - Testes unitários de alta velocidade integrados com **Vitest**.
- **Camada de Frontend (`user-area-front/src/modules/`)**:
  - Cada módulo agrupa sua própria página, hooks de estado (sobre `useAsync`), serviços de requisição HTTP (`fetchApi`) e tipagens.
  - Controle de acesso em dois níveis: rotas restritas por *roles* no nível de navegação e componentes condicionais `<Can>` para ações específicas na interface.

---

## 3. Configuração e Execução do Ambiente

### Pré-requisitos
- **Node.js** (versão 22 LTS recomendada para o backend e 24.x para o frontend).
- **Docker e Docker Compose** (para subir o banco de dados PostgreSQL e o Keycloak localmente).

### Passo a Passo para Subir o Backend
1. Entre na pasta do backend executando: `cd user-area-back`
2. Instale as dependências: `npm install`
3. Suba os serviços de infraestrutura (PostgreSQL e Keycloak) via Docker: `docker compose up -d`
4. Gere o Prisma Client e execute as migrações no banco: `npm run prisma:generate` e depois `npm run migration:run`
5. Inicie a API em modo de desenvolvimento: `npm run dev`

### Passo a Passo para Subir o Frontend
1. Entre na pasta do frontend executando: `cd user-area-front`
2. Copie o arquivo de configuração de ambiente: `cp .env.example .env`
3. Instale as dependências: `npm install`
4. Inicie a aplicação: `npm run dev`

---

## 4. Testes Automatizados
Para rodar a suíte de testes unitários (configurada com **Vitest**) e garantir a integridade do código durante as refatorações:
- No backend (`user-area-back`), execute: `npm test`
- No frontend (`user-area-front`), execute: `npm test`

---

---

## 5. CI/CD e Deploy Automatizado

O projeto utiliza GitHub Actions para integração contínua (CI) e um deploy automatizado (CD), com um script Bash executado remotamente em um servidor Linux.

### 5.1. Script do Deploy

O script é responsável por atualizar o repositório Git e sincronizar os arquivos do back-end e front-end com seus respectivos diretórios no servidor, utilizando `rsync`.

Para reutilizá-lo em outro projeto, ajuste as seguintes configurações:

- **REPO_DIR:** diretório temporário utilizado para clonar e/ou atualizar o repositório.
- **REPO_URL:** URL do repositório GitHub.
- **BACK_DIR:** diretório do backend.
- **FRONT_DIR:** diretório do frontend.

O script preserva os arquivos `.env` e `.env.production` existentes no servidor, além de ignorar as pastas `node_modules` e `dist` durante a sincronização.

### 5.2. GitHub Actions (CI/CD)

O workflow se encontra em `.github/workflows/deploy.yml` e automatiza o processo de testes e publicação.

Seu funcionamento é dividido em duas etapas:

1. **CI (Integração Contínua):** instala as dependências e executa os testes automatizados com Vitest no backend e no frontend. Caso algum teste falhe, o CD não roda.
2. **CD (Deploy Contínuo):** após a aprovação dos testes, conecta-se ao servidor via SSH e executa o script de deploy remotamente.

O processo é acionado automaticamente quando alterações são enviadas para a branch `main`.

### 5.3. Configuração em um Novo Repositório

Para utilizar o fluxo em outro projeto:

1. Copie o script de deploy e o workflow `.github/workflows/deploy.yml`.
2. Atualize a URL do repositório e os diretórios de destino no script.
3. Instale o script no servidor Linux e configure sua permissão de execução com `chmod 755 <script>`.
4. Configure os *Secrets* necessários no GitHub para a conexão SSH, utilizando os nomes esperados pelo workflow.
5. Ajuste os comandos de instalação e testes no workflow conforme os `package.json` das aplicações.

Após a configuração, basta enviar alterações para a branch `main`. O GitHub Actions executará os testes do Vitest e, caso sejam aprovados, iniciará o deploy.

**Observação:** a instalação de dependências e a build das aplicações devem ser realizadas conforme a configuração de inicialização de cada servidor. O script de deploy apenas sincroniza os arquivos, não executando essas etapas.
