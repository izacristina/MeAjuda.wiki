# 1. Introdução

<p align="justify">Este documento tem como objetivo apresentar e explicar as decisões arquiteturais relativas aos padrões, às restrições e demais características da arquitetura do sistema NOMEDOAPP.</p>

# 2. Representação da Arquitetura

<p align="justify">O padrão de arquitetura escolhido para o projeto foi o Model View Presenter (MVP). Esse padrão divide o código entre as camadas Model, View e Presenter. Para este projeto, entretanto, foi adicionada a camada DAO, responsável por fazer requisições e inserir dados no Web Service dedicado ao aplicativo e também por consultar dados na API disponibilizada pelo TCU para acesso aos dados abertos das escolas do Distrito Federal. Já a camada View é responsável por manipular os eventos da interface do usuário e gerenciar os elementos que serão mostrados para o usuário. A Model é responsável por manipular os dados que serão guardados pela aplicação, o que inclui fazer as validações necessárias antes que esses dados possam ser cadastrados no banco de dados do aplicativo. Por fim, a Presenter assume o papel de mediadora entre a Model, a View e a DAO, ela deverá receber da View as informações passadas pelo usuário e enviar para a Model a fim de manipular os dados antes que possam ser atualizados no banco de dados, ou ainda requisitar os dados da DAO e enviar para a View, para que esses dados possam ser visualizados pelo usuário.</p>

# 3. Metas e Restrições da Arquitetura

# 4. Visão de Casos de Uso

## 4.1. Atores

## 4.2. Diagrama de Casos de Uso

## 4.3. Descrição dos Casos de Uso

# 5. Visão Lógica

## 5.1. Visão Geral

## 5.2. Visão de Implementação