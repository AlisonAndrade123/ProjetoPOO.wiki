# Simulação de Loja Virtual com Visões de Cliente e Administrador

Bem-vindo à documentação oficial do projeto **Simulador-loja-POO**. Esta wiki serve como um guia central para entender a arquitetura, as funcionalidades e o processo de desenvolvimento da aplicação.

## 1. Visão Geral do Projeto

O objetivo deste projeto é desenvolver uma aplicação de desktop, utilizando **JavaFX** para a interface gráfica e os princípios de **Programação Orientada a Objetos (POO)**. A aplicação simula um sistema de e-commerce com duas perspectivas principais:

-   **Visão de Administrador:** Permite o gerenciamento completo do catálogo de produtos (CRUD - Criar, Ler, Atualizar, Deletar).
-   **Visão de Cliente:** Permite que usuários visualizem os produtos, filtrem por categoria, adicionem itens ao carrinho e simulem a finalização de uma compra.

## 2. Arquitetura e Estrutura do Projeto

A aplicação foi construída seguindo uma **Arquitetura em Camadas** para garantir a separação de responsabilidades, manutenibilidade e escalabilidade.

### 2.1. Estrutura de Arquivos

A organização dos diretórios e arquivos do projeto é a seguinte:

```text
simulador-loja-poo/
│
├── src/main/
│   ├── java/br/edu/ifpb/lojavirtual/
│   │   ├── controller/   # Controladores que gerenciam a interação View-Model
│   │   ├── dao/          # Camada de Acesso a Dados (Data Access Objects)
│   │   ├── model/        # Classes de modelo/entidades.
│   │   ├── pagamento/    # Lógica de processamento de pagamentos
│   │   ├── service/      # Camada de serviços e lógica de negócios
│   │   ├── util/         # Classes utilitárias
│   │   └── MainApp.java  # Ponto de entrada da aplicação
│   │
│   └── resources/br/edu/ifpb/lojavirtual/
│       ├── imagens/      # Imagens utilizadas na interface gráfica
│       └── view/         # Arquivos da interface (telas, componentes visuais)
│
├── .gitignore
├── build.gradle.kts      # Arquivo de configuração e dependências do Gradle
├── loja_virtual.db       # Banco de dados SQLite da aplicação
└── README.md

```


### 2.2. Responsabilidades dos Pacotes

-   **`controller/`**: Gerencia as interações do usuário com a interface gráfica. Atua como uma ponte entre a `view` (FXML) e as camadas de `service` e `dao`.

-   **`dao/`**: Contém as classes DAO (Data Access Object). É a única camada responsável pela comunicação direta com o banco de dados (leitura e escrita de dados via SQL).

-   **`model/`**: Representa os dados fundamentais do sistema. Contém as classes de entidade (POJOs) como `Produto`, `Usuario` e `Pedido`.

-   **`service/`**: Implementa a lógica de negócio da aplicação. Orquestra as operações, chamando os métodos do `DAO` e aplicando regras de negócio antes de retornar os dados ao `controller`.

-   **`util/`**: Pacote para classes de suporte e funcionalidades transversais, como o `NavigationManager` (para gerenciar a troca de telas) e o `CarrinhoManager`.

-   **`resources/view/`**: Contém os arquivos `.fxml` que definem a estrutura e a aparência das interfaces gráficas.

## 3. Principais Funcionalidades

### 3.1 Visão de Administrador
-   [x] Visualização de todos os produtos em um grid.
-   [x] Adicionar novos produtos ao catálogo.
-   [x] Editar informações de produtos existentes.
-   [x] Remover produtos do catálogo.
-   [x] Filtrar produtos por categoria.
-   [x] Pesquisar produtos por nome.

### 3.2 Visão de Cliente
-   [x] Visualização de todos os produtos disponíveis.
-   [x] Adicionar produtos ao carrinho de compras.
-   [x] Visualizar e gerenciar o carrinho de compras.
-   [x] Filtrar produtos por categoria.
-   [x] Simular o processo de pagamento.
-   [x] Salvar o histórico de compras no banco de dados.
-   [x] Visualizar o histórico de compras.

## 4. Tecnologias Utilizadas

-   **Linguagem:** Java 21
-   **Interface Gráfica:** JavaFX 21
-   **Ferramenta de UI Design:** Scene Builder
-   **Banco de Dados:** SQLite
-   **Build Tool:** Gradle
-   **Controle de Versão:** Git e GitLab

## 5. Próximos Passos e Documentação Adicional

Para mais detalhes sobre partes específicas do projeto, consulte as seguintes páginas:

-   [Controller](Controller)
-   [Dao](Dao)
-   [Model](Model)
-   [Pagamento](Pagamento)
-   [Service](Service)
-   [Util](Util)
-   [View](View)
-   [Prints do sistema em funcionamento](Prints-do-sistema-em-Funcionamento)