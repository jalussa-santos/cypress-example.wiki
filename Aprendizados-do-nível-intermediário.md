# Aprendizados relacionados ao [projeto de nível intermediário](https://github.com/jalussa-santos/cypress-example/projects/2)

## Instalação e Setup inicial

#### Tecnologias para execução:

##### - Todas as [tecnologias do nível básico](https://github.com/jalussa-santos/cypress-example/wiki/Aprendizados-do-n%C3%ADvel-b%C3%A1sico#tecnologias-para-execu%C3%A7%C3%A3o-do-cypress)

##### - Docker
> ##### Docker é um conjunto de produtos de plataforma como serviço que usam virtualização de nível de sistema operacional para entregar software em pacotes chamados contêineres. Os contêineres são isolados uns dos outros e agrupam seus próprios softwares, bibliotecas e arquivos de configuração

* Veja mais sobre em [Obtenha o Docker](https://docs.docker.com/get-docker/)

##### - Faker
> ##### Faker é uma biblioteca que possibilita a geração de uma grande quantidade de dados falsos nos testes de front-end e nos testes de back-end.

* Execute no terminal o comando para instalar a biblioteca faker
```
npm i faker -D
```
* Veja mais sobre a [biblioteca faker](https://www.npmjs.com/package/faker)

## Integração contínua

##### Alterando a baseUrl via linha de comando

* Veja mais em [Como mudar a baseUrl via linha de comando com Cypress](https://talkingabouttesting.com/2021/03/26/como-mudar-a-baseurl-via-linha-de-comando-com-cypress/)

##### Definindo execução de uma `.spec`

* Veja mais em [execute testes especificando um único arquivo](https://docs.cypress.io/guides/guides/command-line#cypress-run-spec-lt-spec-gt)

## Comandos Cypress

##### IntelliSense - Autocomplete

* Ver mais em [Autocomplete de código](https://docs.cypress.io/guides/tooling/IDE-integration#Intelligent-Code-Completion)

#### Identificando elemento com contains  
* [cy.contains()](https://docs.cypress.io/api/commands/contains)

#### Identificando a URL da página  
* [cy.url()](https://docs.cypress.io/api/commands/url)

#### Utilizando request do cypress para teste de API
* [cy.request()](https://docs.cypress.io/api/commands/request)

#### Interagindo a nível de sistema operacional
* [cy.exec()](https://docs.cypress.io/api/commands/exec)

#### Realizando leitura de arquivo
* [cy.readfile()](https://docs.cypress.io/api/commands/readfile)

## Boas práticas

##### Otimizando Testes de GUI

* A execução de testes por GUI é sempre mais demorada em relação a execução de testes de API. Durante a execução dos testes de GUI, podemos passar por várias outras GUI, para atender as pré-condições de um determinado teste. Diante disso, para otimizar o tempo de execuções de testes de GUI, como boa prática, pode ser utilizado a execução via APIS para executar as pré-condições