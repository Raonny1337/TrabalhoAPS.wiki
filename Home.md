# Sistema de Biblioteca - APS

Este projeto foi desenvolvido para atender aos requisitos de um sistema de biblioteca, onde os usuários podem solicitar o empréstimo de livros e os bibliotecários podem confirmar o empréstimo e cadastrar novos livros. A aplicação foi construída como uma aplicação de console utilizando Java.

## Funcionalidades

- **Usuário**:
  - Se cadastrar no sistema
  - Solicitar empréstimo de livros.
  - Fazer login no sistema.

- **Bibliotecário**:
  - Confirmar empréstimos solicitados.
  - Cadastrar novos livros na biblioteca.
  - Fazer login no sistema.


## Arquitetura da Aplicação

A arquitetura adotada para o desenvolvimento deste projeto segue o padrão **MVC (Model-View-Controller)**, separando claramente as responsabilidades da aplicação em três camadas principais:

- **Model**: Representa as entidades do sistema, como os livros e os empréstimos. 
- **View**: Responsável pela exibição de informações e permitindo que o usuário ou bibliotecário interajam com o sistema.
- **Controller**: Coordena a comunicação entre a View e o Model, recebendo as ações do usuário e realizando a lógica de controle.
- **Service**: Contém a lógica de serviço que conecta os Controllers com o Reposiotry e as regras de negócios específicas.
- **Repository**: A camada responsável por acessar os dados persistidos no banco de dados MySQL.

### Banco de Dados

O sistema está conectado a um banco de dados MySQL, onde as informações sobre livros, usuários e empréstimos são armazenadas. A conexão com o banco é feita utilizando JDBC.
