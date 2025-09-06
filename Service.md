# Services

A camada de `Service` (serviço) encapsula a lógica de negócio da aplicação. Ela atua como uma intermediária entre a camada de `Controller` (que lida com a interface) e a camada de `DAO` (que lida com o banco de dados), garantindo que as regras de negócio sejam aplicadas de forma consistente.

---
## `AuthService`
Esta classe representa a camada de serviço para a autenticação e registro de usuários. Ela contém a lógica de negócio para validar credenciais, verificar a existência de usuários e garantir que os dados de entrada sejam válidos antes de interagir com o `UsuarioDAO`.

### Atributos:
-   `usuarioDAO` (UsuarioDAO): Uma instância de `UsuarioDAO` para acesso aos dados de usuários no banco de dados.

### Construtor:
**`AuthService(UsuarioDAO usuarioDAO)`**:
-   **Descrição:** Inicializa a instância de `AuthService` com a instância de `UsuarioDAO` necessária para suas operações.
-   **Parâmetros:**
    -   `usuarioDAO` (UsuarioDAO): A instância de `UsuarioDAO`.

### Métodos:
**`login(String email, String senha)`**:
-   **Descrição:** Orquestra o processo de login de um usuário, validando as credenciais antes de consultar o DAO.
-   **Parâmetros:** `email` (String), `senha` (String).
-   **Retorno:** O objeto `Usuario` logado.
-   **Exceções:** Lança `AppException` se o login falhar.

**`register(String nome, String email, String senha, boolean isAdmin)`**:
-   **Descrição:** Orquestra o registro de um novo usuário, validando os dados de entrada antes de chamar o DAO para persistência.
-   **Parâmetros:** `nome` (String), `email` (String), `senha` (String), `isAdmin` (boolean).
-   **Retorno:** O objeto `Usuario` recém-criado.
-   **Exceções:** Lança `AppException` se o registro falhar.

---
## `ProdutoService`
Esta classe representa a camada de serviço para a entidade `Produto`. Ela atua como uma fachada para o `ProdutoDAO`, adicionando uma camada de lógica de negócio, como a validação de termos de busca e a gestão de filtros de categoria, antes de delegar as chamadas para a camada de acesso a dados.

### Atributos:
-   `produtoDAO` (ProdutoDAO): Uma instância de `ProdutoDAO` para acesso aos dados de produtos.

### Construtor:
**`ProdutoService(ProdutoDAO produtoDAO)`**:
-   **Descrição:** Inicializa a instância de `ProdutoService`.
-   **Parâmetros:**
    -   `produtoDAO` (ProdutoDAO): A instância de `ProdutoDAO`.

### Métodos:
**`getAllProdutos()`**:
-   **Descrição:** Delega a chamada para `produtoDAO.findAll()` para buscar todos os produtos.
-   **Parâmetros:** Nenhum.
-   **Retorno:** Uma `List<Produto>`.

**`getProdutosPorCategoria(String categoria)`**:
-   **Descrição:** Implementa a lógica de negócio para o filtro de categorias. Se a categoria for nula, vazia ou "Todos", retorna todos os produtos; caso contrário, delega a busca filtrada para `produtoDAO.findByCategory()`.
-   **Parâmetros:** `categoria` (String).
-   **Retorno:** Uma `List<Produto>`.

**`searchProdutos(String searchTerm)`**:
-   **Descrição:** Implementa a lógica de negócio para a barra de pesquisa. Se o termo de busca for nulo ou vazio, retorna todos os produtos; caso contrário, delega a busca para `produtoDAO.search()`.
-   **Parâmetros:** `searchTerm` (String).
-   **Retorno:** Uma `List<Produto>`.

**`saveProduto(Produto produto)`**:
-   **Descrição:** Delega a operação de salvamento de um novo produto para `produtoDAO.save()`.
-   **Parâmetros:** `produto` (Produto).
-   **Retorno:** `void`.

**`updateProduto(Produto produto)`**:
-   **Descrição:** Delega a operação de atualização de um produto existente para `produtoDAO.update()`.
-   **Parâmetros:** `produto` (Produto).
-   **Retorno:** `boolean`.

**`deleteProduto(int id)`**:
-   **Descrição:** Delega a operação de exclusão de um produto para `produtoDAO.delete()`.
-   **Parâmetros:** `id` (int).
-   **Retorno:** `boolean`.

---
## `NotaFiscalService`
Esta classe de serviço é responsável pela lógica de negócio de **geração de notas fiscais**. Sua função é atuar como uma camada de validação e orquestração antes da criação de um objeto `NotaFiscal`. Ela garante que todos os dados necessários de uma compra finalizada estejam presentes antes de instanciar o documento fiscal.

### Atributos:
-   Nenhum. Esta é uma classe de serviço sem estado (stateless).

### Construtor:
-   Construtor padrão (não requer argumentos).

### Métodos:
**`gerarNotaFiscal(Usuario cliente, List<Produto> produtos, double valorTotal, Endereco endereco)`**:
-   **Descrição:** Valida os dados de uma venda e, se forem válidos, cria e retorna um objeto `NotaFiscal`. A lógica de negócio para atribuir um número único e a data de emissão é encapsulada dentro do constrututor da própria classe `NotaFiscal`.
    1.  **Validação de Entrada:** Verifica se os dados essenciais (objeto `cliente`, lista de `produtos` e `endereco`) não são nulos ou vazios.
    2.  **Criação do Objeto:** Se a validação for bem-sucedida, instancia um novo objeto `NotaFiscal`, passando os dados da compra para o seu construtor.
-   **Parâmetros:**
    -   `cliente` (Usuario): O cliente que realizou a compra.
    -   `produtos` (List<Produto>): A lista de produtos comprados.
    -   `valorTotal` (double): O valor total da transação.
    -   `endereco` (Endereco): O endereço de entrega.
-   **Retorno:** Uma instância de `NotaFiscal` imutável, preenchida e pronta para ser usada.
-   **Exceções:** Lança `IllegalArgumentException` se algum dos dados essenciais estiver faltando.

## `Observações:`
-   **Imutabilidade e Thread Safety:** O `NotaFiscalService` delega a criação do número da nota para o construtor da classe `NotaFiscal`, que utiliza um `AtomicLong` estático. Isso garante que cada nota fiscal receba um número único de forma segura, mesmo em ambientes com múltiplas threads.
-   **Separação de Responsabilidades:** Este serviço lida com a validação de "alto nível" (os dados da compra estão completos?), enquanto a classe `NotaFiscal` lida com a lógica de "baixo nível" (como gerar um ID e a data).