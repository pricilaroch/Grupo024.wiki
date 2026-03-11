# Análise e Projeto do Software

**Grupo 024 — Sistema de Gestão de Encomendas**
Disciplina: Prática em Desenvolvimento de Software (PDS) — UFU

---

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

    style A fill:#e3f2fd,stroke:#1565c0
    style B fill:#fff3e0,stroke:#e65100
    style C fill:#fff3e0,stroke:#e65100
    style D fill:#e8f5e9,stroke:#2e7d32
    style E fill:#fce4ec,stroke:#c62828
    style F fill:#f3e5f5,stroke:#6a1b9a
```

**Fluxo típico de uma requisição:**

1. O navegador emite uma requisição HTTP (ex.: `POST /orders`).
2. O Fastify roteia para o *Controller* correspondente, após validar o JWT e o corpo da requisição com Zod.
3. O *Controller* invoca o *Service*, que executa as regras de negócio (validação de propriedade, snapshot de preços, cálculos financeiros).
4. O *Service* delega a persistência ao *Repository*, que executa queries SQL parametrizadas no SQLite.
5. A resposta percorre o caminho inverso até o navegador.

---

## 2. Projeto de Componentes

### 2.1 Descrição dos Módulos

O sistema está organizado em **seis módulos funcionais**, cada um com seu próprio tripé Controller → Service → Repository:

| Módulo | Descrição |
|---|---|
| **Autenticação e Usuários** | Registro de artesãos (`UserService.register`), login com bcrypt + JWT (`AuthController`), aprovação/reprovação pelo Admin (`AdminController`). |
| **Gestão de Produtos** | CRUD completo de produtos com campos financeiros (`preco_venda`, `preco_custo`), controle de estoque e status ativo/inativo. |
| **Gestão de Clientes** | CRUD de clientes vinculados ao artesão para associação em encomendas. |
| **Gestão de Encomendas** | Criação de encomendas com snapshot de preços, cálculo de subtotal/desconto/lucro, controle de status e integração automática com o livro-caixa ao marcar pagamento como "pago". |
| **Financeiro (Vendas e Despesas)** | Registro de vendas manuais e automáticas, despesas, e painel analítico centralizado (`AnalyticsService`) que unifica entradas e saídas em extrato e balanço. |
| **Catálogo Público** | Vitrine digital acessível sem autenticação (`/public/catalog/:slug`). Expõe apenas dados seguros — `preco_custo` é excluído na query SQL. |

### 2.2 Diagrama de Componentes

```mermaid
graph LR
    subgraph "API Pública (sem auth)"
        CAT[CatalogController]
        CATS[CatalogService]
    end

    subgraph "API Autenticada (JWT)"
        AUTH[AuthController]
        ADM[AdminController]
        USR[UserController]
        PRD[ProductController]
        CLI[ClientController]
        ORD[OrderController]
        SAL[SaleController]
        EXP[ExpenseController]
        ANA[AnalyticsController]
    end

    subgraph Services
        US[UserService]
        PS[ProductService]
        CS[ClientService]
        OS[OrderService]
        SS[SaleService]
        ES[ExpenseService]
        AS[AnalyticsService]
    end

    subgraph Repositories
        UR[UserRepository]
        PR[ProductRepository]
        CR[ClientRepository]
        OR[OrderRepository]
        SR[SaleRepository]
        ER[ExpenseRepository]
    end

    DB[(SQLite)]

    AUTH --> US
    ADM --> US
    USR --> US
    PRD --> PS
    CLI --> CS
    ORD --> OS
    SAL --> SS
    EXP --> ES
    ANA --> AS
    CAT --> CATS

    CATS --> UR
    CATS --> PR

    US --> UR
    PS --> PR
    CS --> CR
    OS --> OR
    OS --> PR
    OS --> CR
    SS --> SR
    SS --> OR
    SS --> CR
    ES --> ER
    AS --> SR
    AS --> ER

    UR --> DB
    PR --> DB
    CR --> DB
    OR --> DB
    SR --> DB
    ER --> DB

    style CAT fill:#c8e6c9,stroke:#388e3c
    style CATS fill:#c8e6c9,stroke:#388e3c
    style DB fill:#f3e5f5,stroke:#6a1b9a
```

### 2.3 Diagrama de Classes — Núcleo de Encomendas

O diagrama abaixo detalha as classes e interfaces centrais do módulo de encomendas, evidenciando as relações de dependência e a programação orientada a interfaces:

```mermaid
classDiagram
    class IOrderRepository {
        <<interface>>
        +create(order: OrderData, items: OrderItemData[]) OrderData
        +findById(id: number) OrderData | null
        +findByUserId(user_id: number) OrderData[]
        +findByUserIdAndStatus(user_id: number, status: string[]) OrderData[]
        +update(id: number, order: UpdateOrderDTO) OrderData | null
        +replaceItems(orderId: number, items: OrderItemData[]) void
        +updateStatus(id: number, status: string) OrderData | null
        +updatePaymentStatus(id: number, status: string) OrderData | null
        +delete(id: number) boolean
        +findItemsByOrderId(order_id: number) OrderItemData[]
    }

    class OrderRepository {
        -db: Database
        +create(order, items) OrderData
        +findById(id) OrderData | null
        +findByUserId(user_id) OrderData[]
        +replaceItems(orderId, items) void
        +updateStatus(id, status) OrderData | null
        +updatePaymentStatus(id, status) OrderData | null
        +delete(id) boolean
    }

    class IProductRepository {
        <<interface>>
        +findById(id: number) ProductData | null
        +findActiveByUserId(user_id: number) CatalogProduct[]
        +findByUserId(user_id: number) ProductData[]
    }

    class ProductRepository {
        -db: Database
        +findById(id) ProductData | null
        +findActiveByUserId(user_id) CatalogProduct[]
    }

    class IClientRepository {
        <<interface>>
        +findById(id: number) ClientData | null
    }

    class IOrderService {
        <<interface>>
        +createOrder(dto: CreateOrderDTO, user_id: number) OrderData
        +getOrderById(id: number, user_id: number) OrderData | null
        +updateOrder(id: number, dto: UpdateOrderDTO, user_id: number) OrderData | null
        +updateOrderStatus(id: number, status: string, user_id: number) OrderData | null
        +updatePaymentStatus(id: number, status: string, user_id: number) OrderData | null
        +deleteOrder(id: number, user_id: number) boolean
    }

    class OrderService {
        -orderRepository: IOrderRepository
        -productRepository: IProductRepository
        -clientRepository: IClientRepository
        -saleService?: ISaleService
        +setSaleService(saleService: ISaleService) void
        +createOrder(dto, user_id) OrderData
        +updateOrder(id, dto, user_id) OrderData | null
        +updatePaymentStatus(id, status, user_id) OrderData | null
    }

    class ISaleService {
        <<interface>>
        +createFromOrder(orderId: number, user_id: number) SaleData
    }

    OrderRepository ..|> IOrderRepository
    ProductRepository ..|> IProductRepository
    OrderService ..|> IOrderService
    OrderService --> IOrderRepository : usa
    OrderService --> IProductRepository : usa
    OrderService --> IClientRepository : usa
    OrderService ..> ISaleService : injeção tardia
```

---

## 3. Propriedades e Princípios de Projeto

### 3.1 Separação de Preocupações (*Separation of Concerns* — SoC)

A separação de preocupações é evidenciada com clareza no módulo de **Catálogo Público**. O `CatalogService` garante que dados sensíveis — em particular o `preco_custo` — nunca sejam expostos à API pública. A proteção ocorre em duas camadas: o *Service* define o contrato seguro via interface `CatalogProduct`, e o *Repository* executa uma query SQL que seleciona **apenas** os campos permitidos:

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

Dessa forma, mesmo que um atacante consuma a API pública diretamente, o campo `preco_custo` jamais trafega na resposta — a segregação é garantida tanto pelo contrato TypeScript quanto pela query SQL.

---

### 3.2 Injeção de Dependências Manual (*Poor Man's DI*)

O sistema adota **Injeção de Dependências Manual** no `server.ts`, onde todas as instâncias são criadas de forma explícita e suas dependências são fornecidas via construtor. Esse padrão oferece três benefícios fundamentais:

1. **Testabilidade**: cada *Service* pode receber mocks dos *Repositories* nos testes unitários sem nenhum framework de injeção.
2. **Rastreabilidade**: o grafo de dependências é visível em um único local (`server.ts`), facilitando a manutenção.
3. **Baixo acoplamento**: *Services* dependem de interfaces (`IOrderRepository`, `IProductRepository`), não de implementações concretas.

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

Note o uso de **injeção tardia** (`setSaleService`) para resolver a dependência circular entre `OrderService` e `SaleService`: ao marcar um pagamento como "pago", o `OrderService` precisa do `SaleService` para registrar a venda automaticamente, enquanto o `SaleService` depende do `OrderRepository` para buscar dados da encomenda. A injeção tardia via *setter* resolve essa circularidade de forma elegante e sem acoplamento.

---

### 3.3 Snapshot Pattern — Integridade Histórica de Preços

Um dos princípios mais críticos de sistemas financeiros é a **imutabilidade de registros históricos**. No módulo de Encomendas, o `OrderService` implementa o **Snapshot Pattern**: no momento da criação da encomenda, os preços vigentes (`preco_venda` e `preco_custo`) de cada produto são **copiados** para a tabela `order_items`. Dessa forma, alterações futuras nos preços dos produtos não afetam encomendas já registradas.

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

Os valores `preco_venda_unitario` e `preco_custo_unitario` são persistidos na tabela `order_items` de forma independente da tabela `products`. Isso garante que:

- O cálculo de `valor_total` e `valor_lucro_total` reflete a realidade financeira no momento da venda.
- Relatórios e auditoria futura consultam os preços históricos corretos.
- O artesão pode alterar livremente os preços de catálogo sem corromper o histórico contábil.

---

### 3.4 Princípio da Responsabilidade Única (*Single Responsibility Principle* — SRP)

Cada classe do sistema possui **uma única razão para mudar**. O `OrderController` apenas valida entrada e delega; o `OrderService` concentra a lógica de negócio (validação de propriedade, cálculos); o `OrderRepository` isola acesso ao banco com transações SQL.

**Controller — apenas validação e delegação** (`src/controllers/OrderController.ts`):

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

**Repository — transação isolada no banco** (`src/repositories/OrderRepository.ts`):

```typescript
async create(order: OrderData, items: OrderItemData[]): Promise<OrderData> {
    try {
        await this.db.run('BEGIN TRANSACTION');
        const result = await this.db.run(
            `INSERT INTO orders (...) VALUES (?, ?, ...)`,
            order.user_id, order.client_id, /* ... */
        );
        for (const item of items) {
            await this.db.run(
                `INSERT INTO order_items (...) VALUES (?, ?, ?, ?, ?)`,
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

A consistência transacional é responsabilidade exclusiva do *Repository* — o *Service* não gerencia `BEGIN`/`COMMIT`/`ROLLBACK`. Isso reforça o SRP e permite que a estratégia de persistência seja alterada sem impactar a lógica de negócio.

---

## Resumo dos Princípios Aplicados

| Princípio | Onde se manifesta | Benefício |
|---|---|---|
| Separação de Preocupações (SoC) | `CatalogService` + `findActiveByUserId` filtra `preco_custo` | Segurança: dados sensíveis nunca vazam na API pública |
| Injeção de Dependências Manual | `server.ts` compõe todo o grafo; *setter* resolve circularidade | Testabilidade e rastreabilidade do grafo de dependências |
| Snapshot Pattern | `OrderService.createOrder` copia preços para `order_items` | Integridade histórica: preços passados não são corrompidos |
| Responsabilidade Única (SRP) | Controller valida, Service orquestra, Repository persiste | Manutenibilidade: cada classe tem uma única razão para mudar |
