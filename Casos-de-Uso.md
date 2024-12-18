# Cadastro de Usuário
  
  ## **Atores:**
- Usuário (Pessoa que deseja se cadastrar no sistema)
- Sistema da Biblioteca


## **Descrição:**
O usuário se cadastra no sistema da biblioteca para poder acessar os serviços disponíveis, como empréstimo e devolução de livros.


## **Fluxo de Eventos Principal**

  1. O usuário informa os dados necessários para o cadastro:
     - Nome completo;
     - CPF;
     - Data de nascimento;
     - Endereço completo;
     - Telefone de contato;
     - E-mail;
     - Nome de usuário (login);
     - Senha.

  2. O sistema valida os dados fornecidos.
  3. O sistema verifica se o CPF ou o e-mail já estão cadastrados.
  4. O sistema cria o registro do usuário na base de dados da biblioteca.
  5. O sistema confirma o cadastro com uma mensagem de sucesso.
  6. O sistema envia um e-mail de boas-vindas ao usuário, informando os detalhes do cadastro.

  ## **Fluxo de Eventos Secundários**

  - **No passo 2**, se algum dos dados informados for inválido ou estiver em branco, o sistema informa ao usuário sobre o erro e retorna ao passo 1 do fluxo principal.
  
  - **No passo 3**, se o CPF ou o e-mail já estiver cadastrado no sistema, o sistema informa que o usuário já existe e solicita que sejam fornecidos dados diferentes.

  - **Em qualquer momento**, o usuário pode cancelar a operação de cadastro.

  ## **Exceções**

  - Se ocorrer algum erro de comunicação com o servidor durante o cadastro, o sistema informa o usuário sobre o problema e permite tentar novamente mais tarde.

  ## **Resultado Esperado**

  - O usuário é cadastrado com sucesso no sistema da biblioteca e está apto a realizar operações como empréstimo e devolução de livros.

  ## Diagrama Sequencial

  ## Diagrama de classe 

  ## Organização em pacotes

  ## Arquitetura da aplicação
--- 

# Caso de Uso: Buscar Livro

## Nome do Caso de Uso
Buscar Livro

## Ator Principal
Usuário (Aluno, Professor ou outro público autorizado)

## Descrição
Permite ao usuário pesquisar o título de um livro no sistema da biblioteca. O sistema verifica a existência do livro no catálogo e informa sua disponibilidade (se está emprestado ou disponível para retirada).

## Fluxo de Eventos Principal

1. O usuário informa o título do livro que deseja buscar no sistema.
2. O sistema verifica o catálogo de livros da biblioteca.
3. O sistema exibe ao usuário uma lista de resultados com os seguintes dados:
   - Título;
   - Autor(es);
   - Ano de publicação;
   - Status de disponibilidade (disponível ou emprestado).
4. Caso o livro esteja disponível, o sistema permite que o usuário visualize mais detalhes sobre ele ou inicie o processo de reserva/retirada.
5. Caso o livro não esteja disponível, o sistema permite que o usuário:
   - Cadastre-se em uma fila de espera para o livro;
   - Receba uma notificação quando o livro estiver disponível.
6. O sistema registra a consulta do usuário no histórico de buscas.

## Fluxos Secundários

### Fluxo Secundário 1: Nenhum Livro Encontrado
- No passo 3 do fluxo principal, se nenhum livro correspondente ao título informado for encontrado:
  1. O sistema exibe uma mensagem ao usuário indicando que não há livros disponíveis com o título pesquisado.
  2. Permite que o usuário refine ou faça uma nova pesquisa.

### Fluxo Secundário 2: Pesquisa por Palavras-chave
- O usuário pode, opcionalmente, realizar a busca utilizando palavras-chave (ex.: autor, gênero, parte do título). 
  1. O sistema exibe os resultados que mais se aproximam dos critérios informados.

### Fluxo Secundário 3: Cancelamento da Operação
- Em qualquer momento antes da exibição dos resultados, o usuário pode cancelar a operação.
  - O sistema interrompe a busca e retorna à tela principal.

## Pré-condições
- O usuário deve estar autenticado no sistema para realizar a pesquisa.
- O catálogo de livros da biblioteca deve estar atualizado.

## Pós-condições
- O sistema exibe as informações solicitadas ou informa que o livro não foi encontrado.
- A consulta é registrada no histórico de buscas do usuário.

## Extensões e Melhorias Futuras
- Permitir busca por código de barras ou ISBN.
- Implementar filtros avançados (ex.: idioma, ano de publicação, tipo de mídia).
- Adicionar sugestões de títulos relacionados à busca realizada.

--- 

# Realizar Empréstimo

  **Ator Principal:** Usuário (cliente da biblioteca)  
  **Ator Secundário:** Bibliotecário  
  **Objetivo:** Permitir que um usuário realize o empréstimo de um livro da biblioteca.

  ## Fluxo de Eventos Principal

  1. **O usuário solicita o empréstimo de um livros:**
     - Fornece seu identificador (número de matrícula ou CPF).
     - Informa os títulos ou códigos dos livros desejados.

  2. **O sistema verifica se o usuário está apto para realizar empréstimos:**
     - Verifica possíveis restrições (empréstimos vencidos, multas pendentes, etc.).

  3. **O sistema verifica se os livros solicitados estão disponíveis para empréstimo.**

  4. **O sistema registra a solicitação de empréstimo:**
     - Associa o usuário aos livros emprestados.
     - Define a data de devolução conforme a política da biblioteca.
     - Define o status para **"Aguardando Confirmação"**.

  5. **O bibliotecário confirma o empréstimo.**

  6. **O sistema atualiza o status do empréstimo para "Confirmado".**

  7. **O sistema emite um comprovante de empréstimo para o usuário contendo:**
     - Identificador do usuário.
     - Dados dos livros emprestados (títulos e códigos).
     - Data de empréstimo e data de devolução prevista.


  ## Fluxo de Eventos Secundário

  - **No Passo 2:**  
    Se o usuário tiver restrições (por exemplo, empréstimos atrasados ou multas pendentes), o sistema informa o problema e cancela a operação.

  - **No Passo 3:**  
    Se algum dos livros solicitados não estiver disponível, o sistema informa quais livros estão indisponíveis e retorna ao Passo 1 para que o usuário possa modificar sua solicitação. Um livro será considerado disponível quando a quantidade de empréstimos realizados para esse livro for inferior a quantidade de exemplares. Ex: Foram realizados 2 empréstimos desse mesmo livro e ele possui 3 exemplares, nesse caso o livro estará disponível para mais um empréstimo

  - **No Passo 6:**  
    Se ocorrer um erro de atualização do status do empréstimo, o sistema informa ao bibliotecário.

  - **A Qualquer Momento:**  
    O usuário pode cancelar a solicitação de empréstimo antes da confirmação final.


  ## Exceções

  - **Erro de Comunicação com o Sistema:**  
    Se houver falha no sistema no momento do registro, a operação é abortada e o usuário é informado.

  - **Livro Reservado:**  
    Se o livro estiver reservado para outro usuário, ele não poderá ser emprestado.


  ## Diagrama Sequencial

  ## Diagrama de classe 

  ## Organização em pacotes

  ## Arquitetura da aplicação

--- 

# Cadastrar Novo Livro

  **Ator Principal:** Bibliotecário  
  **Objetivo:** Permitir que um bibliotecário registre novos livros no sistema da biblioteca para que estejam disponíveis para empréstimo.

  ## Fluxo de Eventos Principal

  1. **O bibliotecário solicita o cadastro de um novo livro:**
     - Fornece os dados do livro, como:
       - **Título**
       - **Autor(es)**
       - **Gênero**
       - **Editora**
       - **Ano de publicação**
       - **Código ISBN**
       - **Número de exemplares disponíveis**

  2. **O sistema valida os dados fornecidos:**
     - Verifica se todos os campos obrigatórios foram preenchidos corretamente.

  3. **O sistema verifica se o livro já está cadastrado:**
     - Compara o código ISBN fornecido com os registros existentes.

  4. **O sistema registra o novo livro no banco de dados:**
     - Associa os detalhes fornecidos ao registro do livro.

  5. **O sistema confirma o cadastro do livro:**
     - Atualiza o catálogo de livros disponíveis.

  6. **O sistema emite uma confirmação do cadastro, contendo:**
     - Identificador único do livro.
     - Título, autor e demais informações fornecidas.
     - Número de exemplares disponíveis.

  ## Fluxo de Eventos Secundário

  - **No Passo 2:**  
    Se algum campo obrigatório estiver em branco ou com dados inválidos, o sistema informa o bibliotecário e solicita a correção dos dados.

  - **No Passo 3:**  
    Se o livro já estiver cadastrado (ISBN duplicado), o sistema informa o bibliotecário e cancela a operação, oferecendo a opção de atualizar os dados existentes.

  - **No Passo 4:**  
    Se ocorrer um erro ao registrar o livro no banco de dados, o sistema informa o bibliotecário e cancela o cadastro.

  - **A Qualquer Momento:**  
    O bibliotecário pode cancelar a operação de cadastro antes da confirmação final.


  ## Exceções

  - **Erro de Comunicação com o Sistema:**  
    Se houver falha no sistema no momento do registro, a operação é abortada e o bibliotecário é informado.


  ## Diagrama Sequencial

  ## Diagrama de classe 

  ## Organização em pacotes

  ## Arquitetura da aplicação
--- 

# Registrar Devolução

  Descrição do caso de uso 

  ## Diagrama Sequencial

  ## Diagrama de classe 

  ## Organização em pacotes

  ## Arquitetura da aplicação
--- 