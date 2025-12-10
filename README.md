# 🎓 Formação Completa em Backend .NET & Arquitetura de Software

**Objetivo do Curso:**
Formar especialistas em desenvolvimento Backend capazes de atuar em cenários de alta complexidade. O curso parte dos fundamentos da lógica de programação e engenharia de software, avançando para o domínio completo do ecossistema .NET, Arquitetura Limpa, Containerização e Microsserviços orientados a eventos.

---

## 🟢 MÓDULO 1: Lógica, Algoritmos e Preparação Técnica
**Foco:** Construção da base cognitiva, estruturas de dados e preparação para testes técnicos de alta performance (estilo Big Techs).

### 1.1. Fundamentos da Lógica e Controle de Fluxo
1. **Variáveis e Tipos Primitivos:** `int`, `double`, `bool`, `char`, `decimal` e escopo de variáveis (Stack vs Heap básico).
2. **Operadores:** Aritméticos, Relacionais, Lógicos (`&&`, `||`, `!`) e Ternários.
3. **Estruturas Condicionais:** `if`, `else if`, `else` e o uso avançado de `switch case` (com pattern matching).
4. **Laços de Repetição:** `for` (iterativo), `while`, `do-while` e controle de loop (`break`, `continue`).
5. **Entrada e Saída de Dados:** `Console.WriteLine`, `Console.ReadLine`, interpolação e formatação de saídas.
6. **Casting e Conversão:** Conversão implícita vs explícita, `Convert`, `Parse` e `TryParse` (evitando exceções).

### 1.2. Manipulação Avançada de Strings
1. **Imutabilidade:** Entendendo por que strings são imutáveis na memória.
2. **Métodos Essenciais:** `Substring`, `Replace`, `Trim`, `ToUpper/ToLower`, `Contains`, `Split`.
3. **Performance com StringBuilder:** Quando usar concatenação (+) vs `StringBuilder` para grandes volumes.
4. **Interpolação e Formatação:** O uso do `$` (String Interpolation) e formatação de datas/moedas.
5. **Expressões Regulares (Regex):** Validação de padrões (e-mail, CPF, telefone) e busca complexa.
6. **Parsing de Dados:** Transformando strings em arrays, listas e objetos estruturados.

### 1.3. Estruturas de Dados Essenciais
1. **Arrays Unidimensionais e Multidimensionais:** Declaração, inicialização, acesso por índice e iteração.
2. **Listas (`List<T>`):** Métodos `Add`, `Remove`, `Find`, `Exists` e alocação dinâmica.
3. **Pilhas (Stack):** Conceito LIFO (Last-In, First-Out), métodos `Push`, `Pop` e casos de uso.
4. **Filas (Queue):** Conceito FIFO (First-In, First-Out), métodos `Enqueue`, `Dequeue`.
5. **Dicionários (Dictionary/HashMap):** Estrutura chave-valor, complexidade de acesso O(1) e tratamento de colisões.
6. **Introdução a Conjuntos (`HashSet`):** Armazenamento de itens únicos e operações de conjunto.

### 1.4. Análise de Algoritmos e Complexidade (Big O)
1. **Conceito de Complexidade:** Diferença entre Tempo de Execução e Espaço de Memória.
2. **Notação Big O:** O(1), O(log n), O(n), O(n log n), O(n²) e O(2^n).
3. **Melhor, Médio e Pior Caso:** Entendendo limites superiores e inferiores de um algoritmo.
4. **Algoritmos de Ordenação:** Lógica do Bubble Sort, Selection Sort e introdução ao Merge/Quick Sort.
5. **Algoritmos de Busca:** Busca Linear vs Busca Binária (pré-requisitos e implementação).
6. **Trade-offs:** Quando sacrificar memória para ganhar performance (Space-Time trade-off).

### 1.5. Padrões de Entrevista Técnica (Interview Patterns)
1. **Two Pointers:** Técnica para percorrer arrays de duas extremidades simultaneamente.
2. **Sliding Window:** Otimização de problemas envolvendo sub-arrays ou substrings contíguas.
3. **Recursividade:** Estrutura da função recursiva, caso base e pilha de chamadas.
4. **Frequency Counter:** Uso de HashMaps para contar ocorrências de elementos.
5. **Dividir e Conquistar:** A lógica por trás de dividir problemas grandes em menores.
6. **IA como Tutor:** Uso de ferramentas (ChatGPT/Gemini) para avaliar a complexidade do seu código e sugerir otimizações lógicas.

---

## 🔵 MÓDULO 2: Engenharia de Software e Análise de Sistemas
**Foco:** Planejamento, levantamento de requisitos e modelagem da solução antes da codificação. O perfil do "Analista Raiz".

### 2.1. Engenharia de Requisitos
1. **Ciclo de Vida de Software (SDLC):** Waterfall vs Agile (Scrum/Kanban).
2. **Elicitação de Requisitos:** Técnicas de entrevista, brainstorming e análise de documentos.
3. **Requisitos Funcionais:** Definição clara do comportamento do sistema.
4. **Requisitos Não-Funcionais:** Performance, Escalabilidade, Segurança, Usabilidade e Disponibilidade.
5. **User Stories e Critérios de Aceite:** O formato "Como um... Quero... Para que..." e definição de "Done".
6. **MVP (Minimum Viable Product):** Como priorizar o escopo para entregar valor rápido.

### 2.2. UML Estático (Estrutura)
1. **Diagrama de Casos de Uso:** Atores, Casos de Uso, Relacionamentos (`Include`, `Extend`).
2. **Diagrama de Classes:** Classes, Atributos, Métodos e Modificadores de Visibilidade.
3. **Associação e Multiplicidade:** Como representar relações simples (1..1, 1..*, *..*).
4. **Agregação vs Composição:** Diferença entre vínculo fraco e vínculo forte (ciclo de vida dependente).
5. **Herança e Generalização:** Representação visual de classes pai e filhas.
6. **Interfaces e Realização:** Como diagramar contratos e suas implementações concretas.

### 2.3. UML Dinâmico (Comportamento)
1. **Diagrama de Sequência:** Lifelines, Mensagens Síncronas, Assíncronas e Retornos.
2. **Fragmentos Combinados:** Representando Loops (`loop`), Condicionais (`alt`, `opt`) e Paralelismo.
3. **Diagrama de Atividades:** Nós de ação, decisões, fluxos de controle e finalização.
4. **Diagrama de Estados:** Estados, Transições, Eventos, Estado Inicial e Final.
5. **Modelagem de APIs:** Usando diagramas de sequência para desenhar Request/Response HTTP.
6. **Diagrama de Implantação:** Nós de hardware, artefatos de software e protocolos.

### 2.4. Modelagem de Dados (Banco de Dados)
1. **Modelo Conceitual (MER):** Entidades, Atributos e Relacionamentos.
2. **Modelo Lógico (DER):** Tabelas, Colunas, Tipos de Dados e Chaves.
3. **Chaves Primárias (PK) e Estrangeiras (FK):** Integridade referencial e unicidade.
4. **Normalização:** 1FN (Atomicidade), 2FN (Dependência Parcial), 3FN (Dependência Transitiva).
5. **Cardinalidade:** Implementação física de 1:1, 1:N e N:N (Tabelas associativas).
6. **Índices e Constraints:** Unique, Not Null, Default, Check Constraints e impactos na performance.

---

## 🟣 MÓDULO 3: Especialista Backend .NET & Arquitetura Distribuída
**Foco:** Domínio técnico da ferramenta, construção de APIs robustas, Clean Architecture, Containers e Mensageria.

### 3.1. Ecossistema .NET e Produtividade com IA
1. **Visual Studio IDE:** Instalação, Solution Explorer, Debugging avançado (Watch, Immediate Window).
2. **A Plataforma .NET:** CLR, MSIL, JIT Compiler e Diferenças entre versões (.NET Framework vs Core vs 5+).
3. **SDK e CLI:** Comandos essenciais (`dotnet new`, `build`, `run`, `restore`, `publish`).
4. **Gerenciamento de Pacotes:** NuGet, adição de libs externas e versionamento semântico.
5. **Estrutura de Projeto:** Arquivos `.csproj`, `Program.cs`, `appsettings.json` e `launchSettings.json`.
6. **GitHub Copilot e IA:** Configuração, autocompletar inteligente, geração de *boilerplate* e testes via prompt.

### 3.2. C# Avançado e Orientação a Objetos
1. **Pilares da POO:** Encapsulamento, Herança (`base`), Polimorfismo (`override`) e Abstração.
2. **Interfaces e Contratos:** Definição, desacoplamento e injeção de dependência via interface.
3. **Generics:** Classes genéricas `<T>`, métodos genéricos e constraints (`where T : class`).
4. **Delegates, Action, Func e Predicate:** Programação funcional e Callbacks no C#.
5. **Programação Assíncrona:** `async`, `await`, `Task`, `Task.WhenAll` e prevenção de Deadlocks.
6. **LINQ:** Sintaxe de método (`Where`, `Select`, `OrderBy`, `GroupBy`, `First`, `ToList`).

### 3.3. Persistência com Entity Framework Core
1. **Conceitos de ORM:** Mapeamento Objeto-Relacional e Padrão Repository.
2. **DbContext e DbSet:** Configuração do contexto e mapeamento das tabelas.
3. **Code-First Workflow:** Criando o banco de dados a partir das classes C#.
4. **Migrations:** Gerenciamento de versão do banco (`add-migration`, `update-database`).
5. **Mapeamento Fluent API:** Configuração avançada de PK, FK e propriedades sem usar Data Annotations.
6. **Performance:** Tracking (`AsNoTracking`) e Lazy Loading vs Eager Loading (`Include`).

### 3.4. Desenvolvimento de APIs RESTful
1. **Arquitetura REST:** Recursos, URIs, Statelessness e HATEOAS.
2. **Verbos HTTP:** GET, POST, PUT, PATCH, DELETE e suas semânticas.
3. **Status Codes:** Sucesso (2xx), Redirecionamento (3xx), Erro Cliente (4xx), Erro Servidor (5xx).
4. **ASP.NET Core Controllers:** Roteamento, Binding de parâmetros (`FromBody`, `FromQuery`) e ActionResults.
5. **Integração com Frontend:** Configuração de CORS e Serialização JSON (CamelCase).
6. **Documentação com Swagger:** OpenAPI, testes visuais e anotações XML.

### 3.5. Qualidade, Segurança e Boas Práticas
1. **Injeção de Dependência (DI):** Ciclo de vida (Transient, Scoped, Singleton) e IoC Containers.
2. **SOLID na Prática:** SRP, OCP, LSP, ISP, DIP aplicados em código real.
3. **Autenticação e Autorização:** Identity, Claims e geração de **JWT (JSON Web Tokens)**.
4. **Tratamento de Erros:** Blocos `try/catch` globais, Middleware de Exception e ProblemDetails.
5. **Testes Automatizados:** xUnit, Padrão AAA, Mocking (Moq) e Cobertura de Código.
6. **IA na Qualidade:** Usando IA para sugerir refatorações, encontrar *code smells* e gerar documentação automática.

### 3.6. Arquitetura de Software Aplicada
1. **Camadas Lógicas vs Físicas:** Separação de responsabilidades e organização de pastas.
2. **Clean Architecture (Arquitetura Limpa):** A Regra de Dependência e o Domínio no centro.
3. **Domain Layer:** Entidades, Value Objects e Interfaces de Repositório (Core do negócio).
4. **Application Layer:** Use Cases (Serviços), DTOs e AutoMapper.
5. **Infrastructure Layer:** Implementação de Repositórios (EF Core) e integrações externas.
6. **Presentation/API Layer:** Controllers enxutos dependendo apenas de abstrações.

### 3.7. Containers e Orquestração (DevOps)
1. **Docker Fundamentals:** Conceito de Imagem vs Container, Docker Hub.
2. **Dockerfile:** Instruções `FROM`, `WORKDIR`, `COPY`, `RUN`, `ENTRYPOINT`, `EXPOSE`.
3. **Docker Compose:** Orquestrando Aplicação + SQL Server + Redis em ambiente local.
4. **Kubernetes (K8s) Conceitos:** Cluster, Master Node, Worker Nodes.
5. **Objetos K8s:** Pods, Deployments (réplicas e updates), Services (ClusterIP, NodePort).
6. **Configuração e Escala:** ConfigMaps, Secrets e noções de Auto-scaling (HPA).

### 3.8. Microsserviços e Mensageria (Kafka)
1. **Monólito vs Microsserviços:** Complexidade, Bounded Contexts e Banco de dados por serviço.
2. **Comunicação Síncrona vs Assíncrona:** Acoplamento temporal, HTTP vs Mensageria.
3. **Apache Kafka Fundamentals:** Brokers, Zookeeper/KRaft, Tópicos e Partições.
4. **Produtores (Producers):** Envio de mensagens e Serialização em C#.
5. **Consumidores (Consumers):** Grupos de Consumo, Commit de Offset e processamento paralelo.
6. **Resiliência e Observabilidade:** Retry Policy, Dead Letter Queues (DLQ) e Health Checks.
