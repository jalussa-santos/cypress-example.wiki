# Aprendizados relacionados ao [projeto de testes de regressão visual com Percy](https://github.com/jalussa-santos/cypress-example/projects/3)

## Instalação e Setup inicial

#### Tecnologias para execução:

##### - Todas as [tecnologias do nível básico](https://github.com/jalussa-santos/cypress-example/wiki/Aprendizados-do-n%C3%ADvel-b%C3%A1sico#tecnologias-para-execu%C3%A7%C3%A3o-do-cypress)

##### - Percy
> ##### Percy é uma plataforma de análise e teste visual tudo-em-um, onde lida com tudo, desde capturar e renderizar screenshots, até detectar e notificar sua equipe sobre mudanças visuais. Permite automatizar o controle de qualidade manual para detectar bugs visuais e obter informações sobre as alterações da UI a cada implantação, além disso, possui integração com seus testes Cypress

* Execute no terminal o comando para instalar o percy
```
npm install --save-dev @percy/cli @percy/cypress
```
* Para adicionar instantaneamente o Percy aos seus testes Cypress, você precisará primeiro importar o pacote ```@percy/cypress```  para o seu arquivo  ```cypress/support/index.js```

```
import '@percy/cypress';
```
* Para realizar a integração do percy com cypress, é necessário:
    * Criar uma conta no [Percy.io](https://percy.io/) vinculado a uma conta do [BrowserStack](https://www.browserstack.com/)
    * Criar um novo projeto no [Percy.io](https://percy.io/)
    * Acessar a opção ```Configurações do projeto```, copiar o token gerado para setar o ```PERCY_TOKEN``` como variável de ambiente do sistema operacional
    * Em ```Configurações do projeto```, configure o branch padrão que é usado como a construção de base para comparações, por padrão é recomendado usar a branch  ```master```. Veja mais em [Configurando o branch base padrão do projeto](https://docs.percy.io/docs/baseline-picking-logic#setting-the-projects-default-base-branch)    
* O percy possibilita ativar e desativar navegadores, veja mais em [Teste visual entre navegadores](https://docs.percy.io/docs/cross-browser-visual-testing)
* A versão free do percy, possibilita tirar 5000 mil snapshots ao mês
* Veja mais sobre [Teste Visual](https://docs.cypress.io/guides/tooling/visual-testing)
* Veja mais sobre em [Percy Docs](https://docs.percy.io/docs)
* Veja mais sobre em [Integrando Percy com seus testes Cypress](https://docs.percy.io/docs/cypress)

## Comandos Cypress

#### Capturando snapshot  
* [cy.percySnapshot()](https://docs.percy.io/docs/cypress#configuration)
    * [Dinamicidade com percyCSS](https://docs.percy.io/docs/percy-specific-css) para assumir o controle da renderização para fazer o que você quiser - ignorar regiões, estabilizar elementos dinâmicos, etc.
    * [Outras opções](https://docs.percy.io/docs/cli-configuration#per-snapshot-configuration) que podem ser utilizadas como parâmetro no percySnapshot

## Integração contínua

#### Integração Percy - Github Actions:

* Para realizar a integração do percy com o Github, é necessário:
    * Acessar a opção ```Integrações```, em ```Vincule um repositório```, selecione o ```Github``` e clique em ```Instale o aplicativo Github```, você será direcionado para tela de configurações do seu github, selecione o seu repositório e clique em ```Instalar```
    * Ainda em  ```Integrações``` selecione o repositório do github para vincular ao seu projeto percy
    * No Github, acessar a opção ```Definições``` , em ```Segredos```, clicar em ```Novo segredo de repositório```, em ```Nome``` informar  ```PERCY_TOKEN``` e em ```valor``` o token do projeto percy
* Veja mais em [Configurando variáveis ​​de ambiente no Github](https://docs.percy.io/docs/github-actions)
* Veja mais em [Instalando a integração do
Percy com o GitHub](https://docs.percy.io/docs/github)

#### Configuração do yml para integração Percy - Cypress no Github Actions:

* Para realizar a integração do percy com o GitHub Actions, é necessário:
    * Ter um arquivo yml, conforme exemplo: [Configurações Github Actions](https://github.com/jalussa-santos/cypress-example/wiki/Aprendizados-do-n%C3%ADvel-b%C3%A1sico#configura%C3%A7%C3%B5es-github-actions)
    * Incluir no arquivo ```yml``` do ```workflow``` a chamada para execução do ```script``` configurado no ```package.json```, como por exemplo:
     
    ```
     - run: npm run test:exemploTesteRegressaoVisualPercy
    ```
    * Incluir em ```script``` do arquivo ```package.json```, a linha de comando para execução do teste, como por exemplo:
     
    ```
     percy exec -- cypress run 
    ```


#### Integração Percy - Gitlab CI:

* Para realizar a integração do percy com o Gitlab, é necessário:
    * No Gitlab, em ```Preferências do perfil```, acessar a opção ```Tokens de acesso```, em ```Nome``` informar  ```percy``` e clique em ```api``` e em ```read_user``` e clique em ```Criar token de acesso pessoal```
    * No seu projeto Percy, acessar a opção ```Integrações```, em ```Vincule um repositório```, selecione o ```Gitlab``` e clique em ```Instale o aplicativo Gitlab```, informe o token de acesso pessoal do Gitlab e clique em ```Salvar```
    * Ainda em  ```Integrações``` selecione o repositório do gitlab para vincular ao seu projeto percy e após clique em ```Salvar```
    * No Gitlab, acessar a opção ```Definições``` , em ```CI/CD```, clicar em ```Expandir``` de Variáveis, em ```Nome``` informar  ```PERCY_TOKEN```, em ```valor``` o token do projeto percy e marcar a opção ```Variável de máscara``` 
* Veja mais em [Configurando variáveis ​​de ambiente no Gitlab](https://docs.percy.io/docs/gitlab-ci)
* Veja mais em [Integrando GitLab com Percy](https://docs.percy.io/docs/gitlab)

#### Configuração do yml para integração Percy - Cypress no Gitlab CI:

* Para realizar a integração do percy com o Gitlab CI, é necessário:
    * Ter um arquivo yml, conforme exemplo: [Configurações Gitlab CI](https://github.com/jalussa-santos/cypress-example/wiki/Aprendizados-do-n%C3%ADvel-b%C3%A1sico#configura%C3%A7%C3%B5es-gitlab-ci)
    * Incluir no arquivo ```yml``` a chamada para execução do ```script``` configurado no ```package.json```, como por exemplo:
     
    ```
     - run: npm run test:exemploTesteRegressaoVisualPercy
    ```
    * Incluir em ```script``` do arquivo ```package.json```, a linha de comando para execução do teste, como por exemplo:
     
    ```
     percy exec -- cypress run 
    ```

# Aprendizados relacionados ao [projeto de testes de regressão visual com cypress plugin snapshots](https://github.com/jalussa-santos/cypress-example/projects/5)

## Instalação e Setup inicial

#### Tecnologias para execução:

##### - Todas as [tecnologias do nível básico](https://github.com/jalussa-santos/cypress-example/wiki/Aprendizados-do-n%C3%ADvel-b%C3%A1sico#tecnologias-para-execu%C3%A7%C3%A3o-do-cypress)

##### - Cypress plugin snapshots
> ##### Cypress plugin snapshots é um plug-in para testes de instantâneo no Cypress.io. Mesma API do Jest, mas com interface gráfica para revisar e aprovar mudanças.

* Veja mais em [Github - cypress-plugin-snapshots](https://github.com/meinaart/cypress-plugin-snapshots) o passo a passo para configurar o plugin
* Veja mais em [Teste de regressão visual com Cypress.io e cypress-image-snapshot](https://medium.com/norwich-node-user-group/visual-regression-testing-with-cypress-io-and-cypress-image-snapshot-99c520ccc595)

# Comparativo entre os testes de regressão visual com Percy e testes de regressão visual com cypress plugin snapshots

| _**Percy**_ |_**Cypress-plugin-snapshots**_| 
| :-------------|:-------------|
|Plataforma de análise e teste visual tudo-em-um|Plugin for snapshot tests in Cypress.io.Mesma API do Jest, mas com interface gráfica para revisar e aprovar mudanças.|
|Instalação e configuração do projeto sem muitas linhas de código|Instalação e configuração do projeto com muitas linhas de código|
| Ferramenta desenvolvida pela BrowserStack    |Ferramenta open source   |
| Ferramenta considerada estável   |Ferramenta considerada instável, possui mais de 60 issues em seu projeto   |
|Possibilita executar vários testes ao mesmo tempo     | Apresenta erros ao executar todos os testes ao mesmo tempo    |
|Imagens salvas em um servidor externos para análise das mudanças|Imagens salvas dentro do projeto, gerando "arquivos desnecessários" para análise das mudanças|
|Dashboard externo para analise das mudanças ao executar via Cypress Open   |Gera feedback dentro da interface do Cypress ao executar via Cypress Open |
|Limitação de snapshots para a versão free  |Sem limitação de snapshots visto que trata-se de ferramenta open source|

* Veja mais em [Cypress.io: Teste visual com plug-ins e Percy.io](https://www.youtube.com/watch?v=VTHdBUxunKc)

