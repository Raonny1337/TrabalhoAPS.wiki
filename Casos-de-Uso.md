# Cadastro de Usuário
  Descrição do caso de uso 

  ## Diagrama Sequencial

  ## Diagrama de classe 

  ## Organização em pacotes

  ## Arquitetura da aplicação
--- 

# Buscar Livro

  Descrição do caso de uso 

  ## Diagrama Sequencial

  ## Diagrama de classe 

  ## Organização em pacotes

  ## Arquitetura da aplicação
--- 

# Realizar Empréstimo

  **Ator Principal:** Usuário (cliente da biblioteca)  
**Ator Secundário:** Bibliotecário  
**Objetivo:** Permitir que um usuário realize o empréstimo de um ou mais livros da biblioteca.

---

## Fluxo de Eventos Principal

1. **O usuário solicita o empréstimo de um ou mais livros:**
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

---

## Fluxo de Eventos Secundário

- **No Passo 2:**  
  Se o usuário tiver restrições (por exemplo, empréstimos atrasados ou multas pendentes), o sistema informa o problema e cancela a operação.

- **No Passo 3:**  
  Se algum dos livros solicitados não estiver disponível, o sistema informa quais livros estão indisponíveis e retorna ao Passo 1 para que o usuário possa modificar sua solicitação.

- **No Passo 6:**  
  Se ocorrer um erro de atualização do status do empréstimo, o sistema informa ao bibliotecário.

- **A Qualquer Momento:**  
  O usuário pode cancelar a solicitação de empréstimo antes da confirmação final.

---

## Exceções

- **Erro de Comunicação com o Sistema:**  
  Se houver falha no sistema no momento do registro, a operação é abortada e o usuário é informado.

- **Livro Reservado:**  
  Se o livro estiver reservado para outro usuário, ele não poderá ser emprestado.

---

  ## Diagrama Sequencial

  ## Diagrama de classe 

  ## Organização em pacotes

  ## Arquitetura da aplicação
--- 

# Cadastrar Novo Livro

  Descrição do caso de uso 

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