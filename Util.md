# Util

O pacote `util` abriga classes de suporte e funcionalidades transversais que são utilizadas por várias outras partes da aplicação. São ferramentas e gerenciadores que não se encaixam diretamente em nenhuma das outras camadas (Controller, Service, DAO, Model), mas que são essenciais para o funcionamento do sistema.

---
## `NavigationManager`
Esta classe implementa o padrão **Singleton** e atua como o cérebro da navegação da aplicação. Ela é responsável por carregar as telas (arquivos FXML) e trocar as cenas na janela principal (`Stage`), centralizando toda a lógica de transição em um único ponto.

### Atributos:
-   `instance` (NavigationManager): A única instância estática da classe.
-   `primaryStage` (Stage): A referência para a janela principal da aplicação.
-   `usuarioLogado` (Usuario): Armazena o usuário que está atualmente logado.

### Métodos:
**`getInstance()`**:
-   **Descrição:** Retorna a única instância do `NavigationManager`.
-   **Parâmetros:** Nenhum.

**`navigateTo(String fxmlPath, String title)`**:
-   **Descrição:** Carrega um FXML, obtém seu controlador, realiza a injeção de dependências e define a nova cena na `primaryStage`.
-   **Parâmetros:** `fxmlPath` (String), `title` (String).

---
## `CarrinhoManager`
Esta classe também implementa o padrão **Singleton** e é responsável por gerenciar o estado do carrinho de compras do usuário. Por ser um Singleton, o carrinho persiste enquanto o usuário navega entre as diferentes telas.

### Atributos:
-   `instance` (CarrinhoManager): A única instância estática da classe.
-   `itens` (Map<Produto, Integer>): Um mapa que armazena os produtos no carrinho e suas respectivas quantidades.

### Métodos:
**`adicionarProduto(Produto produto)`**:
-   **Descrição:** Adiciona um produto ao carrinho. Se o produto já existir, incrementa sua quantidade.
-   **Parâmetros:** `produto` (Produto).

**`calcularTotal()`**:
-   **Descrição:** Itera sobre os itens do mapa para calcular o valor total do carrinho.
-   **Parâmetros:** Nenhum.

**`limparCarrinho()`**:
-   **Descrição:** Esvazia o carrinho, geralmente chamado após a finalização de uma compra.
-   **Parâmetros:** Nenhum.

---
## `DatabaseManager`
Esta classe funciona como uma utilitária e **Factory** para o acesso ao banco de dados. Ela centraliza a configuração da conexão e a inicialização da estrutura do banco.

### Métodos:
**`getConnection()`**:
-   **Descrição:** (Método estático) Cria e retorna uma nova conexão JDBC com o banco de dados SQLite (`loja_virtual.db`).
-   **Parâmetros:** Nenhum.

**`initializeDatabase()`**:
-   **Descrição:** (Método estático) Executado no início da aplicação. Contém as queries `CREATE TABLE IF NOT EXISTS` para todas as tabelas do sistema, garantindo que a estrutura do banco esteja correta.
-   **Parâmetros:** Nenhum.

---
## `CategoriasUtil`
Uma classe utilitária que serve como uma "fonte da verdade" centralizada para as categorias de produtos.

### Atributos:
-   `CATEGORIAS` (List<String>): Uma lista `private static final` que contém todas as categorias de produtos disponíveis na loja.

### Métodos:
**`getCategorias()`**:
-   **Descrição:** (Método estático) Retorna a lista imutável de categorias. É usado pelos `Controllers` para popular os filtros de categoria dinamicamente, garantindo consistência em toda a aplicação.
-   **Parâmetros:** Nenhum.

---
## `GeradorNotaFiscalPDF`
Uma classe utilitária responsável por converter um objeto `NotaFiscal` em um documento PDF formatado e por tentar abrir o arquivo gerado no sistema do usuário.

### Atributos:
-   `FONTE_TITULO`, `FONTE_CABECALHO`, etc.: Constantes `private static final` que definem as fontes a serem usadas no documento PDF para garantir um estilo consistente.

### Métodos:
**`gerarPdf(NotaFiscal notaFiscal)`**:
-   **Descrição:** (Método estático) Recebe um objeto `NotaFiscal` e gera um arquivo PDF correspondente.
    1.  Cria um diretório `notas_fiscais` na Área de Trabalho do usuário.
    2.  Usa a biblioteca **OpenPDF (com.lowagie.text)** para construir o documento.
    3.  Adiciona seções formatadas como título, dados do cliente, endereço de entrega e uma tabela com os produtos comprados.
    4.  Finaliza o documento com o valor total da compra.
-   **Parâmetros:** `notaFiscal` (NotaFiscal).
-   **Retorno:** O `File` do PDF gerado.
-   **Exceções:** Lança `IOException` se houver um erro durante a criação do arquivo.

**`abrirPdf(File arquivoPdf)`**:
-   **Descrição:** (Método estático) Tenta abrir o arquivo PDF gerado usando o aplicativo padrão do sistema operacional.
    -   Utiliza `java.awt.Desktop` para a operação.
    -   Executa a operação em uma **nova Thread** para não bloquear a interface gráfica do JavaFX.
    -   Usa `Platform.runLater` para exibir alertas na thread da UI caso a abertura falhe ou não seja suportada.
-   **Parâmetros:** `arquivoPdf` (File).

---
## `AppException`
Uma classe de exceção personalizada que herda de `Exception`.

### Propósito:
-   **Descrição:** É usada para sinalizar erros de **lógica de negócio** (ex: "E-mail já cadastrado."). Isso permite que o `Controller` capture essa exceção específica e exiba uma mensagem de erro amigável para o usuário, em vez de um erro técnico genérico.