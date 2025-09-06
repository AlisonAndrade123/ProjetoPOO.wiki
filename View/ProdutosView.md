# View: `ProdutosView.fxml`

Esta view representa a interface gráfica principal para o **cliente**. É a vitrine da loja, onde os produtos disponíveis são exibidos para navegação e compra.

### **Controlador Associado:**
`br.edu.ifpb.lojavirtual.controller.ProdutosController`

### **Estrutura de Layout:**
A view utiliza um `AnchorPane` como contêiner raiz, organizando a tela da seguinte forma:
-   Botões de ícone para Perfil, Histórico e Carrinho posicionados no topo.
-   Uma barra de busca centralizada no cabeçalho.
-   Um `ScrollPane` horizontal para a barra de filtros de categoria.
-   Um `ScrollPane` vertical principal contendo um `TilePane` para a exibição dos produtos.

### **Componentes Chave (`fx:id`):**

-   **`profileButton` (Button):**
    -   **Descrição:** Botão de perfil do usuário. Atualmente, exibe uma mensagem de funcionalidade não implementada.
    -   **Ação (`onAction`):** Chama o método `handleProfileButtonAction()`.

-   **`historyButton` (Button):**
    -   **Descrição:** Botão com ícone que navega para a tela de histórico de compras do cliente.
    -   **Ação (`onAction`):** Chama o método `handleHistoryButtonAction()`.

-   **`cartButton` (Button):**
    -   **Descrição:** Botão com ícone que navega para a tela do carrinho de compras.
    -   **Ação (`onAction`):** Chama o método `handleCartButtonAction()`.

-   **`searchTextField` (TextField):**
    -   **Descrição:** Campo de texto para o cliente pesquisar produtos.
    -   **Ação:** Um *listener* no `ProdutosController` detecta mudanças e filtra os produtos em tempo real.

-   **`categoryHBox` (HBox):**
    -   **Descrição:** Contêiner para os botões de filtro de categoria, populado dinamicamente.

-   **`productTilePane` (TilePane):**
    -   **Descrição:** Painel de grade que exibe os cards dos produtos disponíveis para compra.

### **Métodos de Ação (`onAction`):**

-   **`handleHistoryButtonAction()`:**
    -   **Componente:** `historyButton`.
    -   **Descrição:** Navega para a `HistoricoView.fxml` através do `NavigationManager`.

-   **`handleCartButtonAction()`:**
    -   **Componente:** `cartButton`.
    -   **Descrição:** Navega para a `CarrinhoView.fxml` através do `NavigationManager`.