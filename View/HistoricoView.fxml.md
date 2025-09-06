# View: `HistoricoView.fxml`

Esta view exibe o **histórico de compras** do cliente. Apresenta um layout limpo, focado na listagem de todos os pedidos anteriores realizados pelo usuário logado.

### **Controlador Associado:**
`br.edu.ifpb.lojavirtual.controller.HistoricoController`

### **Estrutura de Layout:**
-   `VBox` como contêiner raiz.
-   Um `HBox` no topo para o título da página e o botão "Continuar Comprando".
-   Um `VBox` principal com fundo cinza claro, contendo outro `VBox` branco para abrigar o contêiner dos pedidos.
-   Um `ScrollPane` para garantir a rolagem caso o número de pedidos seja grande.

### **Componentes Chave (`fx:id`):**

-   `tituloListaLabel` (Label): Título da página.
-   `pedidosContainerVBox` (VBox): Contêiner vertical onde os cards de cada pedido anterior são adicionados dinamicamente.
-   (O botão de voltar não tem `fx:id`, mas tem `onAction="#handleVoltar"`)

### **Métodos de Ação (`onAction`):**

-   **`handleVoltar()`:**
    -   **Componente:** Botão "Continuar Comprando".
    -   **Descrição:** Utiliza o `NavigationManager` para retornar o usuário à tela principal de produtos (`ProdutosView.fxml`).