# View: `LoginView.fxml`

Esta view representa a **porta de entrada** da aplicação. É a primeira tela que o usuário vê, responsável pela autenticação. Seu design é focado na simplicidade e clareza, oferecendo as opções de entrar no sistema ou navegar para a tela de criação de conta.

### **Controlador Associado:**
`br.edu.ifpb.lojavirtual.controller.LoginController`

### **Estrutura de Layout:**
-   `AnchorPane` como contêiner raiz, com o fundo verde padrão da aplicação.
-   Um `AnchorPane` central com fundo branco e bordas arredondadas, que serve como o painel principal do formulário, criando um contraste visual claro.
-   Um `VBox` dentro do painel branco para organizar verticalmente os rótulos, campos de texto e os botões de ação, garantindo um layout limpo e centralizado.

### **Componentes Chave (`fx:id`):**

-   **`usernameField` (TextField):**
    -   **Descrição:** Campo de texto para o usuário inserir seu e-mail de login.

-   **`passwordField` (PasswordField):**
    -   **Descrição:** Campo de texto seguro (que mascara a digitação) para o usuário inserir sua senha.

-   **`loginButton` (Button):**
    -   **Descrição:** Botão principal "Entrar".
    -   **Ação (`onAction`):** Chama o método `handleLoginButtonAction()` no `LoginController`. Este método coleta as credenciais, as envia para o `AuthService` para validação e, em caso de sucesso, navega para a tela apropriada (`AdminView` ou `ProdutosView`).

-   **`createAccountButton` (Button):**
    -   **Descrição:** Botão "Criar conta".
    -   **Ação (`onAction`):** Chama o método `handleCreateAccountButtonAction()`, que utiliza o `NavigationManager` para levar o usuário à tela de `CadastroView.fxml`.

### **Observações:**
-   **Delegação de Lógica:** A view é completamente passiva. Toda a lógica de autenticação é delegada ao `LoginController`, que por sua vez a delega ao `AuthService`, seguindo os princípios da Arquitetura em Camadas.
-   **Navegação Centralizada:** As transições para outras telas (Admin, Produtos, Cadastro) são gerenciadas exclusivamente pelo `NavigationManager`, mantendo o `LoginController` focado apenas na lógica de autenticação.