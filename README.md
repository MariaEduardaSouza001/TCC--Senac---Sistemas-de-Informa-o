[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/tKcvRIn3)
[![Open in Visual Studio Code](https://classroom.github.com/assets/open-in-vscode-2e0aaae1b6195c2367325f4f02e2d04e9abb55f0b24a779b69b11b9e10269abc.svg)](https://classroom.github.com/online_ide?assignment_repo_id=22906892&assignment_repo_type=AssignmentRepo)

# Hydra — Sistema de Gerenciamento de Produtos

TCC — Senac | Curso de Sistemas de Informação

---

## 📋 Sobre o Projeto

O **Hydra** é um sistema web desenvolvido para o gerenciamento de produtos, controle de lotes e rastreabilidade de movimentações em ambientes que exigem alto rigor operacional. O sistema integra um backend PHP com banco de dados MySQL e um frontend responsivo, publicado como serviço Docker no Render.

---

## ⚙️ Como o Projeto Funciona

O sistema é composto por três camadas principais:

| Camada | Tecnologia | Função |
|--------|-----------|--------|
| Frontend | HTML/CSS/JS | Interface do usuário |
| Backend (API) | PHP | Regras de negócio e endpoints REST |
| Banco de Dados | MySQL | Persistência de produtos, lotes e movimentações |

O frontend e a API convivem no mesmo domínio, servidos por um único container Docker configurado no Render.

---

## 🚀 Como Rodar

### Localmente

Consulte o arquivo [COMO-RODAR.md](./COMO-RODAR.md) para instruções detalhadas.

### Deploy no Render

1. No Render, selecione **New > Blueprint** e conecte este repositório.
2. Confirme o runtime **Docker**, o Dockerfile `./Dockerfile` e o contexto `.`.
3. Crie um banco MySQL externo e configure as variáveis de ambiente:

```
DB_HOST=<host do banco>
DB_USER=<usuário>
DB_PASS=<senha>
DB_PORT=3306
DB_NAME=hydra_db
```

4. Execute [Hydra.Back/schema.sql](./Hydra.Back/schema.sql) no banco antes do primeiro acesso.
5. Após o deploy, verifique a rota de saúde: `GET /api/health`

> ⚠️ Nunca inclua senhas ou tokens no código. Configure tudo pelas variáveis de ambiente do serviço no Render.

---

## 📊 Resultados Obtidos

O sistema demonstrou grande potencial nas seguintes frentes:

### ✅ Redução de Erros Operacionais
Centralização dos cadastros e validação de dados na entrada elimina duplicidades e inconsistências comuns em processos manuais.

### 📦 Redução de Perda de Produtos
O controle de lotes com rastreabilidade permite identificar produtos próximos ao vencimento e agir preventivamente, reduzindo o descarte desnecessário.

### 💰 Redução de Perda Financeira
Com maior controle sobre o estoque e movimentações, é possível evitar compras excessivas e identificar desvios com rapidez.

### 📈 Visão Gerencial
Relatórios e histórico de movimentações oferecem ao gestor uma visão clara do estado do estoque e do fluxo de produtos, apoiando a tomada de decisão.

---

## 👩‍💻 Minha Contribuição

- Atuação no levantamento de requisitos
- Definição de regras de negócio
- Apoio ao desenvolvimento front-end
- Documentação técnica
- Validação do sistema

---

## 🔭 Trabalhos Futuros

### Agente de IA para o Hydra

Como extensão natural deste projeto, foi desenvolvido um **Agente LLM** capaz de interagir com o sistema Hydra via linguagem natural, automatizando consultas, alertas e sugestões operacionais com base nas regras de negócio.

📂 Repositório do Agente: **[PROJETOLLM.HYDRA](https://github.com/BoruCode/PROJETOLLM.HYDRA)**

O agente utiliza:
- LangGraph para controle de fluxo
- BM25 RAG sobre as regras de negócio
- OpenTelemetry para observabilidade
- Avaliação automatizada com dataset golden (85% pass^k)

---

## 📁 Estrutura do Repositório

```
├── Hydra.Back/        # API PHP e schema do banco
├── Hydra.Front/       # Frontend web
├── Dockerfile         # Imagem Docker do serviço
├── render.yaml        # Configuração de deploy no Render
└── COMO-RODAR.md      # Guia de execução local
```
