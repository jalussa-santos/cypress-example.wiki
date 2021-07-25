# Aprendizados relacionados ao [projeto de nível avançado](https://github.com/jalussa-santos/cypress-example/projects/4)

## Instalação e Setup inicial

#### Tecnologias para execução:

##### - Todas as [tecnologias do nível básico](https://github.com/jalussa-santos/cypress-example/wiki/Aprendizados-do-n%C3%ADvel-b%C3%A1sico#tecnologias-para-execu%C3%A7%C3%A3o-do-cypress)

##### - Comandos Cypress localStorage
> #####  Comandos Cypress localStorage é utilizado para acessar o `localStorage` do browser durante alguns dos testes. Permite que você use todos os métodos localStorage do navegador por meio de comandos Cypress e os preserve entre os testes. Também permite simular que localStorage está desabilitado no navegador.
* Execute no terminal o comando para instalar a ferramenta
```
npm i --save-dev cypress-localstorage-commands
```
* Adicione esta linha ao seu projeto `cypress/support/commands.js`:
```
import "cypress-localstorage-commands"
```
* Veja mais em [Comandos Cypress localStorage](https://www.npmjs.com/package/cypress-localstorage-commands)

##### - Standardjs
> ##### Standardjs será utilizado para seguir um estilo de codificação padrão (tal como o uso de aspas simples em vez de aspas duplas, indentação com 2 espaços, final de linha sem ponto-e-vírgula, etc.)

* Execute no terminal o comando para instalar a ferramenta
```
npm install standard --save-dev
```
* Execute o programa local com o comando 
```
npx standard
```
* Veja mais em [Estilo Padrão JavaScript](https://standardjs.com/)


##### - Faker
> ##### Faker é uma biblioteca que possibilita a geração de uma grande quantidade de dados falsos nos testes de front-end e nos testes de back-end.

* Execute no terminal o comando para instalar a biblioteca faker
```
npm i faker -D
```
* Veja mais sobre a [biblioteca faker](https://www.npmjs.com/package/faker)

## Comandos Cypress

#### Interceptando solicitações e respostas de rede  
* [cy.intercept()](https://docs.cypress.io/api/commands/intercept)
* Veja mais em [Como aguardar uma requisição acabar antes de seguir adiante com Cypress](https://talkingabouttesting.com/2021/02/12/como-aguardar-um-requisicao-acabar-antes-de-seguir-adiante-com-cypress/)
* Veja mais em [Como simular erros com Cypress](https://talkingabouttesting.com/2021/02/25/como-simular-erros-com-cypress/)
* Veja mais em [Como interceptar e mockar a resposta de uma requisição HTTP com Cypress](https://talkingabouttesting.com/2021/02/15/como-interceptar-e-mockar-a-resposta-de-uma-requisicao-http-com-cypress/)
* Veja mais em [Como testar que o cache funciona em um teste escrito com Cypress](https://talkingabouttesting.com/2021/05/05/como-testar-que-o-chache-funciona-em-um-teste-escrito-com-cypress/)

#### Usando fixture ao interceptar solicitações e respostas
* [fixture no objeto cy.intercept()](https://docs.cypress.io/api/commands/fixture#Using-the-fixture-StaticResponse-property)
* Veja mais em [Como utilizar fixtures com Cypress para isolar os testes do frontend](https://talkingabouttesting.com/2021/02/16/como-utilizar-fixtures-com-cypress-para-isolar-os-testes-do-frontend/)

#### Usando delay ao interceptar solicitações e respostas
* delay no objeto cy.intercept(), veja [como simular a demora em uma requisição com Cypress](https://talkingabouttesting.com/2021/02/26/como-simular-a-demora-em-uma-requisicao-com-cypress/)

#### Repetindo um teste/função `n` vezes
* [Cypress._](https://docs.cypress.io/api/utilities/_): O Cypress inclui automaticamente o lodash e o expõe como `Cypress._`
* [_.times](https://lodash.com/docs/2.4.2#times): recebe como argumentos o número de iterações e uma função para executar n vezes e retorna uma matriz dos resultados. Muito útil ao criar dados de teste dinâmicos.
* Veja mais em [Lodash](https://lodash.com/) e em [10 funções Lodash que todos devem saber](https://medium.com/voobans-tech-stories/10-lodash-functions-everyone-should-know-334b372aec5d)

#### Selecionando elementos de forma mais específica
* [.within()](https://docs.cypress.io/api/commands/within)

#### Lendo o localStorage do navegador
* [cy.getLocalStorage()](https://www.npmjs.com/package/cypress-localstorage-commands)
* Veja mais em [Como ler o localStorage do navegador com Cypress](https://talkingabouttesting.com/2021/03/02/como-ler-o-localstorage-do-navegador-com-cypress/)

## Comandos Mocha

#### Testes inclusivos
* [skip()](https://mochajs.org/#inclusive-tests)

## Análise de código

#### Para fazer a análise estática do código para garantir que o estilo de codificação definido está sendo seguido, é necessário: 
* Ter seguida a instalação do [standardjs](https://github.com/jalussa-santos/cypress-example/wiki/Aprendizados-do-n%C3%ADvel-avan%C3%A7ado/_edit#--standardjs) no projeto
* Você também pode, configurar em seu arquivo `package.json` no bloco `scripts`, a linha de comando:
```
"lint": "npx standard",
```
* E executá-la em seu terminal com o comando `npm run lint`

#### Para corrigir automaticamente o código, com base na análise estática, é necessário:
* Executar em seu terminal o comando:
```
npx standard --fix
```
* A correção será aplicada em todos os arquivos `.js` do projeto
* Você também pode, configurar em seu arquivo `package.json` no bloco `scripts`, a linha de comando:
```
"lint:fix": "npx standard --fix",
```
* E executá-la em seu terminal com o comando `npm run lint:fix`
