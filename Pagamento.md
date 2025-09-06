# Pagamento

Este pacote implementa a funcionalidade de seleção de métodos de pagamento utilizando o **Padrão de Design Strategy**. A abordagem permite que novos métodos de pagamento sejam adicionados ao sistema no futuro com o mínimo de alteração no código existente, tornando a aplicação flexível e extensível.

---
## `MetodoPagamento` (Interface)
Esta interface define o "contrato" ou a estrutura que toda classe de método de pagamento deve seguir. Ela garante que o `PagamentoController` possa tratar diferentes formas de pagamento de maneira uniforme, sem precisar saber os detalhes específicos de cada uma.

### Métodos:
**`getNome()`**:
-   **Descrição:** Retorna o nome do método de pagamento como uma `String` (ex: "PIX", "Boleto"). Este nome é usado para rotular os botões de seleção na interface do usuário.
-   **Parâmetros:** Nenhum.
-   **Retorno:** `String`.

**`gerarComponenteVisual()`**:
-   **Descrição:** Este é o coração do padrão Strategy. O método é responsável por construir e retornar o componente visual (`Node`) específico para o método de pagamento selecionado. Cada classe que implementa esta interface criará sua própria interface gráfica.
-   **Parâmetros:** Nenhum.
-   **Retorno:** `Node`: Um componente JavaFX (como um `VBox` ou `HBox`) contendo a interface para o método de pagamento.

---
## `PagamentoPix`
Uma implementação concreta da interface `MetodoPagamento` que fornece a interface e a lógica para um pagamento via PIX.

### Métodos:
**`getNome()`**:
-   **Descrição:** Retorna a string "PIX".
-   **Parâmetros:** Nenhum.

**`gerarComponenteVisual()`**:
-   **Descrição:** Constrói e retorna um `VBox` contendo os elementos visuais para a experiência de pagamento com PIX. A interface inclui:
    1.  Uma imagem de um QR Code (carregada de `resources/imagens/qr.jpeg`).
    2.  Um campo de texto (`TextField`) não editável com uma chave PIX "Copia e Cola" gerada aleatoriamente.
    3.  Um botão "Copiar" que, ao ser clicado, copia a chave PIX para a área de transferência do sistema e exibe um alerta de confirmação.
-   **Parâmetros:** Nenhum.
-   **Retorno:** Um `VBox` com a interface do PIX.

---
## `PagamentoBoleto`
Uma implementação concreta da interface `MetodoPagamento` que fornece a interface e a lógica para a geração (simulada) de um boleto bancário.

### Métodos:
**`getNome()`**:
-   **Descrição:** Retorna a string "Boleto".
-   **Parâmetros:** Nenhum.

**`gerarComponenteVisual()`**:
-   **Descrição:** Constrói e retorna um `VBox` contendo a interface para a geração de um boleto. A interface inclui:
    1.  Um texto de instrução para o usuário.
    2.  Um botão "Gerar e Visualizar Boleto".
    3.  Ao ser clicado, o botão exibe um `Alert` informando que o boleto foi gerado (em uma aplicação real, aqui ocorreria a geração de um PDF) e então se desabilita para evitar múltiplos cliques.
-   **Parâmetros:** Nenhum.
-   **Retorno:** Um `VBox` com a interface do Boleto.

### Observações:
-   **Extensibilidade:** Para adicionar um novo método de pagamento (ex: "Cartão de Crédito"), bastaria criar uma nova classe `PagamentoCartaoCredito` que implemente `MetodoPagamento` e adicioná-la à lista de métodos disponíveis no `PagamentoController`. Nenhuma outra parte do código precisaria ser alterada.