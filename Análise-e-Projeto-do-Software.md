# Análise e Projeto do Software


## 1. Projeto Arquitetural

### 1.1 Descrição da Arquitetura

O sistema foi projetado seguindo o padrão de **Arquitetura em Camadas** (*Layered Architecture*), com uma separação clara entre responsabilidades organizadas em quatro camadas principais:

| Camada | Responsabilidade | Exemplos |
|---|---|---|
| **Apresentação (Frontend)** | Interface com o usuário, via páginas HTML estáticas servidas pelo próprio servidor. | `public/dashboard.html`, `public/js/orders.js` |
| **Roteamento e Entrada (Routes + Controllers)** | Recepção de requisições HTTP, validação de esquemas (Zod) e delegação para a camada de negócio. | `OrderController.ts`, `order.schema.ts` |
| **Lógica de Negócio (Services)** | Orquestração de regras de negócio, validações semânticas e cálculos financeiros. | `OrderService.ts`, `CatalogService.ts` |
| **Acesso a Dados (Repositories)** | Comunicação direta com o banco de dados SQLite por meio de queries SQL parametrizadas. | `OrderRepository.ts`, `ProductRepository.ts` |

O **Frontend** consiste em páginas HTML estáticas, folhas de estilo CSS e scripts JavaScript (`public/js/`), servidos pelo plugin `@fastify/static`. Toda interação com dados ocorre via chamadas `fetch` à API REST. Não há *Server-Side Rendering*; o backend atua exclusivamente como API.

O **Backend** é construído sobre o framework **Fastify** (Node.js + TypeScript), com plugins oficiais para servir arquivos estáticos (`@fastify/static`), autenticação JWT (`@fastify/jwt`) e CORS (`@fastify/cors`). A entrada de dados é validada na camada de rotas por meio de esquemas **Zod**, enquanto erros são centralizados por um `ErrorHandler` global que trata `ZodError`, `AppError` e erros inesperados.

O **banco de dados** é o **SQLite**, acessado pela biblioteca `sqlite`/`sqlite3`, com migrações SQL versionadas no diretório `src/database/migrations/`.

### 1.2 Diagrama de Arquitetura de Alto Nível

O diagrama a seguir representa a visão macro do sistema, evidenciando as quatro camadas horizontais e o fluxo unidirecional de dependências — do Frontend (camada de apresentação) até o SQLite (camada de persistência). As cores distinguem visualmente cada camada: azul para apresentação, laranja para roteamento e controle, verde para lógica de negócio, rosa para acesso a dados e roxo para o banco. Nenhuma seta aponta "para cima", reforçando a regra arquitetural de que camadas superiores dependem das inferiores, mas nunca o contrário.

```mermaid
graph TD
    subgraph Frontend
        A[Navegador — HTML/CSS/JS Estático]
    end

    subgraph Backend Fastify
        B[Rotas / Middlewares]
        C[Controllers]
        D[Services]
        E[Repositories]
    end

    F[(SQLite)]

    A -->|HTTP / fetch API| B
    B -->|Validação Zod + JWT| C
    C -->|Delega lógica| D
    D -->|Consulta / Persiste| E
    E -->|SQL parametrizado| F

    style A fill:#e3f2fd,stroke:#1565c0,color:#000000
    style B fill:#fff3e0,stroke:#e65100,color:#000000
    style C fill:#fff3e0,stroke:#e65100,color:#000000
    style D fill:#e8f5e9,stroke:#2e7d32,color:#000000
    style E fill:#fce4ec,stroke:#c62828,color:#000000
    style F fill:#f3e5f5,stroke:#6a1b9a,color:#000000
```

**Fluxo típico de uma requisição:**

1. O navegador emite uma requisição HTTP (ex.: `POST /orders`).
2. O Fastify roteia para o *Controller* correspondente, após validar o JWT e o corpo da requisição com Zod.
3. O *Controller* invoca o *Service*, que executa as regras de negócio (validação de propriedade, snapshot de preços, cálculos financeiros).
4. O *Service* delega a persistência ao *Repository*, que executa queries SQL parametrizadas no SQLite.
5. A resposta percorre o caminho inverso até o navegador.

---

## 2. Projeto de Componentes

### 2.1 Descrição Técnica dos Módulos

O sistema está organizado em **oito módulos lógicos** que refletem os subdomínios funcionais da aplicação. Cada módulo possui seu próprio tripé Controller → Service → Repository, respeitando a Arquitetura em Camadas descrita na seção anterior. As interfaces de contrato (`IOrderRepository`, `ISaleService`, etc.) são definidas na camada de **Models**, garantindo que os módulos se comuniquem por abstrações e não por implementações concretas — uma aplicação direta do Princípio de Inversão de Dependências (DIP) que será aprofundado na Seção 3.

| # | Módulo | Classes Envolvidas | Função Única |
|---|---|---|---|
| 1 | **Autenticação** | `AuthController`, `UserService` | Autenticação de usuários via CPF + senha (bcrypt), emissão de tokens JWT e geração automática de slug na primeira autenticação. |
| 2 | **Gestão de Usuários** | `UserController`, `AdminController`, `UserService`, `UserRepository` | Registro de artesãos (status "pendente"), aprovação/reprovação pelo administrador, edição de perfil e configuração de meta de faturamento. |
| 3 | **Gestão de Produtos** | `ProductController`, `ProductService`, `ProductRepository` | CRUD completo de produtos com atributos financeiros (`preco_venda`, `preco_custo`), categorização, controle de estoque e flag ativo/inativo. Utiliza `IProductRepository` para baixo acoplamento. |
| 4 | **Gestão de Clientes** | `ClientController`, `ClientService`, `ClientRepository` | CRUD de clientes vinculados ao artesão por `user_id`. Valida formato de telefone na camada de Service. |
| 5 | **Gestão de Encomendas** | `OrderController`, `OrderService`, `OrderRepository` | Módulo central. Criação de encomendas com snapshot de preços, cálculos de subtotal/desconto/lucro, controle de status e integração automática com o módulo de Vendas ao confirmar pagamento. Depende de `IProductRepository` e `IClientRepository` para validação cruzada. |
| 6 | **Vendas (Livro-Caixa)** | `SaleController`, `SaleService`, `SaleRepository` | Registro de vendas manuais e automáticas (via `createFromOrder`). Cada venda registra valor total, lucro e forma de pagamento. Depende de `IOrderRepository` e `IClientRepository`. |
| 7 | **Despesas** | `ExpenseController`, `ExpenseService`, `ExpenseRepository` | Registro de despesas com categorias, datas de emissão/vencimento, transição de status (pendente → pago) e relatório mensal agregado por categoria. |
| 8 | **Analytics (Inteligência Financeira)** | `AnalyticsController`, `AnalyticsService` | Camada transversal que consome `ISaleRepository` e `IExpenseRepository` para gerar extrato unificado de movimentações, balanço financeiro (saldo real e projetado) e motor de metas mensal. Não possui Repository próprio. |

Adicionalmente, o **módulo de Catálogo Público** (`CatalogController`, `CatalogService`) constitui a única API sem autenticação do sistema, expondo a vitrine digital de cada artesão via slug. Ele consome `UserRepository` e `IProductRepository`, mas filtra os dados retornados para excluir informações sensíveis como `preco_custo`.

### 2.2 Diagrama de Pacotes — Organização em Camadas

O Diagrama de Pacotes a seguir ilustra a organização física e lógica dos artefatos do diretório `src/`, evidenciando como as camadas se aninham e respeitam a **regra de dependência unidirecional**: cada camada depende apenas da(s) camada(s) imediatamente inferior(es), nunca da(s) superior(es). As setas representam a direção do acoplamento.

```mermaid
graph LR

subgraph SRC["src"]

    subgraph ROUTES["routes"]
        R1[orderRoutes]
        R2[saleRoutes]
        R3[productRoutes]
        R4[clientRoutes]
        R5[authRoutes]
        R6[catalogRoutes]
        R7[expenseRoutes]
        R8[analyticsRoutes]
        R9[userRoutes]
        R10[adminRoutes]
    end

    subgraph CONTROLLERS["controllers"]
        C1[OrderController]
        C2[SaleController]
        C3[ProductController]
        C4[ClientController]
        C5[AuthController]
        C6[CatalogController]
        C7[ExpenseController]
        C8[AnalyticsController]
        C9[UserController]
        C10[AdminController]
    end

    subgraph SERVICES["services"]
        S1[OrderService]
        S2[SaleService]
        S3[ProductService]
        S4[ClientService]
        S5[UserService]
        S6[CatalogService]
        S7[ExpenseService]
        S8[AnalyticsService]
    end

    subgraph REPOSITORIES["repositories"]
        RE1[OrderRepository]
        RE2[SaleRepository]
        RE3[ProductRepository]
        RE4[ClientRepository]
        RE5[UserRepository]
        RE6[ExpenseRepository]
    end

    subgraph MODELS["models - entidades"]
        M1["Order / OrderItem"]
        M2[Sale]
        M3["Product / CatalogProduct"]
        M4[Client]
        M5["User / PublicUser"]
        M6["Expense / ExpenseSummary"]
        M7["Analytics / Movement / Balance / Goal"]
    end

    subgraph SCHEMAS["schemas - validação Zod"]
        Z1[order.schema]
        Z2[sale.schema]
        Z3[product.schema]
        Z4[client.schema]
        Z5[user.schema]
        Z6[expense.schema]
        Z7[catalog.schema]
    end

end

DB[(SQLite)]

%% ROUTES -> CONTROLLERS
R1 --> C1
R2 --> C2
R3 --> C3
R4 --> C4
R5 --> C5
R6 --> C6
R7 --> C7
R8 --> C8
R9 --> C9
R10 --> C10

%% CONTROLLERS -> SERVICES
C1 --> S1
C2 --> S2
C3 --> S3
C4 --> S4
C5 --> S5
C6 --> S6
C7 --> S7
C8 --> S8
C9 --> S5
C10 --> S5

%% SERVICES -> REPOSITORIES
S1 --> RE1
S1 --> RE3
S1 --> RE4
S2 --> RE2
S2 --> RE1
S2 --> RE4
S3 --> RE3
S4 --> RE4
S5 --> RE5
S6 --> RE5
S6 --> RE3
S7 --> RE6
S8 --> RE2
S8 --> RE6

%% DATABASE
RE1 --> DB
RE2 --> DB
RE3 --> DB
RE4 --> DB
RE5 --> DB
RE6 --> DB

%% CORES
classDef routes fill:#e3f2fd,stroke:#1e88e5,color:#000
classDef controllers fill:#fff3e0,stroke:#ef6c00,color:#000
classDef services fill:#e8f5e9,stroke:#2e7d32,color:#000
classDef repos fill:#fce4ec,stroke:#c62828,color:#000
classDef models fill:#fffde7,stroke:#f9a825,color:#000
classDef schemas fill:#ede7f6,stroke:#5e35b1,color:#000
classDef database fill:#f3e5f5,stroke:#6a1b9a,color:#000

class R1,R2,R3,R4,R5,R6,R7,R8,R9,R10 routes
class C1,C2,C3,C4,C5,C6,C7,C8,C9,C10 controllers
class S1,S2,S3,S4,S5,S6,S7,S8 services
class RE1,RE2,RE3,RE4,RE5,RE6 repos
class M1,M2,M3,M4,M5,M6,M7 models
class Z1,Z2,Z3,Z4,Z5,Z6,Z7 schemas
class DB database
```

Nota-se que nenhum Repository referencia um Service e nenhum Controller contém SQL. Além disso, três Controllers distintos (`AuthController`, `UserController`, `AdminController`) compartilham o mesmo Service (`UserService`), demonstrando reuso da lógica de negócio sem duplicação de código.

### 2.3 Diagrama de Componentes Global — Módulos Funcionais

O diagrama a seguir agrupa as classes em **módulos lógicos funcionais** conforme a taxonomia da Seção 2.1, ilustrando como cada módulo se conecta aos demais e ao banco de dados. A distinção visual entre a API pública (sem autenticação) e a API autenticada (JWT) é preservada:

```mermaid
graph LR
    subgraph "Módulo de Identidade"
        AUTH[AuthController]
        USR[UserController]
        ADM[AdminController]
        US[UserService]
        UR[UserRepository]
    end

    subgraph "Módulo de Vendas e Encomendas"
        ORD[OrderController]
        SAL[SaleController]
        CLI_C[ClientController]
        OS[OrderService]
        SS[SaleService]
        CS[ClientService]
        OR_R[OrderRepository]
        SR[SaleRepository]
        CR[ClientRepository]
    end

    subgraph "Módulo de Produtos"
        PRD[ProductController]
        PS[ProductService]
        PR[ProductRepository]
    end

    subgraph "Módulo de Inteligência Financeira"
        EXP[ExpenseController]
        ANA[AnalyticsController]
        ES[ExpenseService]
        AS[AnalyticsService]
        ER[ExpenseRepository]
    end

    subgraph "Módulo de Vitrine Pública (sem auth)"
        CAT[CatalogController]
        CATS[CatalogService]
    end

    DB[(SQLite)]

    AUTH --> US
    USR --> US
    ADM --> US
    US --> UR

    ORD --> OS
    SAL --> SS
    CLI_C --> CS
    OS --> OR_R
    OS --> PR
    OS --> CR
    OS -.->|injeção tardia| SS
    SS --> SR
    SS --> OR_R
    SS --> CR
    CS --> CR

    PRD --> PS
    PS --> PR

    EXP --> ES
    ANA --> AS
    ES --> ER
    AS --> SR
    AS --> ER

    CAT --> CATS
    CATS --> UR
    CATS --> PR

    UR --> DB
    OR_R --> DB
    SR --> DB
    CR --> DB
    PR --> DB
    ER --> DB

%% estilos
classDef controller fill:#81d4fa,stroke:#01579b,color:#000
classDef service fill:#a5d6a7,stroke:#1b5e20,color:#000
classDef repository fill:#ce93d8,stroke:#4a148c,color:#000
classDef database fill:#ffe082,stroke:#e65100,color:#000

class AUTH,USR,ADM,ORD,SAL,CLI_C,PRD,EXP,ANA,CAT controller
class US,OS,SS,CS,PS,ES,AS,CATS service
class UR,OR_R,SR,CR,PR,ER repository
class DB database
```

A análise do diagrama revela três características arquiteturais notáveis:

1. **Módulo de Vendas e Encomendas como núcleo gravitacional**: Este módulo concentra o maior *fan-out* (acoplamento eferente) do sistema — `OrderService` depende de três repositórios (`OrderRepository`, `ProductRepository`, `ClientRepository`) e recebe uma injeção tardia de `SaleService`. Essa centralidade é coerente com o domínio: a encomenda é a entidade agregadora que conecta clientes, produtos e fluxo financeiro.
2. **Módulo de Inteligência Financeira como consumidor transversal**: O `AnalyticsService` cruza fronteiras de módulos ao consumir `SaleRepository` (do módulo de Vendas) e `ExpenseRepository` (do módulo Financeiro), sem possuir repositório próprio. Essa decisão de projeto reflete o papel analítico do módulo — ele **lê** dados de outros domínios, mas nunca **escreve** neles.
3. **Catálogo Público como módulo isolado**: Destacado em verde, o módulo de Vitrine opera sem autenticação JWT e possui dependência mínima (apenas `UserRepository` e `ProductRepository`), evidenciando seu baixo acoplamento com o restante do sistema.

### 2.4 Diagrama de Classes Integral (UML Completo)

O diagrama a seguir constitui a visão mais detalhada do sistema, representando **todas** as interfaces de contrato, classes concretas, seus principais métodos e as relações de dependência mapeadas a partir do código-fonte real. Conforme a abordagem de *UML as Sketch* (Fowler, 2003) adotada na disciplina, campos com semântica puramente técnica (timestamps `created_at`/`updated_at`) e métodos triviais de leitura foram omitidos em favor da clareza, preservando os métodos que expressam **regras de negócio** ou **decisões de design** relevantes.

O diagrama organiza-se em sete grupos semânticos, lidos de cima para baixo: (1) **Entidades do domínio** — interfaces que representam os dados persistidos; (2) **Interfaces de repositório** — contratos de acesso a dados; (3) **Interfaces de serviço** — contratos de lógica de negócio; (4) **Repositórios concretos** — implementações SQLite; (5) **Serviços concretos** — implementações de regras; (6) **Controllers** — adaptadores HTTP; e (7) **Relações** — implementação (`..|>`), dependência via construtor (`-->`), injeção tardia (`..>`) e composição entre entidades.

A relação `OrderService ..> ISaleService : setSaleService` (tracejada) destaca a **injeção tardia** que resolve a dependência circular entre os módulos de Encomendas e Vendas, detalhada na Seção 3.2.

```mermaid
classDiagram
    %% ════════════════════════════════════════
    %% MODELS / ENTIDADES
    %% ════════════════════════════════════════

    class User {
        +number id
        +string nome
        +string cpf
        +string cnpj
        +string nome_fantasia
        +string categoria_producao
        +string email
        +string telefone
        +string endereco
        +string senha
        +string status
        +string role
        +string slug
        +number meta_faturamento
        +constructor(data: UserData)
        +toPublicJSON() PublicUser
    }

    class ClientData {
        <<interface>>
        +number id
        +number user_id
        +string nome
        +string telefone
        +string email
        +string endereco
    }

    class ProductData {
        <<interface>>
        +number id
        +number user_id
        +string nome
        +number preco_venda
        +number preco_custo
        +string categoria
        +boolean ativo
    }

    class CatalogProduct {
        <<interface>>
        +number id
        +string nome
        +number preco_venda
        +string imagem_url
        +string categoria
    }

    class OrderData {
        <<interface>>
        +number id
        +number user_id
        +number client_id
        +string status
        +string forma_pagamento
        +string status_pagamento
        +string tipo_entrega
        +number taxa_entrega
        +string data_entrega
        +number valor_subtotal
        +number desconto
        +number valor_total
        +number valor_lucro_total
        +OrderItemData[] items
    }

    class OrderItemData {
        <<interface>>
        +number order_id
        +number product_id
        +number quantidade
        +number preco_venda_unitario
        +number preco_custo_unitario
    }

    class SaleData {
        <<interface>>
        +number id
        +number user_id
        +number client_id
        +number order_id
        +number valor_total
        +number valor_lucro
        +string forma_pagamento
    }



    %% ════════════════════════════════════════
    %% INTERFACES DE REPOSITÓRIO
    %% ════════════════════════════════════════

    class IProductRepository {
        <<interface>>
        +create(product, user_id) ProductData
        +findById(id) ProductData
        +findByUserId(user_id) ProductData[]
        +findAll() PublicProduct[]
        +findActiveByUserId(user_id) CatalogProduct[]
        +update(id, product) ProductData
        +delete(id) boolean
    }

    class IClientRepository {
        <<interface>>
        +create(client, user_id) ClientData
        +findById(id) ClientData
        +findByUserId(user_id) ClientData[]
        +update(id, client) ClientData
        +delete(id) boolean
    }

    class IOrderRepository {
        <<interface>>
        +create(order, items) OrderData
        +findById(id) OrderData
        +findByUserId(user_id) OrderData[]
        +findByUserIdAndStatus(user_id, status) OrderData[]
        +update(id, order) OrderData
        +replaceItems(orderId, items) void
        +updateStatus(id, status) OrderData
        +updatePaymentStatus(id, status) OrderData
        +delete(id) boolean
        +findItemsByOrderId(order_id) OrderItemData[]
    }

    class ISaleRepository {
        <<interface>>
        +create(sale) SaleData
        +findById(id) SaleData
        +findByUserId(user_id) SaleData[]
        +findByOrderId(order_id) SaleData
        +update(id, data) SaleData
        +delete(id) boolean
        +getFollowUpAvg(user_id) avg_days, count
        +getTotalRevenue(user_id) number
        +getSummary(user_id) count, total, profit
    }

    class IExpenseRepository {
        <<interface>>
        +create(expense) ExpenseData
        +findById(id) ExpenseData
        +findByUserId(user_id) ExpenseData[]
        +findByStatus(user_id, status) ExpenseData[]
        +findByDueDateRange(user_id, from, to) ExpenseData[]
        +update(id, data) ExpenseData
        +updateStatus(id, status) ExpenseData
        +delete(id) boolean
        +getMonthlySummary(user_id) ExpenseSummary[]
    }

    %% ════════════════════════════════════════
    %% INTERFACES DE SERVICE
    %% ════════════════════════════════════════

    class IOrderService {
        <<interface>>
        +createOrder(dto, user_id) OrderData
        +getOrderById(id, user_id) OrderData
        +getOrdersByUserId(user_id) OrderData[]
        +updateOrder(id, dto, user_id) OrderData
        +updateOrderStatus(id, status, user_id) OrderData
        +updatePaymentStatus(id, status, user_id) OrderData
        +deleteOrder(id, user_id) boolean
    }

    class ISaleService {
        <<interface>>
        +createSale(dto, user_id) SaleData
        +createFromOrder(orderId, user_id) SaleData
        +getSalesByUserId(user_id) SaleData[]
        +updateSale(id, dto, user_id) SaleData
        +deleteSale(id, user_id) boolean
        +getFollowUpAvg(user_id) avg_days, count
        +getTotalRevenue(user_id) number
        +getSalesSummary(user_id) count, total, profit, average
    }

    class IExpenseService {
        <<interface>>
        +createExpense(dto, user_id) ExpenseData
        +getExpensesByUserId(user_id) ExpenseData[]
        +payExpense(id, user_id) ExpenseData
        +updateExpense(id, dto, user_id) ExpenseData
        +deleteExpense(id, user_id) boolean
        +getMonthlySummary(user_id) ExpenseSummary[]
    }

    class IAnalyticsService {
        <<interface>>
        +getMovements(user_id) MovementEntry[]
        +getBalance(user_id) BalanceSummary
        +getGoalSummary(user_id, meta_valor) GoalSummary
    }

    class ICatalogService {
        <<interface>>
        +getCatalogBySlug(slug) PublicCatalogData
    }

    class IProductService {
        <<interface>>
        +createProduct(product, user_id) ProductData
        +getProductById(id, user_id) ProductData
        +getProductsByUserId(user_id) ProductData[]
        +getAllProducts() PublicProduct[]
        +updateProduct(id, product, user_id) ProductData
        +deleteProduct(id, user_id) boolean
    }

    class IClientService {
        <<interface>>
        +createClient(client, user_id) ClientData
        +getClientById(id, user_id) ClientData
        +getClientsByUserId(user_id) ClientData[]
        +updateClient(id, client, user_id) ClientData
        +deleteClient(id, user_id) boolean
    }

    %% ════════════════════════════════════════
    %% REPOSITORIES (implementações concretas)
    %% ════════════════════════════════════════

    class UserRepository {
        -db: Database
        +findByCpf(cpf) User
        +findBySlug(slug) User
        +findById(id) User
        +create(user) User
        +findPending() User[]
        +updateStatus(id, status, motivo) void
        +updateMeta(id, meta) void
        +updateSlug(id, slug) void
        +updateProfile(id, fields) void
        +existsBySlug(slug) boolean
        +existsBySlugExcludingUser(slug, userId) boolean
    }

    class ProductRepository {
        -db: Database
        +create(product, user_id) ProductData
        +findById(id) ProductData
        +findByUserId(user_id) ProductData[]
        +findAll() PublicProduct[]
        +findActiveByUserId(user_id) CatalogProduct[]
        +update(id, product) ProductData
        +delete(id) boolean
    }

    class ClientRepository {
        -db: Database
        +create(client, user_id) ClientData
        +findById(id) ClientData
        +findByUserId(user_id) ClientData[]
        +update(id, client) ClientData
        +delete(id) boolean
    }

    class OrderRepository {
        -db: Database
        +create(order, items) OrderData
        +findById(id) OrderData
        +findByUserId(user_id) OrderData[]
        +findByUserIdAndStatus(user_id, status) OrderData[]
        +update(id, order) OrderData
        +replaceItems(orderId, items) void
        +updateStatus(id, status) OrderData
        +updatePaymentStatus(id, status) OrderData
        +delete(id) boolean
        +findItemsByOrderId(order_id) OrderItemData[]
    }

    class SaleRepository {
        -db: Database
        +create(sale) SaleData
        +findById(id) SaleData
        +findByUserId(user_id) SaleData[]
        +findByOrderId(order_id) SaleData
        +update(id, data) SaleData
        +delete(id) boolean
        +getFollowUpAvg(user_id) avg_days, count
        +getTotalRevenue(user_id) number
        +getSummary(user_id) count, total, profit
    }

    class ExpenseRepository {
        -db: Database
        +create(expense) ExpenseData
        +findById(id) ExpenseData
        +findByUserId(user_id) ExpenseData[]
        +findByStatus(user_id, status) ExpenseData[]
        +findByDueDateRange(user_id, from, to) ExpenseData[]
        +update(id, data) ExpenseData
        +updateStatus(id, status) ExpenseData
        +delete(id) boolean
        +getMonthlySummary(user_id) ExpenseSummary[]
    }

    %% ════════════════════════════════════════
    %% SERVICES (implementações concretas)
    %% ════════════════════════════════════════

    class UserService {
        -userRepository: UserRepository
        +register(data) User
        +authenticate(cpf, senha) User
        +listPendingUsers() User[]
        +updateUserStatus(id, status, motivo) User
        +getMe(id) User
        +updateMeta(userId, dto) User
        +updateProfile(userId, dto) User
        +ensureSlug(user) User
    }

    class ProductService {
        -productRepository: IProductRepository
        +createProduct(product, user_id) ProductData
        +getProductById(id, user_id) ProductData
        +getProductsByUserId(user_id) ProductData[]
        +getAllProducts() PublicProduct[]
        +updateProduct(id, product, user_id) ProductData
        +deleteProduct(id, user_id) boolean
    }

    class ClientService {
        -clientRepository: IClientRepository
        +createClient(client, user_id) ClientData
        +getClientById(id, user_id) ClientData
        +getClientsByUserId(user_id) ClientData[]
        +updateClient(id, client, user_id) ClientData
        +deleteClient(id, user_id) boolean
    }

    class OrderService {
        -orderRepository: IOrderRepository
        -productRepository: IProductRepository
        -clientRepository: IClientRepository
        -saleService: ISaleService
        +setSaleService(saleService) void
        +createOrder(dto, user_id) OrderData
        +getOrderById(id, user_id) OrderData
        +getOrdersByUserId(user_id) OrderData[]
        +updateOrder(id, dto, user_id) OrderData
        +updateOrderStatus(id, status, user_id) OrderData
        +updatePaymentStatus(id, status, user_id) OrderData
        +deleteOrder(id, user_id) boolean
    }

    class SaleService {
        -saleRepository: ISaleRepository
        -orderRepository: IOrderRepository
        -clientRepository: IClientRepository
        +createSale(dto, user_id) SaleData
        +createFromOrder(orderId, user_id) SaleData
        +getSalesByUserId(user_id) SaleData[]
        +updateSale(id, dto, user_id) SaleData
        +deleteSale(id, user_id) boolean
        +getFollowUpAvg(user_id) avg_days, count
        +getTotalRevenue(user_id) number
        +getSalesSummary(user_id) count, total, profit, average
    }

    class ExpenseService {
        -expenseRepository: IExpenseRepository
        +createExpense(dto, user_id) ExpenseData
        +getExpensesByUserId(user_id) ExpenseData[]
        +payExpense(id, user_id) ExpenseData
        +updateExpense(id, dto, user_id) ExpenseData
        +deleteExpense(id, user_id) boolean
        +getMonthlySummary(user_id) ExpenseSummary[]
    }

    class AnalyticsService {
        -saleRepo: ISaleRepository
        -expenseRepo: IExpenseRepository
        +getMovements(user_id) MovementEntry[]
        +getBalance(user_id) BalanceSummary
        +getGoalSummary(user_id, meta_valor) GoalSummary
    }

    class CatalogService {
        -userRepository: UserRepository
        -productRepository: IProductRepository
        +getCatalogBySlug(slug) PublicCatalogData
    }

    %% ════════════════════════════════════════
    %% CONTROLLERS
    %% ════════════════════════════════════════

    class AuthController {
        -userService: UserService
        +login(request, reply) void
    }

    class UserController {
        -userService: UserService
        +register(request, reply) void
        +getMe(request, reply) void
        +updateMeta(request, reply) void
        +updateProfile(request, reply) void
    }

    class AdminController {
        -userService: UserService
        +listPending(request, reply) void
        +updateStatus(request, reply) void
    }

    class ProductController {
        -productService: IProductService
        +create(request, reply) void
        +getById(request, reply) void
        +getByUserId(request, reply) void
        +getAll(request, reply) void
        +update(request, reply) void
        +delete(request, reply) void
    }

    class ClientController {
        -clientService: IClientService
        +create(request, reply) void
        +getById(request, reply) void
        +getByUserId(request, reply) void
        +update(request, reply) void
        +delete(request, reply) void
    }

    class OrderController {
        -orderService: IOrderService
        +create(request, reply) void
        +getById(request, reply) void
        +getByUserId(request, reply) void
        +update(request, reply) void
        +updateStatus(request, reply) void
        +updatePaymentStatus(request, reply) void
        +delete(request, reply) void
    }

    class SaleController {
        -saleService: ISaleService
        +create(request, reply) void
        +getByUserId(request, reply) void
        +followUp(request, reply) void
        +total(request, reply) void
        +summary(request, reply) void
        +update(request, reply) void
        +delete(request, reply) void
    }

    class ExpenseController {
        -expenseService: IExpenseService
        +create(request, reply) void
        +getByUserId(request, reply) void
        +pay(request, reply) void
        +update(request, reply) void
        +delete(request, reply) void
        +summary(request, reply) void
    }

    class AnalyticsController {
        -analyticsService: IAnalyticsService
        +movements(request, reply) void
        +balance(request, reply) void
        +goalSummary(request, reply) void
    }

    class CatalogController {
        -catalogService: ICatalogService
        +getPublicCatalog(request, reply) void
    }

    %% ════════════════════════════════════════
    %% RELAÇÕES: Implementação de Interfaces
    %% ════════════════════════════════════════

    ProductRepository ..|> IProductRepository
    ClientRepository ..|> IClientRepository
    OrderRepository ..|> IOrderRepository
    SaleRepository ..|> ISaleRepository
    ExpenseRepository ..|> IExpenseRepository

    OrderService ..|> IOrderService
    SaleService ..|> ISaleService
    ExpenseService ..|> IExpenseService
    AnalyticsService ..|> IAnalyticsService
    ClientService ..|> IClientService
    CatalogService ..|> ICatalogService
    ProductService ..|> IProductService

    %% ════════════════════════════════════════
    %% RELAÇÕES: Dependência via Construtor
    %% ════════════════════════════════════════

    AuthController --> UserService
    UserController --> UserService
    AdminController --> UserService
    ProductController --> IProductService
    ClientController --> IClientService
    OrderController --> IOrderService
    SaleController --> ISaleService
    ExpenseController --> IExpenseService
    AnalyticsController --> IAnalyticsService
    CatalogController --> ICatalogService

    UserService --> UserRepository
    ProductService --> IProductRepository
    ClientService --> IClientRepository
    OrderService --> IOrderRepository
    OrderService --> IProductRepository
    OrderService --> IClientRepository
    SaleService --> ISaleRepository
    SaleService --> IOrderRepository
    SaleService --> IClientRepository
    ExpenseService --> IExpenseRepository
    AnalyticsService --> ISaleRepository
    AnalyticsService --> IExpenseRepository
    CatalogService --> UserRepository
    CatalogService --> IProductRepository

    %% ════════════════════════════════════════
    %% RELAÇÃO ESPECIAL: Injeção Tardia (setter)
    %% ════════════════════════════════════════

    OrderService ..> ISaleService : setSaleService — injeção tardia

    %% ════════════════════════════════════════
    %% RELAÇÕES: Entidades do Domínio
    %% ════════════════════════════════════════

    OrderData --> OrderItemData : contém 1..*
    OrderItemData --> ProductData : snapshot de preço
    OrderData --> ClientData : referencia
    SaleData --> OrderData : gerada a partir de 0..1
    SaleData --> ClientData : referencia
```

### 2.5 Diagrama de Implantação (*Deployment*)

O diagrama de implantação descreve a topologia física de execução do sistema em ambiente de produção (ou de desenvolvimento local), identificando os nós de hardware/software e os artefatos alocados em cada um:

```mermaid
graph LR

%% CLIENTE
subgraph CLIENT["Cliente - Navegador Web"]
    HTML["Arquivos Estáticos<br>HTML / CSS / JS"]
    FETCH["fetch API<br>Requisições REST"]
end

%% BACKEND
subgraph SERVER["Servidor - Node.js"]
    
    subgraph FASTIFY_CORE["Fastify HTTP Server"]
        FASTIFY["Fastify Core"]
        STATIC["@fastify/static"]
        JWT["@fastify/jwt"]
        CORS["@fastify/cors"]
    end

    subgraph APP_LAYER["Aplicação TypeScript"]
        ROUTES["Routes"]
        CTRL["Controllers"]
        SERV["Services"]
        REPO["Repositories"]
    end

end

%% DATABASE
subgraph DATA["Persistência"]
    SQLITE[("SQLite<br>database.sqlite")]
    MIG["Migrations<br>SQL versionado"]
end


%% FLUXO CLIENTE
HTML --> FETCH
FETCH -->|"HTTP REST<br>JSON + Bearer Token"| FASTIFY

%% FASTIFY PIPELINE
FASTIFY --> STATIC
FASTIFY --> JWT
FASTIFY --> CORS
FASTIFY --> ROUTES

%% APP FLOW
ROUTES --> CTRL
CTRL --> SERV
SERV --> REPO

%% DATABASE
REPO -->|"sqlite3 driver"| SQLITE
MIG -.->|"Aplica schema"| SQLITE

%% STATIC FILES
STATIC -.->|"Serve HTML"| HTML

%% ESTILOS
classDef client fill:#e3f2fd,stroke:#1565c0,color:#000
classDef server fill:#fff3e0,stroke:#ef6c00,color:#000
classDef app fill:#e8f5e9,stroke:#2e7d32,color:#000
classDef db fill:#f3e5f5,stroke:#6a1b9a,color:#000

class HTML,FETCH client
class FASTIFY,STATIC,JWT,CORS server
class ROUTES,CTRL,SERV,REPO app
class SQLITE,MIG db
```

**Descrição dos nós:**

- **Nó Cliente (Navegador Web)**: Executa os arquivos estáticos HTML, CSS e JavaScript localizados no diretório `public/`. A comunicação com o servidor é feita exclusivamente via chamadas `fetch()` à API REST, trafegando JSON e tokens JWT no header `Authorization`.
- **Nó Servidor (Node.js)**: Ambiente de execução que hospeda o processo Fastify. Os plugins `@fastify/static`, `@fastify/jwt` e `@fastify/cors` são registrados na inicialização. A aplicação TypeScript compilada (Controllers, Services, Repositories) é carregada em memória e responde às requisições HTTP.
- **Nó de Persistência (SQLite)**: O banco de dados reside em um arquivo local (`database.sqlite`), acessado diretamente pelo driver `sqlite3` via a biblioteca `sqlite`. As migrações SQL versionadas (`src/database/migrations/`) são aplicadas automaticamente na inicialização do servidor, garantindo que o schema esteja sempre atualizado.

### 2.6 Diagrama de Sequência — Fluxo Crítico: Criação de Encomenda

O diagrama de sequência a seguir detalha o fluxo completo de criação de uma encomenda (`POST /orders`), desde a requisição HTTP até a persistência transacional no banco de dados. Esse caso de uso foi selecionado por concentrar as decisões arquiteturais mais representativas do sistema: validação em múltiplas camadas (Zod na rota, regras de negócio no Service), **snapshot de preços** para integridade histórica, cálculos financeiros derivados e persistência transacional com `BEGIN`/`COMMIT`/`ROLLBACK`.

O fluxo ilustra como cada camada cumpre uma responsabilidade bem definida — o Controller não conhece SQL, o Service não conhece HTTP, e o Repository não conhece regras de negócio — materializando o Princípio da Responsabilidade Única (SRP) discutido na Seção 3.

```mermaid
sequenceDiagram
    actor Browser as Navegador
    participant Route as orderRoutes<br>(Fastify + JWT)
    participant Ctrl as OrderController
    participant Svc as OrderService
    participant ClientRepo as ClientRepository
    participant ProdRepo as ProductRepository
    participant OrderRepo as OrderRepository
    participant DB as SQLite

    Browser->>Route: POST /orders<br>{client_id, items[], desconto, ...}
    Route->>Route: Valida JWT (authentication)
    Route->>Ctrl: create(request, reply)
    Ctrl->>Ctrl: createOrderSchema.parse(body)<br>[Validação Zod]
    Ctrl->>Svc: createOrder(dto, user_id)

    Note over Svc: 1. Validação de propriedade do cliente
    Svc->>ClientRepo: findById(dto.client_id)
    ClientRepo->>DB: SELECT * FROM clients WHERE id = ?
    DB-->>ClientRepo: ClientData
    ClientRepo-->>Svc: ClientData
    Svc->>Svc: Verifica client.user_id === user_id

    Note over Svc: 2. Snapshot de preços (loop por item)
    loop Para cada item em dto.items
        Svc->>ProdRepo: findById(item.product_id)
        ProdRepo->>DB: SELECT * FROM products WHERE id = ?
        DB-->>ProdRepo: ProductData
        ProdRepo-->>Svc: ProductData
        Svc->>Svc: Verifica propriedade + status ativo
        Svc->>Svc: Captura preco_venda e preco_custo (snapshot)
        Svc->>Svc: Acumula subtotal e custoTotal
    end

    Note over Svc: 3. Cálculos financeiros
    Svc->>Svc: valorTotal = (subtotal + taxa_entrega) − desconto
    Svc->>Svc: valorLucro = (subtotal − custoTotal) − desconto

    Note over Svc: 4. Persistência transacional
    Svc->>OrderRepo: create(orderData, orderItems[])
    OrderRepo->>DB: BEGIN TRANSACTION
    OrderRepo->>DB: INSERT INTO orders (...)
    DB-->>OrderRepo: lastID (orderId)
    loop Para cada item
        OrderRepo->>DB: INSERT INTO order_items<br>(orderId, product_id, qtd, preco_venda_snap, preco_custo_snap)
    end
    OrderRepo->>DB: COMMIT
    OrderRepo->>DB: SELECT * FROM orders WHERE id = orderId
    DB-->>OrderRepo: OrderData completa
    OrderRepo-->>Svc: OrderData

    Svc-->>Ctrl: OrderData
    Ctrl-->>Browser: HTTP 201 Created + JSON(OrderData)
```

**Pontos de projeto relevantes evidenciados no fluxo:**

1. **Validação em cascata**: A entrada é validada três vezes — primeiro pelo esquema Zod (formato estrutural), depois pelo Service (propriedade do cliente e status do produto) e finalmente pelo banco de dados (constraints SQL). Essa defesa em profundidade (*defense in depth*) é uma propriedade de projeto que aumenta a robustez do sistema.
2. **Snapshot Pattern**: Os preços `preco_venda_unitario` e `preco_custo_unitario` são capturados a partir do `ProductData` corrente e persistidos na tabela `order_items`, desacoplando temporalmente a encomenda do preço de catálogo vigente. Esse padrão é aprofundado na Seção 3.3.
3. **Transação atômica**: O `OrderRepository.create()` encapsula toda a inserção (order + N items) dentro de uma transação SQL. Em caso de falha em qualquer `INSERT`, o `ROLLBACK` garante que nenhum dado parcial seja persistido — uma aplicação direta do princípio ACID no nível de repository.
4. **Separação de camadas**: O Controller não calcula preços, o Service não executa SQL, e o Repository não valida propriedade — cada participante opera estritamente em seu nível de abstração.

### 2.7 Diagramas de Estado — Ciclo de Vida da Encomenda

A entidade `Order` possui **dois eixos ortogonais de estado** que evoluem de forma independente: o **status do pedido** (ciclo de produção) e o **status de pagamento** (ciclo financeiro). Essa separação é uma decisão de projeto intencional que permite, por exemplo, que um pedido esteja "entregue" mas com pagamento "pendente", ou que um pedido "em produção" já tenha sido "pago" antecipadamente.

Os valores válidos para cada eixo foram extraídos diretamente da validação no `OrderController` (`src/controllers/OrderController.ts`) e das regras de transição no `OrderService` (`src/services/OrderService.ts`).

#### 2.7.1 Status do Pedido (Ciclo de Produção)

```mermaid
stateDiagram-v2
    [*] --> pendente : createOrder()
    pendente --> em_producao : Artesão inicia produção
    pendente --> cancelado : Artesão cancela

    em_producao --> pronto : Produção concluída
    em_producao --> cancelado : Artesão cancela

    pronto --> entregue : Produto entregue ao cliente
    pronto --> cancelado : Artesão cancela

    entregue --> [*]
    cancelado --> [*]

    note right of entregue : Estado terminal — não pode ser alterado
    note right of cancelado : Estado terminal — não pode ser alterado
```

O `OrderService.updateOrderStatus()` impõe uma **guarda de estados terminais**: pedidos com status `entregue` ou `cancelado` lançam `ValidationError('Pedido finalizado ou cancelado não pode ser alterado.')`, impedindo qualquer regressão. Essa validação no nível de Service (e não de banco) garante que a regra de negócio seja testável unitariamente e independente da tecnologia de persistência.

Os cinco estados representam o fluxo natural de uma encomenda artesanal:

| Estado | Significado | Transições permitidas |
|---|---|---|
| `pendente` | Encomenda registrada, aguardando início | → `em_producao`, → `cancelado` |
| `em_producao` | Artesão trabalhando na produção | → `pronto`, → `cancelado` |
| `pronto` | Produto finalizado, aguardando entrega | → `entregue`, → `cancelado` |
| `entregue` | Produto entregue ao cliente (terminal) | — |
| `cancelado` | Encomenda cancelada (terminal) | — |

#### 2.7.2 Status de Pagamento (Ciclo Financeiro)

```mermaid
stateDiagram-v2
    [*] --> pendente : createOrder()
    pendente --> parcial : Pagamento parcial recebido
    pendente --> pago : Pagamento total recebido

    parcial --> pago : Restante recebido

    pago --> [*]

    note right of pago : Transição para "pago"\ndispara criação automática\nde SaleData via saleService
```

O ciclo financeiro possui uma **integração reativa** com o módulo de Vendas: quando o `OrderService.updatePaymentStatus()` detecta a transição para o estado `pago`, ele invoca automaticamente `saleService.createFromOrder(orderId, user_id)`, registrando a encomenda no livro-caixa de forma transparente. Essa invocação é protegida por um bloco `try/catch` que registra o erro no console mas **não falha a operação de pagamento**, priorizando a consistência do estado primário (pagamento) sobre a consistência do efeito colateral (venda). Trata-se de uma decisão de projeto que privilegia a disponibilidade em detrimento da consistência estrita — um *trade-off* consciente documentado no código.

| Estado | Significado | Efeito colateral |
|---|---|---|
| `pendente` | Pagamento não recebido | — |
| `parcial` | Pagamento parcialmente recebido | — |
| `pago` | Pagamento total confirmado | Cria `SaleData` automaticamente via `saleService.createFromOrder()` |

---

## 3. Propriedades e Princípios de Projeto

### 3.1 Separação de Preocupações (*Separation of Concerns* — SoC)

A Separação de Preocupações, formalizada por Dijkstra (1974) como princípio fundacional da engenharia de software, estabelece que um sistema complexo deve ser decomposto em partes que tratam de aspectos distintos, minimizando a sobreposição funcional entre elas. No contexto de métricas de projeto, a SoC se manifesta como **alta coesão funcional** (*functional cohesion*) — cada módulo agrupa operações que contribuem para uma única tarefa bem delimitada — e **baixo acoplamento eferente** (*efferent coupling*, Ce) — cada módulo depende do menor número possível de módulos externos.

No sistema de encomendas, a SoC é evidenciada com particular clareza no módulo de **Catálogo Público**, que constitui a única superfície de API sem autenticação. O desafio de projeto aqui é triplo: (i) expor dados de produtos ao público, (ii) ocultar informações financeiras sensíveis como `preco_custo`, e (iii) fazer isso sem duplicar lógica de acesso a dados. A solução adotada distribui a responsabilidade de filtragem em **três camadas complementares**, cada uma operando em seu nível de abstração:

**Camada 1 — Contrato de tipo (interface TypeScript)**: A interface `CatalogProduct` define os campos que podem ser expostos publicamente. Essa restrição opera em tempo de compilação: qualquer tentativa de incluir `preco_custo` no retorno do Service gera um erro do compilador TypeScript, funcionando como uma **rede de segurança estática**.

**Interface que define os campos públicos seguros** (`src/models/Product.ts`):

```typescript
/**
 * Produto seguro para exposição pública: sem preco_custo, sem dados internos.
 */
export interface CatalogProduct {
    id: number;
    nome: string;
    descricao?: string;
    preco_venda: number;
    imagem_url?: string;
    categoria?: string;
}
```

**Camada 2 — Query SQL seletiva (Repository)**: O método `findActiveByUserId` seleciona **explicitamente** apenas os campos enumerados na interface `CatalogProduct`, adicionando o filtro `ativo = 1`. Essa projeção no nível SQL garante que, mesmo em caso de falha na tipagem TypeScript (por exemplo, via `as any`), o dado `preco_custo` jamais sai do banco de dados em direção à API pública.

**Query SQL que materializa a proteção no nível de dados** (`src/repositories/ProductRepository.ts`):

```typescript
async findActiveByUserId(user_id: number): Promise<CatalogProduct[]> {
    const rows = await this.db.all<CatalogProduct[]>(
        `SELECT id, nome, descricao, preco_venda, imagem_url, categoria
         FROM products
         WHERE user_id = ? AND ativo = 1
         ORDER BY nome ASC`,
        user_id
    );
    return rows;
}
```

**Camada 3 — Orquestração de domínio (Service)**: O `CatalogService` compõe a resposta pública unindo dados do `UserRepository` (nome fantasia, categoria, telefone) com a lista de produtos filtrada pelo `ProductRepository`. A interface `PublicCatalogData` restringe também os dados do usuário expostos, excluindo CPF, CNPJ, endereço e demais informações pessoais.

**Service que orquestra a vitrine pública** (`src/services/CatalogService.ts`):

```typescript
export class CatalogService implements ICatalogService {
  constructor(
    private readonly userRepository: UserRepository,
    private readonly productRepository: IProductRepository,
  ) {}

  async getCatalogBySlug(slug: string): Promise<PublicCatalogData> {
    const user = await this.userRepository.findBySlug(slug);
    if (!user || !user.id) {
      throw new NotFoundError(`Vitrine "${slug}" não encontrada.`);
    }
    const produtos = await this.productRepository.findActiveByUserId(user.id);
    return {
      loja: {
        nome_fantasia: user.nome_fantasia,
        categoria_producao: user.categoria_producao,
        telefone: user.telefone,
      },
      produtos,
    };
  }
}
```

Essa estratégia de **defesa em profundidade** (*defense in depth*) garante que, mesmo diante de erros de programação em uma camada, a informação sensível não vaze para a superfície pública. A coesão funcional do `CatalogService` é máxima — ele trata exclusivamente da montagem da vitrine pública — enquanto seu acoplamento eferente é mínimo (depende apenas de `UserRepository` e `IProductRepository`).

---

### 3.2 Injeção de Dependências Manual e Princípio de Inversão de Dependências (DIP)

O **Princípio de Inversão de Dependências** (*Dependency Inversion Principle*), formulado por Martin (2003), estabelece que módulos de alto nível não devem depender de módulos de baixo nível — ambos devem depender de abstrações. No sistema de encomendas, esse princípio é implementado por meio de **Injeção de Dependências Manual** (*Poor Man's DI*), onde todas as instâncias são criadas de forma explícita em um único ponto de composição (`server.ts`) e suas dependências são fornecidas via construtor.

Essa abordagem segue o padrão **Composition Root** (Seemann, 2011): toda a montagem do grafo de objetos ocorre na raiz da aplicação, o mais próximo possível do ponto de entrada. Nenhum Service ou Repository instancia suas próprias dependências internamente — eles sempre as recebem como parâmetros de construtor, tipados como **interfaces** (`IOrderRepository`, `IProductRepository`, `IClientRepository`), nunca como classes concretas. Os benefícios arquiteturais são três:

1. **Testabilidade quantificável**: Cada Service pode ser instanciado com mocks ou stubs que implementam a interface correspondente, sem nenhum framework de injeção ou reflexão. Os testes unitários presentes em `tests/services/` comprovam essa capacidade — o `OrderService.test.ts`, por exemplo, injeta repositórios simulados que retornam dados controlados, permitindo testar regras de negócio isoladamente da camada de persistência.
2. **Rastreabilidade do grafo**: A totalidade das dependências do sistema é visível em um único local (`server.ts`), permitindo que qualquer desenvolvedor compreenda o grafo completo sem navegar por decorators ou arquivos de configuração dispersos.
3. **Inversão efetiva**: Os Services dependem de interfaces declaradas na camada de Models (ex.: `IOrderRepository`), não das implementações concretas em `src/repositories/`. Isso significa que a direção do acoplamento aponta das camadas externas (repositories concretos) para as internas (interfaces abstratas), invertendo a dependência tradicional.

**Trecho de composição no** `src/server.ts`:

```typescript
// ─── Injeção de Dependências (DI manual) ───────────────
const userRepository    = new UserRepository();
const productRepository = new ProductRepository(db);
const clientRepository  = new ClientRepository(db);
const orderRepository   = new OrderRepository(db);
const saleRepository    = new SaleRepository(db);
const expenseRepository = new ExpenseRepository(db);

const userService      = new UserService(userRepository);
const productService   = new ProductService(productRepository);
const clientService    = new ClientService(clientRepository);
const orderService     = new OrderService(orderRepository, productRepository, clientRepository);
const saleService      = new SaleService(saleRepository, orderRepository, clientRepository);
const expenseService   = new ExpenseService(expenseRepository);
const analyticsService = new AnalyticsService(saleRepository, expenseRepository);

// Injeção tardia: OrderService usa SaleService para registrar vendas automaticamente
orderService.setSaleService(saleService);
```

Merece destaque o uso de **injeção tardia via setter** (`setSaleService`) para resolver a **dependência circular** entre `OrderService` e `SaleService`. A circularidade surge porque: (a) ao confirmar pagamento (`updatePaymentStatus`), o `OrderService` precisa invocar `SaleService.createFromOrder()` para registrar a venda no livro-caixa; (b) o `SaleService`, por sua vez, depende do `IOrderRepository` para buscar dados da encomenda ao criar a venda. Se ambos fossem injetados via construtor, haveria um *deadlock* de instanciação. A solução adotada — injeção obrigatória via construtor para dependências essenciais, complementada por injeção opcional via setter para dependências tardias — é um padrão reconhecido na literatura (Seemann, 2011, Cap. 6: *Circular Dependencies*) e preserva a imutabilidade do grafo principal.

---

### 3.3 Snapshot Pattern — Integridade Histórica como Requisito Não-Funcional

A **imutabilidade de registros históricos** constitui um **requisito não-funcional de confiabilidade** (ISO/IEC 25010 — *Reliability/Maturity*) particularmente crítico para o domínio de gestão de encomendas artesanais. O artesão precisa confiar que o valor registrado em uma encomenda de três meses atrás reflete fielmente o preço combinado *naquele momento*, independentemente de reajustes posteriores no catálogo. Sem essa garantia, relatórios financeiros, cálculos de lucro e auditorias perdem a confiabilidade, comprometendo a capacidade do artesão de tomar decisões de negócio baseadas em dados.

Para atender a esse requisito, o sistema implementa o **Snapshot Pattern**: no momento da criação (ou atualização) da encomenda, os preços vigentes (`preco_venda` e `preco_custo`) de **cada produto** são copiados da tabela `products` para a tabela `order_items` como colunas independentes (`preco_venda_unitario`, `preco_custo_unitario`). Essa cópia cria um **desacoplamento temporal** (*temporal decoupling*) entre o preço de catálogo (mutável) e o preço da encomenda (imutável após persistência).

**Trecho de snapshot no** `src/services/OrderService.ts`:

```typescript
async createOrder(dto: CreateOrderDTO, user_id: number): Promise<OrderData> {
    // ...
    for (const item of dto.items) {
        const product = await this.productRepository.findById(item.product_id);

        if (!product || product.user_id !== user_id) {
            throw new NotFoundError(
                `Produto com ID ${item.product_id} não encontrado ou não pertence ao usuário.`
            );
        }

        if (!product.ativo) {
            throw new ValidationError(`Produto "${product.nome}" está inativo.`);
        }

        // Snapshot de preços no momento da criação
        const precoVenda = product.preco_venda;
        const precoCusto = product.preco_custo || 0;

        subtotal += precoVenda * item.quantidade;
        custoTotal += precoCusto * item.quantidade;

        orderItems.push({
            product_id: item.product_id,
            quantidade: item.quantidade,
            preco_venda_unitario: precoVenda,     // snapshot
            preco_custo_unitario: precoCusto,      // snapshot
        });
    }
    // ...
}
```

A diferença entre o Snapshot Pattern e abordagens alternativas como *Event Sourcing* é importante: enquanto o Event Sourcing reconstrói o estado a partir de eventos imutáveis (oferecendo auditoria completa mas com complexidade elevada), o Snapshot Pattern **congela diretamente o valor no ponto de captura**, oferecendo uma solução pragmática que atende ao requisito de integridade sem introduzir a infraestrutura de replay de eventos. Para o escopo de um sistema de gestão artesanal, onde a granularidade de auditoria necessária é por-encomenda (e não por-alteração-de-preço), o Snapshot Pattern representa o equilíbrio adequado entre confiabilidade e complexidade.

Os valores `preco_venda_unitario` e `preco_custo_unitario` são persistidos na tabela `order_items` de forma independente da tabela `products`. As consequências práticas são:

- **Integridade de `valor_total`**: O cálculo `(subtotal + taxa_entrega) − desconto` reflete a realidade financeira no momento da venda, não no momento da consulta.
- **Integridade de `valor_lucro_total`**: O lucro `(subtotal − custoTotal) − desconto` é calculado com base no custo real da matéria-prima na data da encomenda.
- **Relatórios e auditoria**: Consultas futuras ao módulo de Analytics (`AnalyticsService.getBalance()`) operam sobre dados já consolidados, sem risco de distorção por atualizações retroativas.
- **Liberdade comercial**: O artesão pode reajustar preços de catálogo livremente para novas vendas sem corromper o histórico contábil de encomendas passadas.

---

### 3.4 Princípio da Responsabilidade Única (*Single Responsibility Principle* — SRP)

O **Princípio da Responsabilidade Única**, definido por Martin (2003) como "uma classe deve ter uma, e apenas uma, razão para mudar", é a propriedade de projeto mais pervasiva no sistema. Quando aplicado à Arquitetura em Camadas, o SRP se desdobra em três eixos de mudança ortogonais:

| Eixo de mudança | Camada responsável | Exemplo de alteração isolada |
|---|---|---|
| **Protocolo de comunicação** (HTTP, códigos de status, formato de resposta) | Controller | Migrar de REST para GraphQL sem alterar Services |
| **Regras de negócio** (validações, cálculos, fluxos) | Service | Adicionar nova validação de status sem alterar SQL |
| **Tecnologia de persistência** (SQL, schema, índices) | Repository | Migrar de SQLite para PostgreSQL sem alterar Services |

Essa separação é ilustrada com precisão no tripé `OrderController` → `OrderService` → `OrderRepository`:

**Controller — responsabilidade única de adaptação HTTP**. O `OrderController` extrai dados do `request`, delega ao Service e formata a resposta HTTP. Ele não conhece SQL, não calcula preços e não valida regras de negócio além do formato estrutural (Zod). (`src/controllers/OrderController.ts`):

```typescript
export class OrderController implements IOrderController {
    private orderService: IOrderService;

    constructor(orderService: IOrderService) {
        this.orderService = orderService;
    }

    async create(request: FastifyRequest, reply: FastifyReply): Promise<void> {
        const user_id = request.user.id;
        const dto: CreateOrderDTO = createOrderSchema.parse(request.body);
        const order = await this.orderService.createOrder(dto, user_id);
        reply.status(201).send(order);
    }
}
```

**Service — responsabilidade única de orquestração de regras de negócio**. O `OrderService.createOrder()` concentra validação de propriedade (`client.user_id !== user_id`), verificação de status (`product.ativo`), snapshot de preços, e cálculos financeiros (`valorTotal`, `valorLucroTotal`). Ele não sabe como os dados são persistidos (poderia ser SQLite, PostgreSQL, ou um serviço remoto) e não sabe como a requisição HTTP chegou até ele.

**Repository — responsabilidade única de persistência transacional**. O `OrderRepository.create()` encapsula a estratégia de persistência: abertura de transação, inserções SQL parametrizadas, commit/rollback, e recomposição da entidade. (`src/repositories/OrderRepository.ts`):

```typescript
async create(order: OrderData, items: OrderItemData[]): Promise<OrderData> {
    try {
        await this.db.run('BEGIN TRANSACTION');
        const result = await this.db.run(
            `INSERT INTO orders (
                user_id, client_id, status, forma_pagamento, status_pagamento,
                tipo_entrega, taxa_entrega, data_entrega, valor_subtotal,
                desconto, valor_total, valor_lucro_total, observacoes
            ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)`,
            order.user_id, order.client_id, order.status || 'pendente',
            order.forma_pagamento || null, order.status_pagamento || 'pendente',
            order.tipo_entrega || 'retirada', order.taxa_entrega || 0,
            order.data_entrega || null, order.valor_subtotal,
            order.desconto || 0, order.valor_total,
            order.valor_lucro_total || null, order.observacoes || null
        );
        const orderId = result.lastID;
        for (const item of items) {
            await this.db.run(
                `INSERT INTO order_items (order_id, product_id, quantidade,
                 preco_venda_unitario, preco_custo_unitario) VALUES (?, ?, ?, ?, ?)`,
                orderId, item.product_id, item.quantidade,
                item.preco_venda_unitario, item.preco_custo_unitario
            );
        }
        await this.db.run('COMMIT');
        return await this.findById(orderId);
    } catch (error) {
        await this.db.run('ROLLBACK');
        throw error;
    }
}
```

A consistência transacional (`BEGIN`/`COMMIT`/`ROLLBACK`) é responsabilidade exclusiva do Repository — o Service não gerencia ciclo de vida de transações. Isso reforça o SRP e garante que a estratégia de persistência seja alterável sem impactar a lógica de negócio acima.

---

### 3.5 Hierarquia de Erros e Tratamento Centralizado

O sistema implementa uma **hierarquia de erros tipados** por meio de herança de classes, seguindo o padrão *Exception Hierarchy* (Bloch, 2008). A classe base `AppError` estende `Error` nativo do JavaScript e associa um `statusCode` HTTP a cada tipo de erro, permitindo que o tratamento centralizado no `server.ts` converta exceções de domínio em respostas HTTP semânticas automaticamente.

**Hierarquia de erros** (`src/errors/AppError.ts`):

```typescript
export class AppError extends Error {
  public readonly statusCode: number;
  constructor(message: string, statusCode: number) {
    super(message);
    this.name = 'AppError';
    Object.setPrototypeOf(this, new.target.prototype);
  }
}

export class ValidationError extends AppError {
  constructor(message: string) { super(message, 400); }
}

export class UnauthorizedError extends AppError {
  constructor(message: string = 'Não autorizado.') { super(message, 401); }
}

export class NotFoundError extends AppError {
  constructor(message: string = 'Recurso não encontrado.') { super(message, 404); }
}

export class ConflictError extends AppError {
  constructor(message: string) { super(message, 409); }
}
```

Essa abordagem materializa o **Princípio do Ocultamento de Informação** (*Information Hiding*, Parnas, 1972): os Services lançam exceções de domínio (`NotFoundError`, `ValidationError`) sem conhecer o protocolo HTTP — eles expressam **o que aconteceu** (recurso não encontrado, validação falhou), não **como responder** (código 404, código 400). A tradução de exceção para resposta HTTP ocorre exclusivamente no *Error Handler* centralizado do `server.ts`, que inspeciona o tipo do erro e define o `statusCode` correspondente:

- `ZodError` → 400 (erro de validação estrutural pela camada de esquemas)
- `AppError` e subclasses → `error.statusCode` (erro de domínio com código semântico)
- `Error` genérico → 500 (erro inesperado, não expõe detalhes internos ao cliente)

Essa centralização do tratamento de erros em um único ponto evita a dispersão de lógica de conversão erro-para-HTTP por dezenas de Controllers, reduzindo a **superfície de acoplamento** (*coupling surface*) entre as camadas de domínio e transporte.

---

## Resumo dos Princípios Aplicados

| Princípio / Propriedade | Onde se manifesta | Benefício arquitetural |
|---|---|---|
| **Separação de Preocupações (SoC)** | `CatalogService` + `findActiveByUserId` — filtragem em três camadas (tipo, SQL, Service) | Segurança: `preco_custo` jamais vaza na API pública; defesa em profundidade |
| **Inversão de Dependências (DIP)** | Services dependem de interfaces (`IOrderRepository`, `IProductRepository`), não de classes concretas | Testabilidade: mocks injetáveis; Rastreabilidade: grafo visível em `server.ts` |
| **Injeção Tardia (Setter)** | `orderService.setSaleService(saleService)` resolve circularidade Order ↔ Sale | Resolução de dependência circular sem sacrificar imutabilidade do grafo principal |
| **Snapshot Pattern** | `OrderService.createOrder()` copia `preco_venda` e `preco_custo` para `order_items` | Integridade histórica: preços passados não são corrompidos por atualizações futuras |
| **Responsabilidade Única (SRP)** | Controller (HTTP) / Service (negócio) / Repository (SQL) — três eixos de mudança | Manutenibilidade: cada camada evolui independentemente |
| **Hierarquia de Erros** | `AppError` → `ValidationError`, `NotFoundError`, `UnauthorizedError`, `ConflictError` | Ocultamento de informação: Services não conhecem HTTP; tradução centralizada |
| **Composição Transacional** | `OrderRepository.create()` com `BEGIN`/`COMMIT`/`ROLLBACK` | Atomicidade: falha parcial não corrompe dados; encapsulada no Repository |
