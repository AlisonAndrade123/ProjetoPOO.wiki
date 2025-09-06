# Camada de Visão (View)

## 1. Responsabilidade Principal

A camada de `View` é responsável por definir a **aparência e a estrutura** da interface gráfica com a qual o usuário interage. Neste projeto, a `View` é implementada usando **FXML**, uma linguagem de marcação baseada em XML fornecida pelo JavaFX.

A principal vantagem de usar FXML é a **separação completa entre o design da interface e a lógica da aplicação**. A `View` apenas define os componentes visuais e os eventos que eles podem disparar, enquanto a classe `Controller` associada implementa a lógica por trás desses eventos.

## 2. Arquivos FXML do Projeto

Abaixo está a documentação detalhada de cada tela (arquivo FXML) do sistema.

---

### **`LoginView.fxml`**

Esta view representa a interface gráfica para a tela de login inicial do sistema. Ela permite que o usuário insira suas credenciais para autenticação ou navegue para a tela de criação de conta.

#### **Estrutura de Layout:**
-   Um `AnchorPane` principal com fundo verde.
-   Um `AnchorPane` central branco e com bordas arredondadas para conter o formulário.
-   Um `VBox` dentro do painel branco para organizar verticalmente os campos de e-mail, senha e os botões.

#### **Componentes Chave (`fx:id`):**
-   `usernameField` (TextField): Campo para o usuário inserir o e-mail.
-   `passwordField` (PasswordField): Campo seguro para a senha.
-   `loginButton` (Button): Botão "Entrar" (`onAction="#handleLoginButtonAction"`).
-   `createAccountButton` (Button): Botão "Criar conta" (`onAction="#handleCreateAccountButtonAction"`).

#### **Controlador Associado:**
-   `br.edu.ifpb.lojavirtual.controller.LoginController`

---

### **`CadastroView.fxml`**

Esta view representa a interface gráfica para o registro de um novo usuário. O layout é similar ao da tela de login, focado na coleta de dados.

#### **Estrutura de Layout:**
-   `AnchorPane` principal com um painel central branco para o formulário.
-   `VBox` interno para organizar verticalmente os campos de nome, e-mail, senha e os botões.

#### **Componentes Chave (`fx:id`):**
-   `nameField` (TextField): Campo para o nome completo.
-   `emailField` (TextField): Campo para o e-mail.
-   `passwordField` (PasswordField): Campo para a senha.
-   `registerButton` (Button): Botão "Criar conta" (`onAction="#handleRegisterButtonAction"`).
-   `backToLoginButton` (Button): Botão "Voltar ao Login" (`onAction="#handleBackToLoginButtonAction"`).

#### **Controlador Associado:**
-   `br.edu.ifpb.lojavirtual.controller.CadastroController`

---

### **`AdminView.fxml`**

Esta view representa a interface principal para o usuário administrador. Ela é projetada para o gerenciamento completo do catálogo de produtos.

#### **Estrutura de Layout:**
-   `AnchorPane` como contêiner raiz.
-   Um `HBox` no topo para a barra de busca e o botão "Adicionar Produto".
-   Um `ScrollPane` contendo um `HBox` (`categoryHBox`) para a barra de filtros de categoria, que é populada dinamicamente.
-   Um `ScrollPane` principal contendo um `TilePane` (`productTilePane`), que exibe os cards dos produtos em um layout de grade.

#### **Componentes Chave (`fx:id`):**
-   `searchTextField` (TextField): Campo para pesquisa de produtos.
-   `addProductButton` (Button): Botão "Adicionar Produto" (`onAction="#handleAddProduct"`).
-   `categoryHBox` (HBox): Contêiner para os botões de categoria.
-   `productTilePane` (TilePane): Painel de grade para os cards de produtos.

#### **Controlador Associado:**
-   `br.edu.ifpb.lojavirtual.controller.AdminController`

---

### **`ProdutosView.fxml`**

Esta view representa a vitrine da loja para o cliente. O layout é similar ao da tela de admin, mas focado na experiência de compra.

#### **Estrutura de Layout:**
-   `AnchorPane` como contêiner raiz.
-   Um `AnchorPane` central para a barra de busca.
-   Botões de ícone para Perfil, Histórico e Carrinho posicionados nos cantos.
-   `ScrollPane` com um `HBox` (`categoryHBox`) para os filtros de categoria.
-   `ScrollPane` principal com um `TilePane` (`productTilePane`) para os cards de produtos.

#### **Componentes Chave (`fx:id`):**
-   `profileButton` (Button): Botão de Perfil.
-   `historyButton` (Button): Botão de Histórico de Compras (`onAction="#handleHistoryButtonAction"`).
-   `cartButton` (Button): Botão do Carrinho de Compras (`onAction="#handleCartButtonAction"`).
-   `searchTextField` (TextField): Campo de pesquisa.
-   `categoryHBox` (HBox): Contêiner dos botões de categoria.
-   `productTilePane` (TilePane): Painel de grade para os produtos.

#### **Controlador Associado:**
-   `br.edu.ifpb.lojavirtual.controller.ProdutosController`

---

### **`CadastrarProdutoView.fxml`**

Esta view representa o formulário para criar um novo produto ou editar um existente. É projetada para ser usada como um modal.

#### **Estrutura de Layout:**
-   `VBox` como contêiner raiz, que organiza o formulário verticalmente.
-   `HBox` para cada linha do formulário (ex: "Nome:" + TextField).

#### **Componentes Chave (`fx:id`):**
-   `nomeTextField` (TextField): Campo para o nome do produto.
-   `categoriaComboBox` (ComboBox): Menu de seleção para a categoria.
-   `imagemTextField` (TextField): Campo de texto (não editável) para exibir o nome do arquivo de imagem.
-   `procurarImagemButton` (Button): Botão para abrir o seletor de arquivos (`onAction="#handleProcurarImagem"`).
-   `quantidadeTextField` (TextField): Campo para a quantidade em estoque.
-   `descricaoTextField` (TextField): Campo para a descrição.
-   `precoTextField` (TextField): Campo para o preço.
-   `finalizarCadastroButton` (Button): Botão principal (`onAction="#handleFinalizarCadastro"`).

#### **Controlador Associado:**
-   `br.edu.ifpb.lojavirtual.controller.CadastrarProdutoController`

---

### **`CarrinhoView.fxml`**

Esta view representa a tela do carrinho de compras. Possui um layout de duas colunas, com os itens à esquerda e o resumo/entrega à direita.

#### **Estrutura de Layout:**
-   `AnchorPane` como contêiner raiz.
-   Um `ScrollPane` à esquerda, contendo um `VBox` (`itensCarrinhoVBox`) para listar os produtos do carrinho.
-   Um `VBox` à direita para o "RESUMO DO PEDIDO" e "INFORMAÇÕES DE ENTREGA".

#### **Componentes Chave (`fx:id`):**
-   `limparCarrinhoButton` (Button): Botão para remover todos os produtos.
-   `itensCarrinhoVBox` (VBox): Onde os cards dos itens são adicionados dinamicamente.
-   `subtotalLabel`, `freteLabel`, `totalLabel` (Label): Rótulos para o resumo financeiro.
-   `cepField`, `ruaField`, etc. (TextField): Campos para o endereço de entrega.
-   `pagamentoButton` (Button): Botão "Ir para o Pagamento" (`onAction="#handleIrParaPagamento"`).
-   `continuarComprandoButton` (Button): Botão para voltar à loja.

#### **Controlador Associado:**
-   `br.edu.ifpb.lojavirtual.controller.CarrinhoController`

---

### **`PagamentoView.fxml`**

Esta view representa a etapa final da compra. O layout é centrado e dividido em duas seções principais: opções de pagamento e resumo do pedido.

#### **Estrutura de Layout:**
-   `AnchorPane` como contêiner raiz, com um `VBox` centralizador.
-   Um `HBox` principal que divide a tela em duas `VBox`:
    -   `paymentOptionsVBox` (VBox): À esquerda, para as opções de pagamento.
    -   `resumoVBox` (VBox): À direita, para o resumo final.

#### **Componentes Chave (`fx:id`):**
-   `opcoesPagamentoHBox` (HBox): Onde os `ToggleButtons` para PIX e Boleto são adicionados.
-   `painelMetodoPagamento` (StackPane): Painel onde a interface visual do método de pagamento (ex: QR Code) é exibida.
-   `totalLabel` (Label): Exibe o valor total a ser pago.
-   `confirmarPagamentoButton` (Button): Botão que finaliza a compra (`onAction="#handleConfirmarPagamento"`).
-   `processamentoBox` (VBox): Contêiner (inicialmente invisível) para mostrar um indicador de progresso.

#### **Controlador Associado:**
-   `br.edu.ifpb.lojavirtual.controller.PagamentoController`

---

### **`HistoricoView.fxml`**

Esta view exibe o histórico de compras do usuário. Possui um layout limpo e focado na listagem dos pedidos.

#### **Estrutura de Layout:**
-   `VBox` como contêiner raiz.
-   Um `HBox` no topo para o título e o botão "Continuar Comprando".
-   Um `VBox` principal com fundo cinza claro, contendo outro `VBox` branco para abrigar a lista de pedidos.

#### **Componentes Chave (`fx:id`):**
-   `tituloListaLabel` (Label): Título da página, que pode mudar se o usuário não tiver compras.
-   `pedidosContainerVBox` (VBox): Contêiner vertical onde os cards de cada pedido são adicionados dinamicamente.
-   (O botão de voltar não tem `fx:id`, mas tem `onAction="#handleVoltar"`)

#### **Controlador Associado:**
-   `br.edu.ifpb.lojavirtual.controller.HistoricoController`