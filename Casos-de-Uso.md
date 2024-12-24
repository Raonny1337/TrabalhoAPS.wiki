
# Cadastro de Usuário
  
  **Ator Principal:** Usuário (Pessoa que deseja se cadastrar no sistema);     
  **Descrição:** O usuário se cadastra no sistema da biblioteca para poder acessar os serviços disponíveis, como empréstimo e devolução de livros.

## **Fluxo de Eventos Principal**

  1. O usuário informa os dados necessários para o cadastro:
   - Nome completo;
   - Matricula;
   - E-mail;
   - Senha.

  2. O sistema valida os dados fornecidos.
  3. O sistema verifica se o e-mail já estão cadastrados.
  4. O sistema cria o registro do usuário na base de dados da biblioteca.
  5. O sistema confirma o cadastro com uma mensagem de sucesso.

  ## **Fluxo de Eventos Secundários**

  - **No passo 2:**       
    Se algum dos dados informados for inválido ou estiver em branco, o sistema informa ao usuário sobre o erro e retorna ao passo 1 do fluxo principal.
  
  - **No passo 3:**      
    Se o CPF ou o e-mail já estiver cadastrado no sistema, o sistema informa que o usuário já existe e solicita que sejam fornecidos dados diferentes.

  - **Em qualquer momento:**       
    O usuário pode cancelar a operação de cadastro.

  ## **Exceções**

  - Se ocorrer algum erro de comunicação com o servidor durante o cadastro, o sistema informa o usuário sobre o problema e permite tentar novamente mais tarde.

 ## Pós-condições
  - O usuário é registrado no sistema e poderá realizar login.

  ## Diagrama de sequência

  ## Diagrama de classe 

  ## Organização em pacotes

  ## Arquitetura da aplicação

# Caso de Uso: Buscar Livro
**Ator Principal:** Usuário            
**Descrição:** Permite ao usuário pesquisar o título de um livro no sistema da biblioteca. O sistema verifica a existência do livro no catálogo e informa sua disponibilidade (se está emprestado ou disponível para retirada).

## Fluxo de Eventos Principal

1. O usuário informa o título do livro que deseja buscar no sistema.
2. O sistema verifica o catálogo de livros da biblioteca.
3. O sistema exibe ao usuário uma lista de resultados com os seguintes dados:
 - Título;
 - Autor(es);
 - Descrição
 - Número de exemplares disponíveis
 - Status de disponibilidade (disponível ou indisponível).
4. Caso o livro esteja disponível, o sistema permitirá que o usuário inicie o processo de solicitação de empréstimo.

## Fluxos Secundários

- **No passo 3**:  
   Se nenhum livro correspondente ao título informado for encontrado:
    - O sistema exibe uma mensagem ao usuário indicando que não há livros disponíveis com o título pesquisado.
    - Permite que o usuário refine ou faça uma nova pesquisa.

- Em qualquer momento antes da exibição dos resultados, o usuário pode cancelar a operação.
  - O sistema interrompe a busca e retorna à tela principal.

## Exceções 
-  Se ocorrer algum erro de comunicação com o servidor durante o cadastro, o sistema informa o usuário sobre o problema e permite tentar novamente mais tarde.

## Pré-Condições
- O usuário deve estar autenticado no sistema para realizar a pesquisa.

## Pós-condições
- O sistema exibe as informações solicitadas ou informa que o livro não foi encontrado.

## Diagrama de sequência
![Captura de tela 2024-12-24 112331](https://github.com/user-attachments/assets/97391421-98d3-41b9-bf94-014f6db17d35)
## Diagrama de classe 
![image](https://github.com/user-attachments/assets/1eb822d1-0daf-4e76-9c72-1e4b99a52f82)
## Organização em pacotes

## Arquitetura da aplicação
 
# Realizar Empréstimo

  **Ator Principal:** Usuário (cliente da biblioteca)  
  **Ator Secundário:** Bibliotecário  
  **Objetivo:** Permitir que um usuário realize o empréstimo de um livro da biblioteca.

  ## Fluxo de Eventos Principal

  1. **O usuário solicita o empréstimo de um livros:**
   - Fornece seu identificador (matricula ou email).
   - Informa os títulos ou códigos dos livros desejados.

  2. **O sistema verifica se o usuário está apto para realizar empréstimos:**

  3. **O sistema verifica se os livros solicitados estão disponíveis para empréstimo.**

  4. **O sistema registra a solicitação de empréstimo:**
   - Associa o usuário aos livros emprestados.
   - Define a data de devolução de 7 dias.
   - Define o status para **"Aguardando Confirmação"**.
  
  5. **O bibliotecário confirma o empréstimo.**

  6. **O sistema atualiza o status do empréstimo para "Confirmado".**

  7. **O sistema emite um comprovante de empréstimo para o usuário contendo:**
   - Identificador do usuário.
   - Dados dos livros emprestados (títulos e códigos).
   - Data de empréstimo e data de devolução prevista.


  ## Fluxo de Eventos Secundário

  - **No Passo 2:**  
    Se o usuário possuir alguma dessas restrições: possui multas pendentes ou possui um empréstimo ativo, o sistema informa que o usuário não está apto e cancela a operação. 
    

  - **No Passo 3:**  
    Se o livro solicitado não estiver disponível, o sistema informa que o livro não está indisponível e retorna ao Passo 1 para que o usuário possa modificar sua solicitação. 

  - **No Passo 5:**  
    Se o livro solicitado não estiver disponível ou o usuário não for apto a realizar o empréstimo, o sistema informa que o livro não está disponível ou o usuário não está apto e atualiza a solicitação do empréstimo para "Cancelado".  

  - **A Qualquer Momento:**  
    O usuário pode cancelar a solicitação de empréstimo antes da confirmação final. 


  ## Exceções

  - **Erro de Comunicação com o Sistema:**  
    Se houver falha no sistema no momento do registro, a operação é abortada e o usuário é informado.

  - **Livro Indisponível:**  
    Se o livro estiver indisponível, ele não poderá ser emprestado. Um livro será considerado disponível quando a quantidade de empréstimos realizados para esse livro for inferior a quantidade de exemplares. Ex: Foram realizados 2 empréstimos desse mesmo livro e ele possui 3 exemplares, nesse caso o livro estará disponível para mais um empréstimo

  ## Pré-Condições
  - O usuário deve estar autenticado no sistema para realizar o empréstimo.

  ## Pós-condições
  - O sistema registra a operação de empréstimo.


  ## Diagrama de sequência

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
       - **Descrição**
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

  ## Pré-Condições
  - O bibliotecário deve estar autenticado no sistema para realizar o empréstimo.

  ## Pós-condições
  - O sistema registra o livro na base de dados.
 
  ## Diagrama de sequência
   ![Captura de tela 2024-12-23 105018](https://github.com/user-attachments/assets/a5f9a4df-f42e-4ef2-989f-f4f3a476ac80)
  ## Diagrama de classe 
   ![image](https://github.com/user-attachments/assets/6eadb40f-f9b5-428a-9f51-bbaba01bb9bb)
  ## Organização em pacotes

  ## Arquitetura da aplicação
--- 

# Registrar Devolução

## Fluxo de Eventos Principal 
1. O bibliotecário informa os dados necessários para a devolução do livro: 
 - Código do livro; 
 - Identificação do usuário (por exemplo, matrícula ou CPF); 
 - Data de devolução. 
 2. O sistema recupera os dados associado ao empréstimo. 
 3. O sistema verifica se o prazo de devolução foi respeitado: 
   - Se o prazo foi respeitado, continua para o próximo passo.
   - Caso contrário, cria-se para o usuário uma multa associada ao empréstimo. 
 4. O sistema atualiza o status do empréstimo para "Devolvido" e registra a data de devolução.
 
   ## Fluxo de Eventos Secundários 
  - **No passo 1:** 
  - Se o empréstimo informado não existir no sistema: 
     - O sistema exibe uma mensagem de erro informando que o empréstimo não foi encontrado. 
     - Retorna ao passo 1 do fluxo principal para que o bibliotecário informe os dados corretos. 
   - **No passo 3:** 
     Se a devolução ocorrer após o prazo estipulado: 
     - O sistema calcula a multa com base nos dias de atraso. 
     - Informa o valor da multa ao bibliotecário e ao usuário. 
     - O sistema registra a multa no cadastro do usuário. 
    - **Em qualquer momento:**
     o bibliotecário pode cancelar a operação. 
     
  ## Exceções

  - **Erro de Comunicação com o Sistema:**  
    Se houver falha no sistema no momento do registro, a operação é abortada e o bibliotecário é informado.
    
  ## Pré-Condições
  - O bibliotecário deve estar autenticado no sistema para efetuar a devolução.

  ## Pós-condições
  - O sistema registra registra a devolução e se aplicável gera a multa para o usuário.

  ## Diagrama de sequência

  ## Diagrama de classe 

  ## Organização em pacotes

  ## Arquitetura da aplicação
---
