● Apresente as histórias do projeto 
● Descreva requisitos não-funcionais 
● Para cada história, informe se ela foi entregue 
<html>
<body>


ID Jira | Descrição da História | Prioridade | Requisito Funcional (RF) | Requisito Não Funcional (RNF) | Status
-- | -- | -- | -- | -- | --



G24-01 | Login e Registro de Produtores | Essencial | RF01: Autenticação de usuários | RNF02/05: Segurança de Hash e Controle de Acesso | ✅

G24-02 | Gestão de Catálogo de Produtos | Essencial | RF02: CRUD de produtos | RNF01: Interface Responsiva | ✅

G24-03 | Interface do Catálogo Digital | Essencial | RF03: Visualização de Catálogo | RNF01: Usabilidade Mobile-First | ✅

G24-04 | Registro e Fluxo de Encomendas | Essencial | RF04: Gestão de Pedidos | RNF03: Performance (Fastify) | ✅

G24-05 | Controle de Vendas e Despesas | Importante | RF06: Registro de finanças | RNF04: Portabilidade (SQLite) | ✅

G24-06 | Dashboard de Resultados | Importante | RF05/07: Cálculo de lucro e Gráficos | RNF03: Processamento em tempo real | ✅

G24-07 | Aprovação de Novos Usuários | Importante | RF01: Gestão de acesso Admin | RNF05: Segurança de permissões | ✅

G24-08 | Implementação de Testes | Importante | N/A (Técnico) | RNF03: Confiabilidade do Código | ✅

G24-09 | Migrações e Banco de Dados | Essencial | N/A (Infra) | RNF04: Persistência de Dados | ✅

<!--EndFragment-->
</body>
</html>

**Detalhamento por História (Subtarefas Técnicas)**

**G24-01: Autenticação**
Subtarefas:

* Criação do AuthService e AuthController.

* Implementação de bcrypt para hash de senhas.

* Desenvolvimento das telas login.html e register.html.

**G24-04: Gestão de Pedidos**
Subtarefas:

* Modelagem da tabela orders e order_items no banco.

* Desenvolvimento do OrderService para cálculo de totais.

* Criação da tela de gerenciamento de pedidos (orders.html).

**G24-06: Analytics**
Subtarefas:

* Cálculo de balanço financeiro no AnalyticsService.

* Integração com o frontend via dashboard.js.

* Exibição de cards com indicadores de lucro e faturamento.