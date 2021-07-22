# Aprendizados relacionados ao [projeto de nível básico](https://github.com/jalussa-santos/cypress-example/projects/1)

## Instalação e Setup inicial

#### Configurações gitignore
No arquivo ``.gitignore`` foram incluídos os arquivos:
*  DS_Store - contém algumas informações da máquina local
*  cypress/screenshots/ - contém os prints das falhas que ocorrem durante a execução na máquina local
* cypress/videos/ - contém os vídeos gravados durante a execução na máquina local
* node_modules/ - contém o cypress e suas dependências

#### Tecnologias para execução do cypress:

##### - JavaScript (JS)
> ##### Linguagem de programação
* Veja mais sobre em [JavaScript Tutoriais](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)

##### - NodeJS e NPM
> ##### Conjunto de ferramentas para execução do JavaScript. 
> ##### NodeJS - Executa códigos JavaScript no backend/servidor e frontend/interface.
> ##### NPM - Gerenciador de pacotes para a linguagem de programação JavaScript integrado ao NodeJS

* Baixe e instale a versão mais atual do [Download NodeJS](https://nodejs.org/pt-br/download/)

* Execute no terminal o comando para verificar a versão mais recente instalada na máquina

```
node -v && npm -v
```
* Veja mais sobre a ferramenta em [NodeJS](https://nodejs.org/pt-br/about/)



##### - Cypress
> ##### Ferramenta de automação de testes em JavaScript

* Execute no terminal o comando para instalar o cypress
```
npm install cypress --dev
```

* Como melhor prática, a abordagem recomendada é instalar o Cypress ```npm``` porque:
   * Cypress é versionado como qualquer outra dependência.
   * Ele simplifica a execução do Cypress em integração contínua .

* Veja mais sobre a [instalação Cypress](https://docs.cypress.io/guides/getting-started/installing-cypress)
* Para instalação em ambiente corporativo, veja mais em [Como instalar o cypress na janela usando o arquivo zip se o npm cypress falhar](https://medium.com/@suparnadasen/how-to-install-cypress-in-window-using-zip-file-if-npm-cypress-fails-5007162136e9)

##### - Mocha
> ##### Ferramenta para escrita e execução de testes JavaScript integrado ao Cypress 

* Veja mais em [Mocha](https://mochajs.org/) e [Pacote de ferramentas Cypress](https://docs.cypress.io/guides/references/bundled-tools#Mocha)

#### Configurações gerais:
##### - IDE
* Utilize a IDE de sua preferência, neste caso, estou usando o [Visual Studio Code](https://code.visualstudio.com/)

## Comandos Cypress

#### Acessar URL
* [cy.visit()](https://docs.cypress.io/api/commands/visit)

#### Preencher campo de texto
* [cy.get()](https://docs.cypress.io/api/commands/get) - Obtém o elemento
* [.type()](https://docs.cypress.io/api/commands/type) - Digitar em um elemento

#### Interagir com elemento do tipo select
* [cy.get()](https://docs.cypress.io/api/commands/get) - Obtém o elemento
* [.select()](https://docs.cypress.io/api/commands/select) - Selecionar opção

#### Interagir com elemento do tipo ratiobutton
* [cy.get()](https://docs.cypress.io/api/commands/get) - Obtém o elemento
* [.check()](https://docs.cypress.io/api/commands/check) - Marcar opção
* [.uncheck()](https://docs.cypress.io/api/commands/uncheck) - Desmarcar opção
* [.click()](https://docs.cypress.io/api/commands/click) - Marcar/Desmarcar opção

#### Interagir com elemento do tipo checkbox
* [cy.get()](https://docs.cypress.io/api/commands/get) - Obtém o elemento
* [.check()](https://docs.cypress.io/api/commands/check) - Marcar opção
* [.uncheck()](https://docs.cypress.io/api/commands/uncheck) - Desmarcar opção
* [.click()](https://docs.cypress.io/api/commands/click) - Marcar/Desmarcar opção

#### Criar assertions
* [cy.get()](https://docs.cypress.io/api/commands/get) - Obtém o elemento
* [.as()](https://docs.cypress.io/api/commands/as) - Criar alias para não duplicar código
* [.should()](https://docs.cypress.io/api/commands/should) - Criar afirmação
* Veja mais sobre [assertions](https://docs.cypress.io/guides/references/assertions#Common-Assertions)
* Veja mais sobre a boa prática na escrita de testes para garantir que elementos estão visíveis, antes de interagir com eles em [Como preencher e submeter formulários com Cypress](https://talkingabouttesting.com/2021/02/05/como-preencher-e-submeter-formularios-com-cypress/)

#### Limpar valor do campo
* [cy.get()](https://docs.cypress.io/api/commands/get) - Obtém o elemento
* [.clear()](https://docs.cypress.io/api/commands/clear) - Limpar valor do campo

#### Interagir com button
* [cy.get()](https://docs.cypress.io/api/commands/get) - Obtém o elemento
* [.click()](https://docs.cypress.io/api/commands/click) - Marcar/Desmarcar opção

#### Comandos/Funções/Métodos customizados
* [Cypress.Commands.add()](https://docs.cypress.io/api/cypress-api/custom-commands) 
* Veja mais em [Pare de usar page objects](https://www.cypress.io/blog/2019/01/03/stop-using-page-objects-and-start-using-app-actions/)

## Comandos Mocha

#### Estrutura BDD
* [BDD](https://mochajs.org/#bdd)

#### Testes exclusivos
* [only()](https://mochajs.org/#exclusive-tests)

#### Pré-condição e pós-condição de testes
* [before(), after(), beforeEach() e afterEach()](https://mochajs.org/#hooks)

## Tipos de testes

#### Teste end-to-end
* Teste ponta a ponta para validar o comportamento do fluxo completo

## Integração contínua

#### Configurações Github Actions

* Clicar na opção ```Actions``` do repositório
* Clicar em ```Set up this workflow``` do **Node.JS**
* No arquivo, ajustar a versão do node que deseja usar  
```
strategy:
      matrix:
        node-version: [10.x, 12.x, 14.x, 15.x]
```
* No arquivo ajustar os comandos ```run``` para 
```
- run: npm install
- run: npm run test
```
* Detalhes do arquivo:

   * Nome do Workflow

   ```
   name: Cypress Example CI
   ```
   * Definição de quando o workflow será executado

   ```
   on:
   push:
   	branches: [ main ]
   pull_request:
   	branches: [ main ]
   ```

   * Configuração da máquina onde será executado o cypress
   
   ```
   jobs:
     build:
   
       runs-on: ubuntu-latest
   ```
   
   * Configuração da versão do node 
   
   ```
       strategy:
         matrix:
           node-version: [15.x]
   ```
   
   * Configuração para checkout do código e uso node configurado no passo acima 
   
   ```
       steps:
       - uses: actions/checkout@v2
       - name: Use Node.js ${{ matrix.node-version }}
         uses: actions/setup-node@v2
         with:
           node-version: ${{ matrix.node-version }}
   ```
   
   * Configuração para instalação das dependências, configurados em ```scripts``` do ```package.json```, durante a execução do job
   
   ```
       - run: npm install
   ```
   
   * Configuração para execução dos testes, configurados em ```scripts``` do ```package.json```, durante a execução do job
   
   ```   
       - run: npm run test
   ```
* Veja mais em:
   * [Cypress - Continuous Integration com Github Actions](https://docs.cypress.io/guides/continuous-integration/github-actions#Basic-Setup)
   * [cypress-io/github-action](https://github.com/marketplace/actions/cypress-io) 
   * [Canal Agilizei - Cypress Dashboard e Github Actions](https://www.youtube.com/watch?v=QKeuTv3UH2M)

#### Adicionando selo de status de fluxo de trabalho no Github Actions

* Veja mais informações em [Adicionar um selo de status de fluxo de trabalho](https://docs.github.com/pt/actions/managing-workflow-runs/adding-a-workflow-status-badge)


#### Configurações Gitlab-CI

* Detalhes do arquivo:

   * Configuração da máquina onde será executado o cypress
   
   ```
   image: 'cypress/base'
   ```
   
   * Configuração dos estágios
   
   ```
   stages:
     - e2e
   ```
   
   * Configuração do job
   
   ```
   end-to-end testing:
     stage: e2e
   ```  
   
   * Configuração para instalação das dependências, configurados no ```package.json```, durante a execução do job
   
   ```
   script:
    - npm install
   ```
   
   * Configuração para execução dos testes, configurados em ```scripts``` do ```package.json```, durante a execução do job
   
   ```   
       - run: npm run test
   ```
