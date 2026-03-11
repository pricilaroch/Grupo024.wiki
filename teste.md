# 📦 Requisitos do Sistema

Este documento apresenta as **Histórias de Usuário implementadas no projeto**, organizadas por Sprint, juntamente com seus **critérios de aceite**.

Todas as histórias listadas abaixo foram **entregues durante o desenvolvimento do sistema**.

---

# 🚀 1. Histórias de Usuário (User Stories)

## 🟢 Sprint 1 — Fundação do Projeto

### G24-1 — Ajustes Iniciais do Projeto

**Descrição**

> Como **desenvolvedor**, eu quero **realizar os ajustes iniciais do projeto**  
> para que **o ambiente de desenvolvimento esteja configurado corretamente**.

**Critérios de Aceite**

- **Cenário 1 — Estrutura do repositório**
  - Dado que o repositório foi criado  
  - Quando o desenvolvedor clonar o projeto  
  - Então devem existir as pastas **frontend**, **backend** e **documentação**

- **Cenário 2 — Documentação inicial**
  - Dado que o usuário acessa o repositório  
  - Quando abrir o arquivo `README.md`  
  - Então devem existir instruções de **instalação e execução**

---

# 🟡 Sprint 2 — Gestão de Usuários

### G24-16 — Cadastro na Plataforma

**Descrição**

> Como **usuário**, eu quero **me cadastrar na plataforma**  
> para que **possa utilizar os serviços disponíveis**.

**Critérios de Aceite**

- **Cenário 1 — Cadastro válido**
  - Dado que o usuário preenche todos os campos obrigatórios  
  - Quando clicar em **Cadastrar**  
  - Então os dados devem ser salvos no sistema

- **Cenário 2 — Validação de e-mail**
  - Dado que o e-mail já existe no banco  
  - Quando o usuário tentar cadastrar novamente  
  - Então o sistema deve impedir o cadastro

---

### G24-23 — Aprovação de Produtores

**Descrição**

> Como **administrador**, eu quero **aprovar produtores cadastrados**  
> para que **a plataforma mantenha qualidade e controle de acesso**.

**Critérios de Aceite**

- **Cenário 1 — Aprovação**
  - Dado que um produtor possui cadastro pendente  
  - Quando o administrador clicar em **Aprovar**  
  - Então o produtor deve receber permissão para usar o sistema

- **Cenário 2 — Rejeição**
  - Dado que o cadastro não atende aos requisitos  
  - Quando o administrador clicar em **Rejeitar**  
  - Então o acesso deve permanecer bloqueado

---

### G24-25 — Login e Autenticação

**Descrição**

> Como **usuário**, eu quero **realizar login na plataforma**  
> para que **possa acessar funcionalidades protegidas**.

**Critérios de Aceite**

- **Cenário 1 — Login com sucesso**
  - Dado que o usuário possui credenciais válidas  
  - Quando inserir e-mail e senha  
  - Então deve ser redirecionado para o **dashboard**

- **Cenário 2 — Sessão ativa**
  - Dado que o usuário está autenticado  
  - Quando navegar entre páginas  
  - Então a sessão deve ser mantida via **JWT**

---

# 🟠 Sprint 3 — Gestão de Pedidos

### G24-10 — Cadastro de Clientes

**Descrição**

> Como **produtor**, eu quero **cadastrar meus clientes**  
> para que **possa vincular pedidos a contatos específicos**.

**Critérios de Aceite**

- Cadastro de novos clientes com **nome e telefone**
- Listagem de clientes para seleção durante criação de pedidos

---

### G24-6 — Cadastro de Produtos

**Descrição**

> Como **produtor**, eu quero **cadastrar meus itens e preços**  
> para que **possa padronizar minhas vendas**.

**Critérios de Aceite**

- Cadastro de **nome e preço do produto**
- Edição de preços para pedidos futuros

---

### G24-7 — Registro de Pedidos

**Descrição**

> Como **produtor**, eu quero **registrar novos pedidos**  
> para que **possa organizar minhas encomendas digitalmente**.

**Critérios de Aceite**

- Pedido deve ser criado com **cliente e produtos**
- O valor total deve ser **calculado automaticamente**

---

# 🔵 Sprint 4 — Gestão de Negócio

### G24-11 — Dashboard de Encomendas

**Descrição**

> Como **produtor**, eu quero **visualizar um dashboard de encomendas**  
> para que **possa acompanhar pedidos e metas**.

**Critérios de Aceite**

- Visualização de **pedidos pendentes**
- Barra de progresso de **meta mensal**
- Diferenciação entre **valores previstos e realizados**

---

### G24-56 — Catálogo Público

**Descrição**

> Como **cliente**, eu quero **visualizar um catálogo público de produtos**  
> para que **possa conhecer os itens disponíveis sem precisar de login**.

**Critérios de Aceite**

- Exibição apenas de **produtos ativos**
- Endpoint público **sem autenticação**
- Botão **Fazer Pedido via WhatsApp**

---

### G24-8 — Gerenciamento de Status de Produção

**Descrição**

> Como **produtor**, eu quero **alterar o status das encomendas**  
> para que **possa acompanhar o andamento da produção**.

**Critérios de Aceite**

- Alterar status entre:
  - Pendente
  - Em Produção
  - Pronto
  - Entregue
- Gerar **mensagem automática para o cliente**

---

### G24-9 — Fluxo de Caixa

**Descrição**

> Como **produtor**, eu quero **registrar vendas e despesas**  
> para que **possa visualizar meu lucro real**.

**Critérios de Aceite**

- Registro manual de **vendas**
- Registro de **despesas**
- Visualização de:
  - saldo real
  - saldo projetado

---

# ⚙️ 2. Requisitos Não Funcionais

## 🔐 Segurança
- Autenticação baseada em **JWT**
- Controle de acesso por tipo de usuário

## ⚡ Desempenho
- Respostas da API devem ocorrer em **menos de 500ms**

## 📱 Usabilidade
- Interface **simples e responsiva**
- Navegação intuitiva para pequenos produtores

## 🛠️ Manutenibilidade
- Código organizado em arquitetura **frontend / backend**
- Documentação disponível no repositório

## 🌐 Disponibilidade
- Sistema acessível via web em qualquer dispositivo com internet

---