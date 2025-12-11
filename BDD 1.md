# User Story 1:

Acredita-se que quando um usuário recebe feedback personalizado, ele é mais propenso a manter a fidelidade a uma determinada empresa. Assim, a empresa pretende adicionar mensagens de Feliz Aniversário aos usuários do site sempre que houver um login no período de uma semana até a data de aniversário do usuário.

# BDD 1:

A função apenas pode ser executada se houver a informação da data de aniversário do cliente do site, então é necessário que a informação possa estar disponível. Foram decididas duas ações:



1) **Dado** que um usuário acessa o site "http://automationpractice.com"
   
   **Quando** o cadastro tem informações com o valor 'NULL';
   
   **Então** deve ser apresentada a mensagem "We want to know you better, do you want to complete your registry?", com as opções de recusar ou de acrescentar as informações ao seu cadastro.

2) **Dado** que um usuário acessa o site "http://automationpractice.com"
   
   **E** a verificação 1) já foi realizada;
   
   **E** tem sua dataDeAniversario registrada no seu cadastro != 'NULL';
   
   **Quando** (dataDeAniversario - dataAtual) estiver entre 0 e 7 dias
   
   **Então** deve ser apresentada a mensagem "Happy Birthday!!"
