# DAO (Data Access Objects)

A camada `DAO` encapsula todo o acesso ao banco de dados SQLite, isolando a lógica de persistência do resto da aplicação. Cada classe DAO é responsável por gerenciar as operações de uma entidade específica.

---
## `ProdutoDAO`
Esta classe fornece métodos para interagir com a tabela `produtos` no banco de dados. É responsável por criar, ler, atualizar e excluir registros de produtos.

### Métodos:
**`save(Produto produto)`**:
-   **Descrição:** Cria um novo registro de produto no banco de dados.
-   **Parâmetros:**
    -   `produto` (Produto): O objeto `Produto` com todos os dados a serem inseridos.
-   **Retorno:** `void`. O ID gerado pelo banco é atribuído de volta ao objeto `produto`.

**`findAll()`**:
-   **Descrição:** Recupera todos os produtos cadastrados no banco de dados.
-   **Parâmetros:** Nenhum.
-   **Retorno:** `List<Produto>`: Uma lista contendo todos os produtos encontrados.

**`findByCategory(String categoria)`**:
-   **Descrição:** Busca todos os produtos que pertencem a uma categoria específica.
-   **Parâmetros:**
    -   `categoria` (String): O nome da categoria a ser filtrada.
-   **Retorno:** `List<Produto>`: Uma lista de produtos da categoria especificada.

**`search(String searchTerm)`**:
-   **Descrição:** Busca produtos cujo nome ou descrição contenham o termo de pesquisa fornecido.
-   **Parâmetros:**
    -   `searchTerm` (String): O texto a ser procurado.
-   **Retorno:** `List<Produto>`: Uma lista de produtos que correspondem à busca.

**`update(Produto produto)`**:
-   **Descrição:** Atualiza os dados de um produto existente no banco de dados, identificado pelo seu ID.
-   **Parâmetros:**
    -   `produto` (Produto): O objeto `Produto` com os dados atualizados.
-   **Retorno:** `boolean`: `true` se a atualização foi bem-sucedida, `false` caso contrário.

**`delete(int id)`**:
-   **Descrição:** Exclui um registro de produto do banco de dados pelo seu ID.
-   **Parâmetros:**
    -   `id` (int): O ID do produto a ser excluído.
-   **Retorno:** `boolean`: `true` se a exclusão foi bem-sucedida, `false` caso contrário.

**`findById(int id)`**:
-   **Descrição:** Busca um único produto no banco de dados pelo seu ID.
-   **Parâmetros:**
    -   `id` (int): O ID do produto.
-   **Retorno:** `Produto`: O objeto `Produto` encontrado, ou `null` se não existir.

---
## `UsuarioDAO`
Esta classe fornece métodos para interagir com a tabela `usuarios` no banco de dados. É responsável por criar e buscar registros de usuários, sendo fundamental para a autenticação e o cadastro.

### Métodos:
**`autenticar(String email, String senha)`**:
-   **Descrição:** Tenta autenticar um usuário verificando se existe um registro com o e-mail e a senha correspondentes.
-   **Parâmetros:**
    -   `email` (String): O e-mail do usuário.
    -   `senha` (String): A senha do usuário.
-   **Retorno:** `Usuario`: O objeto `Usuario` se a autenticação for bem-sucedida, caso contrário, `null`.

**`findByEmail(String email)`**:
-   **Descrição:** Busca um usuário no banco de dados pelo seu e-mail. Usado para verificar se um e-mail já está cadastrado.
-   **Parâmetros:**
    -   `email` (String): O e-mail a ser buscado.
-   **Retorno:** `Optional<Usuario>`: Um `Optional` contendo o `Usuario` se encontrado, ou um `Optional` vazio.

**`save(Usuario usuario)`**:
-   **Descrição:** Cria um novo registro de usuário no banco de dados. Utilizado na funcionalidade de cadastro.
-   **Parâmetros:**
    -   `usuario` (Usuario): O objeto `Usuario` a ser criado.
-   **Retorno:** `Usuario`: O objeto `Usuario` salvo, com o ID gerado pelo banco. Lança `AppException` se o e-mail já existir.

---
## `PedidoDAO`
Esta classe fornece métodos para interagir com as tabelas `pedidos` e `pedido_itens`. É responsável por salvar o histórico de compras e recuperar informações de pedidos anteriores.

### Métodos:
**`salvar(Pedido pedido)`**:
-   **Descrição:** Salva um novo pedido completo no banco de dados. Esta operação é **transacional**: primeiro, insere o registro principal na tabela `pedidos`; em seguida, insere todos os `PedidoItem` associados na tabela `pedido_itens`. Se qualquer parte falhar, todas as alterações são desfeitas (rollback).
-   **Parâmetros:**
    -   `pedido` (Pedido): O objeto `Pedido` contendo os dados gerais da compra e a lista de `PedidoItem`.
-   **Retorno:** `void`.

**`buscarPorUsuario(int usuarioId)`**:
-   **Descrição:** Recupera todos os pedidos realizados por um usuário específico, ordenados do mais recente para o mais antigo.
-   **Parâmetros:**
    -   `usuarioId` (int): O ID do usuário.
-   **Retorno:** `List<Pedido>`: Uma lista contendo todos os pedidos do usuário.

**`buscarItensPorPedido(int pedidoId)`**:
-   **Descrição:** Recupera todos os itens de um pedido específico, juntando dados da tabela `pedido_itens` com a tabela `produtos` para obter os detalhes de cada produto.
-   **Parâmetros:**
    -   `pedidoId` (int): O ID do pedido.
-   **Retorno:** `List<PedidoItem>`: Uma lista de itens que compõem o pedido.