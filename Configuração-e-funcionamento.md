## 1. Para que serve?

O monitor de venda com erros é uma rotina customizada para o Protheus da Totvs com intuito de auxiliar vendas emitidas pelos módulos SIGALOJA ou SIGAFRT para validar vendas que não seguiram o fluxo correto de vendas e que estão com erro.
<br>

## 2. Funcionalidades

* ### Identificar quais erros ocorreram
Ele faz uma validação nas series configuradas validando sua ultima numeração da SX5 e vem numero por numero validando se aquela numeração foi consumida corretamente, caso contrario ele entra em um dos status de erros que vão de "a" até "g" qualificando cada status com uma ocorrência conforme abaixo:
![image](https://user-images.githubusercontent.com/83024405/160458548-14011aa5-da29-4d09-bb2d-50b01fee2e33.png)

* ### Processar vendas
Foi criado o botão processar onde alguns status das vendas são feitas alguma ação para corrigir seu erro, abaixo informação da ação feita em cada status:
![image](https://user-images.githubusercontent.com/83024405/160458285-0dd1229f-1dff-42c1-bc82-f5f26cb4efe5.png)
<br>
## 3. Configuração
É necessário a criação de duas tabelas e um parâmetro.

Tabela ZW1 ela é responsável pelas informações validadas de cada registro encontrado com algum tipo de erro, a ZW2 guarda a ultima numeração analisada de cada serie e é importante para que cada vez que valide o monitor ele não tente processar novamente a mesma venda.

![image](https://user-images.githubusercontent.com/83024405/160459162-de0fcef0-57ce-4dec-96b0-f1c79de9fe85.png)

Foi criado também o parâmetro MV_SERIEMO (caractere) onde se coloca a series que vão ser analisadas na rotina separar a serie por "/" caso tenha mais de uma, se estiver embranco ele vai validar todas as series da SX5, não deixar embranco pois ele vai validar também as series que não são utilizadas no SIGALOJA, aconselhável é criar um por filial e colocar somente as series que existem na SLG(cadastro de estação) da filial corrente.
