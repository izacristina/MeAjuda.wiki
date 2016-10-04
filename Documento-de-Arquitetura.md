# 1. Introdução

<p align="justify">Este documento tem como objetivo apresentar e explicar as decisões arquiteturais relativas aos padrões, às restrições e demais características da arquitetura do sistema MeAjuda!.</p>

# 2. Representação da Arquitetura

<p align="justify">O padrão de arquitetura escolhido para o projeto foi o MVP (Model View Presenter). Esse padrão divide o código entre as camadas Model, View e Presenter. Para este projeto, entretanto, foi adicionada a camada DAO (Data Access Object), responsável por fazer requisições e inserir dados no Web Service dedicado ao aplicativo e também por consultar dados na API disponibilizada pelo TCU para acesso aos dados abertos das escolas do Distrito Federal. Já a camada View é responsável por manipular os eventos da interface do usuário e gerenciar os elementos que serão mostrados para o usuário. A Model é responsável por manipular os dados que serão guardados pela aplicação, o que inclui fazer as validações necessárias antes que esses dados possam ser cadastrados no banco de dados do aplicativo. Por fim, a Presenter assume o papel de mediadora entre a Model, a View e a DAO, ela deverá receber da View as informações passadas pelo usuário e enviar para a Model a fim de manipular os dados antes que possam ser atualizados no banco de dados, ou ainda requisitar os dados da DAO e enviar para a View, para que esses dados possam ser visualizados pelo usuário.</p>

# 3. Metas e Restrições da Arquitetura

<p align="justify">Utilizando o padrão MVP, espera-se uma melhor organização do código da aplicação e uma divisão de tarefas eficiente, de forma a evitar que as classes fiquem sobrecarregadas.</p>

<p align="justify">A aplicação será desenvolvida utilizando a linguagem Java em sua versão 1.8 para programação, o XML como linguagem de marcação e o SQL (Structured Query Language) como linguagem de pesquisa para o banco de dados relacional utilizado no aplicativo. O aplicativo deverá funcionar em dispositivos com sistema operacional Android em versão equivalente ou superior à 4.4 (KitKat).</p>

# 4. Visão de Casos de Uso

## 4.1. Atores

Usuário visitante: Usuário que possui o aplicativo instalado em seu dispositivo mobile, mas ainda não está cadastrado na aplicação.

Usuário cadastrado: Usuário que possui cadastro no aplicativo.

## 4.2. Diagrama de Casos de Uso

![](https://s17.postimg.org/4ffr2g12n/Use_Case_Diagram0.png)

# 5. Visão Lógica

## 5.1. Visão Geral

![](https://raw.githubusercontent.com/wiki/izacristina/Desenho2016-02/Diagrama-de-Pacote.png)

## 5.2. Visão de Implementação

<p align="justify">Na implementação, cada uma das camadas do padrão escolhido será representada através de pacotes. O pacote View deverá conter as activities (classes gerenciadoras de interface com o usuário) do projeto. De acordo com os padrões de desenvolvimento Android, os arquivos XML devem ficar em uma pasta separada das classes Java e por isso, apesar dos arquivos XML também integrarem a camada View, eles deverão ficar em um pasta separada, fora do pacote View. O pacote Presenter deverá conter as classes da camada Presenter e, de forma análoga, o pacote Model deverá conter as classes da camada Modelo.</p>

* Diagrama de Classes

![](https://raw.githubusercontent.com/wiki/izacristina/Desenho2016-02/Diagrama-de-Classes.png)

[Clique aqui para aumentar](https://raw.githubusercontent.com/wiki/izacristina/Desenho2016-02/Diagrama-de-Classes.png)