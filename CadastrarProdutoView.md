# View: `CadastrarProdutoView.fxml`

Esta view representa a interface do formulário usado tanto para **criar um novo produto** quanto para **editar um existente**. É uma tela modal, projetada para ser exibida sobre a `AdminView`.

### **Controlador Associado:**
`br.edu.ifpb.lojavirtual.controller.CadastrarProdutoController`

### **Estrutura de Layout:**
-   `VBox` como contêiner raiz, que organiza o formulário verticalmente e o centraliza.
-   `HBox` para cada linha do formulário, contendo um `Label` e um `TextField`/`ComboBox`.

### **Componentes Chave (`fx:id`):**

-   `nomeTextField` (TextField): Campo para o nome do produto.
-   `categoriaComboBox` (ComboBox): Menu de seleção para a categoria do produto.
-   `imagemTextField` (TextField): Campo não editável que exibe o nome do arquivo de imagem selecionado.
-   `procurarImagemButton` (Button): Abre um seletor de arquivos (`FileChooser`) para a imagem do produto.
-   `quantidadeTextField` (TextField): Campo numérico para a quantidade em estoque.
-   `descricaoTextField` (TextField): Campo de texto para a descrição do produto.
-   `precoTextField` (TextField): Campo numérico para o preço.
-   `finalizarCadastroButton` (Button): Botão principal de submissão do formulário.

### **Métodos de Ação (`onAction`):**

-   **`handleProcurarImagem()`:**
    -   **Componente:** `procurarImagemButton`.
    -   **Descrição:** Abre uma janela do sistema para que o administrador selecione um arquivo de imagem.

-   **`handleFinalizarCadastro()`:**
    -   **Componente:** `finalizarCadastroButton`.
    -   **Descrição:** Coleta todos os dados dos campos, valida as informações e chama o método apropriado no `ProdutoDAO` (`save` ou `update`). O texto deste botão muda dinamicamente para "Finalizar Cadastro" ou "Salvar Alterações".