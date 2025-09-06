### Tratamento de Erro na Autenticação

![Captura_de_tela_de_2025-08-15_08-23-17](../uploads/4d97d22a4bf0c482f57f252825fd94c4/Captura_de_tela_de_2025-08-15_08-23-17.png)

> Esta imagem demonstra a funcionalidade de tratamento de erros do sistema durante o processo de login. Quando um usuário insere credenciais inválidas (um e-mail não cadastrado ou uma senha incorreta), a aplicação não falha, mas sim exibe uma janela de alerta (`Alert`) informativa. A mensagem "E-mail ou senha inválidos" orienta o usuário de forma clara, melhorando a usabilidade e a segurança ao não especificar qual dos campos está incorreto. Esta validação é realizada na camada de serviço (`AuthService`), que lança uma exceção tratada pelo `LoginController` para exibir o feedback visual.