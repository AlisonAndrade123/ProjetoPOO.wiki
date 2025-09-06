# Camada Model (Entidades)

## 1. Responsabilidade Principal

A camada `Model` consiste em **POJOs (Plain Old Java Objects)** que representam as entidades de dados fundamentais do sistema de e-commerce. Essas classes são, essencialmente, "contêineres" de dados, contendo apenas campos privados, construtores, getters e setters. Elas não possuem lógica de negócio ou de acesso a dados e refletem a estrutura das tabelas no banco de dados.

Neste projeto, as entidades estão localizadas no pacote `br.edu.ifpb.lojavirtual.model`.

---

### `Usuario`

Esta classe representa a entidade **Usuario**, que armazena informações de um usuário do sistema, que pode ser tanto um cliente quanto um administrador.

#### **Atributos:**
-   `id` (int): Identificador único do usuário (gerado automaticamente pelo banco de dados).
-   `nome` (String): Nome completo do usuário.
-   `email` (String): Endereço de e-mail do usuário, utilizado para login (deve ser único).
-   `senha` (String): Senha de acesso do usuário.
-   `isAdmin` (boolean): Indica se o usuário possui privilégios de administrador.

#### **Construtores:**
-   `Usuario()`: Construtor padrão.
-   `Usuario(String nome, String email, String senha, boolean isAdmin)`: Construtor para novos usuários, sem ID.
-   `Usuario(int id, String nome, String email, String senha, boolean isAdmin)`: Construtor completo.

---

### `Produto`

Esta classe representa a entidade **Produto**, armazenando todas as informações sobre um item específico disponível para venda no catálogo da loja.

#### **Atributos:**
-   `id` (int): Identificador único do produto (gerado automaticamente).
-   `nome` (String): Nome de exibição do produto.
-   `descricao` (String): Texto descritivo com detalhes sobre o produto.
-   `preco` (double): Preço de venda atual do produto.
-   `quantidade` (int): Quantidade de unidades do produto disponíveis em estoque.
-   `categoria` (String): Categoria à qual o produto pertence (ex: "Teclado", "Monitor").
-   `nomeArquivoImagem` (String): O nome do arquivo de imagem associado ao produto (ex: `1678886400000_teclado.png`), que está armazenado na pasta `imagens_produtos`.

#### **Observações:**
-   **Imagem (Lazy Loading):** A classe possui um campo `transient Image image` e um método `getImage()` que carrega a imagem do disco apenas na primeira vez que é solicitada. Isso otimiza a performance ao carregar a lista de produtos. Se a imagem não for encontrada, ele carrega uma imagem `placeholder` padrão.

---

### `Pedido`

Esta classe representa a entidade **Pedido**, que armazena as informações gerais de uma compra realizada por um cliente. Ela serve como o "cabeçalho" de uma transação e é persistida no banco de dados.

#### **Atributos:**
-   `id` (int): Identificador único do pedido (gerado automaticamente).
-   `usuarioId` (int): A chave estrangeira que vincula este pedido a um `Usuario`.
-   `dataPedido` (String): A data e hora em que a compra foi finalizada.
-   `valorTotal` (double): O valor total consolidado da compra.
-   `itens` (List<PedidoItem>): Uma lista dos itens específicos que compõem este pedido. Este campo é usado durante a criação do pedido para salvar os itens na tabela `pedido_itens`.

---

### `PedidoItem`

Esta classe representa um **item específico dentro de um Pedido**. Ela detalha qual produto, em qual quantidade e por qual preço foi vendido em uma determinada compra.

#### **Atributos:**
-   `id` (int): Identificador único do item do pedido (gerado automaticamente).
-   `pedidoId` (int): A chave estrangeira que vincula este item a um `Pedido`.
-   `produto` (Produto): O objeto `Produto` que foi comprado.
-   `quantidade` (int): A quantidade de unidades deste produto compradas no pedido.
-   `precoUnitario` (double): O preço unitário do produto no **exato momento da compra**. Isso garante a integridade histórica dos dados do pedido.

---

### `Endereco`

Esta classe representa um **objeto de valor (Value Object)** que armazena as informações de entrega associadas a uma compra. É imutável.

#### **Atributos:**
-   `rua` (String): Nome da rua.
-   `numero` (String): Número do imóvel.
-   `complemento` (String): Complemento do endereço (opcional).
-   `bairro` (String): Nome do bairro.
-   `cidade` (String): Nome da cidade.
-   `estado` (String): Sigla do estado (UF).
-   `cep` (String): Código de Endereçamento Postal.

#### **Observações:**
-   **Imutabilidade:** Os campos são declarados como `final` e inicializados apenas no construtor. Isso significa que, uma vez criado, um objeto `Endereco` não pode ser alterado, o que aumenta a segurança e previsibilidade do código.
-   **Não-Entidade:** No escopo atual, esta classe não é persistida como uma tabela separada no banco de dados, mas seus dados são coletados e podem ser associados a uma `NotaFiscal`.

---

### `NotaFiscal`

Esta classe representa um **objeto de valor (Value Object)** que consolida as informações de um pedido concluído para a emissão de uma nota fiscal. É imutável.

#### **Atributos:**
-   `numero` (long): Número sequencial e único da nota fiscal, gerado automaticamente.
-   `dataEmissao` (LocalDateTime): A data e hora exatas da emissão da nota.
-   `valorTotal` (double): O valor total dos produtos.
-   `clienteNome` (String): O nome do cliente para quem a nota foi emitida.
-   `produtos` (List<Produto>): Uma lista dos produtos incluídos na nota.
-   `enderecoEntrega` (Endereco): O endereço de entrega da compra.

#### **Observações:**
-   **Gerador de ID:** Utiliza um `AtomicLong` estático para garantir que cada nota fiscal tenha um número único e sequencial, mesmo em ambientes com múltiplas threads.
-   **Imutabilidade:** Assim como `Endereco`, seus campos são `final` e inicializados no construtor.
-   **Escopo:** No escopo atual do projeto, esta classe serve como um modelo para uma futura implementação e não é persistida no banco de dados.