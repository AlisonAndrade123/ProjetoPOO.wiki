# View: `PagamentoView.fxml`

Esta view representa a etapa final do processo de compra. O layout é centrado e focado na seleção do método de pagamento e na confirmação final do pedido.

### **Controlador Associado:**
`br.edu.ifpb.lojavirtual.controller.PagamentoController`

### **Estrutura de Layout:**
-   `AnchorPane` como contêiner raiz, com um `VBox` centralizador.
-   Um `HBox` principal que divide a área central em duas seções:
    -   `paymentOptionsVBox` (VBox): À esquerda, para as opções de pagamento (PIX, Boleto).
    -   `resumoVBox` (VBox): À direita, para o resumo final do pedido.

### **Componentes Chave (`fx:id`):**

-   `opcoesPagamentoHBox` (HBox): Contêiner onde os `ToggleButtons` dos métodos de pagamento são adicionados dinamicamente.
-   `painelMetodoPagamento` (StackPane): Painel onde a interface visual específica do método selecionado (ex: QR Code do PIX) é exibida.
-   `totalLabel` (Label): Exibe o valor total a ser pago.
-   `confirmarPagamentoButton` (Button): Finaliza a compra.
-   `processamentoBox` (VBox): Contêiner (inicialmente invisível) para exibir um indicador de progresso.

### **Métodos de Ação (`onAction`):**

-   **`handleConfirmarPagamento()`:**
    -   **Componente:** `confirmarPagamentoButton`.
    -   **Descrição:** Realiza a ação final: salva o pedido no banco de dados, limpa o carrinho, exibe um alerta de sucesso e navega de volta para a tela de produtos.