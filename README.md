[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/tKcvRIn3)
[![Open in Visual Studio Code](https://classroom.github.com/assets/open-in-vscode-2e0aaae1b6195c2367325f4f02e2d04e9abb55f0b24a779b69b11b9e10269abc.svg)](https://classroom.github.com/online_ide?assignment_repo_id=22906892&assignment_repo_type=AssignmentRepo)

# Sistema Hydra — PDV Web para Controle de Estoque e Vendas

**TCC — Bacharelado em Sistemas de Informação | Centro Universitário Senac — São Paulo, 2026**

Alef Kaique Santos Almeida de Araujo · Felipe Claudiano Synthes · Maria Eduarda Leonardo de Souza

Orientador: Prof. José Martinele Alves Silva

---

## 📋 Sobre o Projeto

O **Sistema Hydra** é uma aplicação Web de **ponto de venda (PDV)** voltada ao controle de estoque e ao registro de vendas em **micro e pequenos mercados de bairro**. O projeto partiu da constatação de que muitos desses comerciantes ainda controlam produtos e vendas em cadernos, planilhas ou sistemas inadequados, gerando erros operacionais, perdas por falta ou excesso de mercadorias e dificuldade na tomada de decisões.

O objetivo foi reduzir esses erros por meio da **informatização da frente de caixa e do controle de estoque**, fornecendo dados confiáveis para apoiar a gestão do negócio.

---

## ⚙️ Como o Sistema Funciona

O sistema é composto por três camadas:

| Camada | Tecnologia | Função |
|--------|-----------|--------|
| Frontend | HTML / CSS / JavaScript | Interface acessível via navegador Web |
| Backend (API REST) | PHP (organizado em camadas) | Regras de negócio e endpoints |
| Banco de Dados | MySQL | Persistência de produtos, lotes, vendas e usuários |

O frontend e a API são servidos no mesmo domínio por um único container **Docker**, publicado no **Render**.

### Funcionalidades principais

- 🛒 **Frente de caixa** — registro de vendas com cálculo de troco e venda por peso (balança)
- 📦 **Controle de estoque** — cadastro de produtos com lote e validade, baixa automática a cada venda
- 🔔 **Alertas automáticos** — aviso de estoque mínimo e de produtos próximos ao vencimento
- 🏷️ **Promoções** — criação e aplicação de descontos
- ❌ **Cancelamento de vendas** — mediante autorização de usuário com permissão
- 📊 **Painel gerencial** — relatórios de estoque e histórico de movimentações
- 👥 **Controle de acesso** — perfis de cargos e permissões (Dono, Gerente, Operador de Caixa)
- 🔒 **Segurança** — senhas armazenadas de forma irreversível e verificação em duas etapas (2FA)
- 🏪 **Gestão de filiais** — cadastro e configuração de múltiplas lojas

---

## 🚀 Como Rodar

### Localmente

Consulte o arquivo [COMO-RODAR.md](./COMO-RODAR.md) para instruções detalhadas.

### Deploy no Render

1. No Render, selecione **New > Blueprint** e conecte este repositório.
2. Confirme o runtime **Docker**, o Dockerfile `./Dockerfile` e o contexto `.`.
   Não configure `yarn start` — o projeto não é uma aplicação Node.
3. Crie um banco MySQL externo e configure as variáveis de ambiente no serviço:

```
DB_HOST=<host do banco>
DB_USER=<usuário>
DB_PASS=<senha>
DB_PORT=3306
DB_NAME=hydra_db
```

4. Execute [Hydra.Back/schema.sql](./Hydra.Back/schema.sql) no banco antes do primeiro acesso.
5. Após o deploy, verifique a rota de saúde: `GET /api/health`

> ⚠️ Nunca inclua senhas ou tokens no código. Configure tudo pelas variáveis de ambiente do Render.

---

## 📊 Resultados Obtidos

### ✅ Testes Automatizados

Todos os **27 casos de teste** funcionais foram aprovados, cobrindo os principais fluxos do sistema (cadastro, caixa, estoque, permissões e alertas).

### 📋 Avaliação com Usuários

Foi aplicado um questionário via Microsoft Forms a usuários que utilizaram a aplicação. Resultado:

- **Nota média geral de satisfação: 9,77 / 10**
- Boa aceitação em todas as dimensões avaliadas (usabilidade, funcionalidades, desempenho e segurança)

### 💡 Potencial do Sistema

| Benefício | Descrição |
|-----------|-----------|
| ✅ Redução de erros operacionais | Centralização e validação dos dados eliminam inconsistências de registros manuais |
| 📦 Redução de perda de produtos | Alertas de validade permitem agir preventivamente antes do vencimento |
| 💰 Redução de perda financeira | Controle preciso de estoque evita compras excessivas e identifica desvios |
| 📈 Visão gerencial | Relatórios e histórico de movimentações apoiam a tomada de decisão do gestor |

---

## 👩‍💻 Minha Contribuição

- Atuação no levantamento de requisitos
- Definição de regras de negócio
- Desenvolvimento da arquitetura do sistema
- Apoio ao desenvolvimento front-end
- Documentação técnica
- Validação do sistema

---

## 📁 Estrutura do Repositório

```
├── Hydra.Back/        # API PHP e schema do banco de dados
├── Hydra.Front/       # Frontend web
├── Dockerfile         # Imagem Docker do serviço
├── render.yaml        # Configuração de deploy no Render
└── COMO-RODAR.md      # Guia de execução local
```

---

## 🔭 Trabalhos Futuros

Itens propostos como extensões do sistema para versões futuras:

- 💳 **Módulo financeiro e contábil** — controle de fluxo de caixa e relatórios contábeis
- 🧾 **Módulo fiscal** — emissão de NF-e / NFC-e e obrigações tributárias
- 👤 **Gestão de clientes** — cadastro e histórico de compras por cliente
- 📷 **Leitura de código de barras** — integração com leitores e balanças eletrônicas
- 🤖 **Agente de Inteligência Artificial** — agente LLM para consulta em linguagem natural, alertas inteligentes e análise do negócio

📂 Protótipo do Agente de IA: **[PROJETOLLM.HYDRA](https://github.com/BoruCode/PROJETOLLM.HYDRA)**
