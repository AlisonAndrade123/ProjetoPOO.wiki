# Camada Controller

A camada `Controller` atua como a ponte entre a interface gráfica (definida nos arquivos FXML) e a lógica de negócio da aplicação (nas camadas de `Service` e `DAO`). Ela é responsável por receber os eventos de interação do usuário, como cliques de botão, e orquestrar a resposta apropriada, atualizando a interface quando necessário.

---
## `LoginController`
Esta classe é o controlador responsável pela tela de login. Ela gerencia a autenticação do usuário e, com base no resultado, utiliza o `NavigationManager` para direcionar o usuário para a tela correta.

### Atributos:
-   `usernameField` (TextField): O campo de texto para o e-mail do usuário.
-   `passwordField` (PasswordField): O campo de texto para a senha.

### Métodos:
**`handleLoginButtonAction(ActionEvent event)`**:
-   **Descrição:** É acionado quando o usuário clica no botão "Entrar". O método executa os seguintes passos:
    1.  Obtém o e-mail e a senha dos campos de texto.
    2.  Valida se os campos não estão vazios.
    3.  Chama o método `AuthService.getInstance().login()` para verificar as credenciais.
    4.  Se o login for bem-sucedido, verifica se o usuário é administrador.
    5.  Chama o `NavigationManager` para navegar para a `AdminView` (se for admin) ou `ProductsView` (se for cliente).
-   **Parâmetros:** `event` (ActionEvent).

**`handleCreateAccountButtonAction(ActionEvent event)`**:
-   **Descrição:** Acionado pelo botão "Criar conta", chama o `NavigationManager` para navegar para a tela de cadastro de novos usuários.
-   **Parâmetros:** `event` (ActionEvent).

---
## `CadastroController`
Controlador para a tela de registro de novos usuários.

### Atributos:
-   `nameField` (TextField): Campo para o nome do novo usuário.
-   `emailField` (TextField): Campo para o e-mail do novo usuário.
-   `passwordField` (PasswordField): Campo para a senha.

### Métodos:
**`handleRegisterButtonAction(ActionEvent event)`**:
-   **Descrição:** Acionado pelo botão "Criar conta".
    1.  Obtém os dados dos campos de texto.
    2.  Chama `AuthService.getInstance().register()` para validar os dados, verificar se o e-mail já existe e, por fim, salvar o novo usuário no banco.
    3.  Se bem-sucedido, exibe um alerta de sucesso e navega para a tela de login. Em caso de erro, exibe um alerta com a falha.
-   **Parâmetros:** `event` (ActionEvent).

**`handleBackToLoginButtonAction(ActionEvent event)`**:
-   **Descrição:** Acionado pelo botão "Voltar ao Login", chama o `NavigationManager` para retornar à tela inicial.
-   **Parâmetros:** `event` (ActionEvent).

---
## `AdminController`
Este é o controlador principal para a interface de administração. É responsável por exibir o catálogo de produtos, gerenciar filtros, e orquestrar as operações de CRUD de produtos através de uma janela modal.

### Atributos:
-   `productTilePane` (TilePane): O contêiner que exibe os cards dos produtos.
-   `produtoDAO` (ProdutoDAO): A instância do DAO para acessar os dados dos produtos.
-   `adminLogado` (Usuario): Guarda a referência do usuário administrador logado.

### Métodos:
**`initialize()`**:
-   **Descrição:** Executado quando a tela é carregada. Inicializa as dependências (`ProdutoDAO`, `AuthService`), verifica se o usuário logado é de fato um administrador (redirecionando para o login caso contrário), configura o listener de busca e chama os métodos para criar os botões de categoria e carregar os produtos.
-   **Parâmetros:** Nenhum.

**`handleAddProduct(ActionEvent event)`**:
-   **Descrição:** Acionado pelo botão "Adicionar Produto". Chama `abrirModalProduto(null)` para exibir o formulário de cadastro em modo de criação.
-   **Parâmetros:** `event` (ActionEvent).

**`handleEditProduct(Produto produto)`**:
-   **Descrição:** Acionado pelo botão "Editar" de um card de produto. Chama `abrirModalProduto(produto)` para exibir o formulário preenchido com os dados do produto selecionado.
-   **Parâmetros:** `produto` (Produto).

**`abrirModalProduto(Produto produto)`**:
-   **Descrição:** Método central para a funcionalidade de modal.
    1.  Usa `NavigationManager.setupModal()` para carregar o `CadastrarProdutoView.fxml` em uma nova janela (`Stage`).
    2.  Se estiver em modo de edição, chama `controller.carregarDadosParaEdicao(produto)`.
    3.  Exibe o modal com `modalStage.showAndWait()`, que pausa a execução até que a janela seja fechada.
    4.  Após o fechamento do modal, chama `loadAllProducts()` para atualizar a lista.
-   **Parâmetros:** `produto` (Produto) ou `null`.

---
## `ProdutosController`
Controlador da vitrine principal da loja, visível para o cliente. É responsável por exibir os produtos, permitir a adição ao carrinho e a navegação para outras telas.

### Atributos:
-   `productTilePane` (TilePane): Contêiner que exibe os cards dos produtos.
-   `historyButton` (Button): O botão que navega para a tela de histórico.
-   `cartButton` (Button): O botão que navega para a tela do carrinho.
-   `profileButton` (Button): Botão que exibe o nome do usuário logado.
-   `produtoDAO` (ProdutoDAO): Instância do DAO para buscar os produtos.

### Métodos:
**`initialize()`**:
-   **Descrição:** Obtém o usuário logado do `AuthService` e atualiza o texto do botão de perfil. Configura o listener da barra de busca e chama os métodos para criar os botões de categoria e carregar os produtos.
-   **Parâmetros:** Nenhum.

**`handleComprarProduto(Produto produto)`**:
-   **Descrição:** Acionado pelo botão "Comprar". Verifica se o usuário está logado e, em caso afirmativo, adiciona o produto ao `CarrinhoManager` e exibe um alerta de confirmação.
-   **Parâmetros:** `produto` (Produto).

**`handleHistoryButtonAction(ActionEvent event)`**:
-   **Descrição:** Acionado pelo botão de histórico, chama `NavigationManager.navigateToHistory()`.
-   **Parâmetros:** `event` (ActionEvent).

---
## `CadastrarProdutoController`
Controlador reutilizável para o formulário de cadastro e edição de produtos. É exibido em sua própria `Stage` (janela) como um modal pelo `AdminController`.

### Atributos:
-   `nomeTextField`, `categoriaComboBox`, etc.: Referências `@FXML` para todos os campos do formulário.
-   `produtoParaEditar` (Produto): Guarda a referência do produto que está sendo editado.
-   `stage` (Stage): Uma referência à sua própria janela, injetada pelo `AdminController`.

### Métodos:
**`setStage(Stage stage)`**:
-   **Descrição:** Recebe e armazena a referência da sua própria janela.
-   **Parâmetros:** `stage` (Stage).

**`carregarDadosParaEdicao(Produto produto)`**:
-   **Descrição:** Preenche todos os campos do formulário com os dados de um produto existente.
-   **Parâmetros:** `produto` (Produto).

**`handleFinalizarCadastro(ActionEvent event)`**:
-   **Descrição:** Acionado pelo botão "Finalizar".
    1.  Valida os campos.
    2.  Verifica se está em modo de criação ou edição.
    3.  Chama `produtoDAO.save()` ou `produtoDAO.update()`.
    4.  Exibe um alerta de sucesso e chama `stage.close()` para fechar a janela modal.
-   **Parâmetros:** `event` (ActionEvent).

---
## `CarrinhoController`
Controlador responsável pela tela do carrinho de compras. Exibe os itens, permite o gerenciamento de quantidades, calcula totais e coleta informações de entrega.

### Atributos:
-   `itensCarrinhoVBox` (VBox): O contêiner onde os itens do carrinho são exibidos.
-   `cepField`, `ruaField`, etc.: Campos de texto para as informações de entrega.
-   `carrinhoManager` (CarrinhoManager): A instância singleton que contém o estado do carrinho.

### Métodos:
**`initialize()`**:
-   **Descrição:** Chama `popularItensCarrinho()` para exibir os produtos que já estão no `CarrinhoManager`.
-   **Parâmetros:** Nenhum.

**`popularItensCarrinho()`**:
-   **Descrição:** Limpa e recria a lista de itens com base no conteúdo do `CarrinhoManager`.
-   **Parâmetros:** Nenhum.

**`handleIrParaPagamento(ActionEvent event)`**:
-   **Descrição:** Valida se as informações de entrega foram preenchidas, salva o `Endereco` no `CarrinhoManager` e chama `NavigationManager.navigateToPagamento()`.
-   **Parâmetros:** `event` (ActionEvent).

---
## `PagamentoController`
Gerencia a tela final do processo de compra. Apresenta as opções de pagamento e, ao confirmar, salva o pedido completo no banco de dados e gera uma nota fiscal.

### Atributos:
-   `painelMetodoPagamento` (StackPane): Painel onde a interface específica de cada método de pagamento é exibida.
-   `pedidoDAO` (PedidoDAO): Instância do DAO para salvar o pedido.
-   `notaFiscalService` (NotaFiscalService): Serviço para gerar o objeto `NotaFiscal`.

### Métodos:
**`inicializar(double valorTotal)`**:
-   **Descrição:** Recebe o valor total do `CarrinhoController` e atualiza os labels na tela.
-   **Parâmetros:** `valorTotal` (double).

**`handleConfirmarPagamento()`**:
-   **Descrição:** Método que finaliza a compra:
    1.  Cria um objeto `Pedido` e seus `PedidoItem`.
    2.  Chama `pedidoDAO.salvar()` para persistir a compra no banco.
    3.  Chama `notaFiscalService.gerarNotaFiscal()` e `GeradorNotaFiscalPDF.gerarPdf()` para criar a nota fiscal em PDF.
    4.  Exibe um alerta de sucesso com a opção de abrir o PDF.
    5.  Limpa o carrinho e navega de volta para a loja.
-   **Parâmetros:** Nenhum.

---
## `HistoricoController`
Controlador para a tela de histórico de compras do usuário.

### Atributos:
-   `pedidosContainerVBox` (VBox): O contêiner onde os cards dos pedidos anteriores são exibidos.
-   `pedidoDAO` (PedidoDAO): Instância do DAO para buscar os pedidos no banco.

### Métodos:
**`initialize()`**:
-   **Descrição:** Obtém o usuário logado do `AuthService` e chama `carregarHistorico()`.
-   **Parâmetros:** Nenhum.

**`carregarHistorico()`**:
-   **Descrição:** Chama `pedidoDAO.buscarPorUsuario()` e popula a `pedidosContainerVBox` com os resultados, criando um card visual para cada pedido.
-   **Parâmetros:** Nenhum.

**`handleVoltar(ActionEvent event)`**:
-   **Descrição:** Acionado pelo botão "Voltar", retorna à tela principal de produtos.
-   **Parâmetros:** `event` (ActionEvent).