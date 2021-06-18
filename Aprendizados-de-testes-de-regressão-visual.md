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
* Para adicionar instantaneamente o Percy aos seus testes Cypress, você precisará primeiro importar o pacote para o seu arquivo: ``` @percy/cypress cypress/support/index.js ```

```
import '@percy/cypress';
```
* Para finalizar a integração do percy com cypress, é necessário criar uma conta no [Percy.io](https://percy.io/) vinculado a uma conta do [BrowserStack](https://www.browserstack.com/)
* Posteriormente, é necessário, criar um projeto no [Percy.io](https://percy.io/) e utilizar o token gerado para setar o ```PERCY_TOKEN``` nas variáveis de ambiente do sistema operacional
* A versão free do percy, possibilita tirar 5000 mil snapshots ao mês
* Veja mais sobre em [Percy Docs](https://docs.percy.io/docs)
* Veja mais sobre em [Percy com Cypress Docs](https://docs.percy.io/docs/cypress)

## Comandos Cypress

#### Capturando snapshot  
* [cy.percySnapshot()](https://docs.percy.io/docs/cypress#configuration)
    * [Dinamicidade com percyCSS](https://docs.percy.io/docs/percy-specific-css) para assumir o controle da renderização para fazer o que você quiser - ignorar regiões, estabilizar elementos dinâmicos, etc.
    * [Outras opções](https://docs.percy.io/docs/cli-configuration#per-snapshot-configuration) que podem ser utilizadas como parâmetro no percySnapshot