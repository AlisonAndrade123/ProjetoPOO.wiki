# View: `CarrinhoView.fxml`

Esta view representa a tela do **carrinho de compras**. Ela permite que o cliente revise os produtos que selecionou, gerencie as quantidades, insira informações de entrega e prossiga para o pagamento.

### **Controlador Associado:**
`br.edu.ifpb.lojavirtual.controller.CarrinhoController`

### **Estrutura de Layout:**
-   `AnchorPane` como contêiner raiz.
-   A tela é dividida em duas colunas principais:
    -   **Coluna Esquerda:** Um `ScrollPane` contendo um `VBox` (`itensCarrinhoVBox`) para listar os produtos adicionados.
    -   **Coluna Direita:** Um `VBox` fixo para o "RESUMO DO PEDIDO" e o formulário de "INFORMAÇÕES DE ENTREGA".

### **Componentes Chave (`fx:id`):**

-   `limparCarrinhoButton` (Button): Remove todos os produtos do carrinho.
-   `itensCarrinhoVBox` (VBox): O contêiner onde os cards de cada item do carrinho são adicionados dinamicamente.
-   `subtotalLabel`, `freteLabel`, `totalLabel` (Label): Exibem o resumo financeiro do pedido.
-   `cepField`, `ruaField`, `numeroField`, etc. (TextField): Campos para o endereço de entrega.
-   `pagamentoButton` (Button): Navega para a tela de pagamento.
-   `continuarComprandoButton` (Button): Retorna à tela de produtos.

### **Métodos de Ação (`onAction`):**

-   **`handleIrParaPagamento()`:**
    -   **Componente:** `pagamentoButton`.
    -   **Descrição:** Valida se os campos de entrega foram preenchidos e, em caso afirmativo, navega para a `PagamentoView.fxml`.