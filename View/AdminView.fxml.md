# View: `AdminView.fxml`

Esta view representa a interface gráfica principal (GUI) para o usuário **administrador**. Ela serve como um painel de controle para o gerenciamento completo do catálogo de produtos, permitindo visualização, pesquisa, filtragem e acesso às funções de CRUD (Criar, Ler, Atualizar, Deletar).

### **Controlador Associado:**
`br.edu.ifpb.lojavirtual.controller.AdminController`

### **Estrutura de Layout:**
A view utiliza um `AnchorPane` como contêiner raiz, com os seguintes elementos principais:
-   Um `HBox` no topo contendo a barra de busca e o botão "Adicionar Produto".
-   Um `ScrollPane` horizontal contendo um `HBox` para os botões de filtro de categoria.
-   Um `ScrollPane` vertical que ocupa a maior parte da tela, contendo um `TilePane` para exibir os cards dos produtos em um layout de grade.

### **Componentes Chave (`fx:id`):**

-   **`searchTextField` (TextField):**
    -   **Descrição:** Campo de texto onde o administrador pode digitar termos para pesquisar produtos por nome ou descrição.
    -   **Ação:** Um *listener* no `AdminController` detecta mudanças neste campo e chama o método `filterProducts()` em tempo real.

-   **`addProductButton` (Button):**
    -   **Descrição:** Botão principal que inicia o fluxo para adicionar um novo produto ao catálogo.
    -   **Ação (`onAction`):** Chama o método `handleAddProduct()` no `AdminController`.

-   **`categoryHBox` (HBox):**
    -   **Descrição:** Contêiner horizontal para os botões de filtro de categoria.
    -   **Observação:** Este contêiner é populado dinamicamente pelo `AdminController` no método `criarBotoesDeCategoria()`. Os botões não são definidos estaticamente no FXML.

-   **`productTilePane` (TilePane):**
    -   **Descrição:** Painel principal que organiza os cards dos produtos em uma grade responsiva.
    -   **Observação:** O conteúdo deste painel (os cards) é gerado e adicionado dinamicamente pelo `AdminController` através do método `createProductCard()`.

### **Métodos de Ação (`onAction`):**

-   **`handleAddProduct()`:**
    -   **Componente:** `addProductButton` (Botão "Adicionar Produto").
    -   **Descrição:** Chamado quando o administrador clica para adicionar um novo produto. Ele utiliza o `NavigationManager` para carregar e exibir o `CadastrarProdutoView.fxml` como um modal.

### **Observações:**
-   **Dinamismo:** Grande parte desta view é dinâmica. Tanto os botões de categoria quanto os cards de produtos são criados e gerenciados via código no `AdminController`, tornando a interface flexível a mudanças no catálogo.
-   **Delegação:** A view delega toda a lógica de negócio (busca, filtragem, persistência) para o `AdminController`, que por sua vez interage com as camadas de `DAO`.