# View: `CadastroView.fxml`

Esta view representa a interface gráfica para o **registro de um novo usuário** no sistema. O layout é limpo e focado na coleta segura das informações necessárias para a criação de uma nova conta.

### **Controlador Associado:**
`br.edu.ifpb.lojavirtual.controller.CadastroController`

### **Estrutura de Layout:**
-   `AnchorPane` como contêiner raiz, com um fundo verde padrão da aplicação.
-   Um `AnchorPane` central com fundo branco e bordas arredondadas, que serve como o painel principal do formulário.
-   Um `VBox` dentro do painel branco para organizar verticalmente os rótulos (`Label`), campos de texto (`TextField`, `PasswordField`) e os botões de ação, garantindo um layout limpo e alinhado.

### **Componentes Chave (`fx:id`):**

-   **`nameField` (TextField):**
    -   **Descrição:** Campo de texto para o usuário inserir seu nome completo.

-   **`emailField` (TextField):**
    -   **Descrição:** Campo de texto para o e-mail do novo usuário, que também servirá como seu nome de login.

-   **`passwordField` (PasswordField):**
    -   **Descrição:** Campo de texto seguro (que mascara os caracteres) para o usuário definir sua senha.

-   **`registerButton` (Button):**
    -   **Descrição:** Botão principal "Criar conta".
    -   **Ação (`onAction`):** Chama o método `handleRegisterButtonAction()` no `CadastroController`, que coleta os dados, os valida e os envia para o `AuthService` para criar o novo usuário no banco de dados.

-   **`backToLoginButton` (Button):**
    -   **Descrição:** Botão "Voltar ao Login".
    -   **Ação (`onAction`):** Chama o método `handleBackToLoginButtonAction()`, que utiliza o `NavigationManager` para retornar o usuário à tela de `LoginView.fxml`.

### **Observações:**
-   **Validação:** A lógica de validação (ex: verificar se os campos estão preenchidos, se o e-mail é válido, se a senha é forte) é delegada ao `CadastroController` e ao `AuthService`.
-   **Navegação:** A transição de e para esta tela é gerenciada exclusivamente pelo `NavigationManager`, mantendo o controlador focado apenas na lógica da própria tela.