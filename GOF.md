## 1. Singleton  
  O padrão Singleton, que faz com que apenas uma instância da classe possa ser criada foi aplicado às classes Presenters da aplicação, para que dessa forma elas sejam instanciadas somente uma vez.  
![](http://oi64.tinypic.com/eajf36.jpg) 

### 1.1. Código

Exemplo: [UserPresenter](https://github.com/izacristina/MeAjuda/blob/observer/MeAjuda/app/src/main/java/com/mathheals/meajuda/presenter/UserPresenter.java) 

Além disso, o _SharedPreferences_ do Android também funciona como um Singleton, uma vez que seta uma única variável global para a aplicação, que pode ser editada.

## 2. Strategy  
  O padrão Strategy foi utilizado para a realização da busca de usuários por escola e por nome, com contexto.
   
[[strategy1.png]]

### 2.1. Código

**Context:** [SearchActivity](https://github.com/izacristina/MeAjuda/blob/master/MeAjuda/app/src/main/java/com/mathheals/meajuda/view/SearchActivity.java)

**Strategy:** [SearchStrategy](https://github.com/izacristina/MeAjuda/blob/observer/MeAjuda/app/src/main/java/com/mathheals/meajuda/presenter/SearchStrategy.java)

**Concrete Strategy:**

[SearchSchool](https://github.com/izacristina/MeAjuda/blob/observer/MeAjuda/app/src/main/java/com/mathheals/meajuda/presenter/SearchSchool.java)

[SearchTopic](https://github.com/izacristina/MeAjuda/blob/observer/MeAjuda/app/src/main/java/com/mathheals/meajuda/presenter/SearchTopic.java)

[SearchUser](https://github.com/izacristina/MeAjuda/blob/observer/MeAjuda/app/src/main/java/com/mathheals/meajuda/presenter/SearchUser.java)

## 3. Observer (Adaptado)

O "rating" do usuário varia de acordo com a avaliação de suas perguntas e comentários, que por sua vez influenciam na classificação do usuário, dessa forma, seria interessante o uso do Observer para observar estas variáveis de forma a atualizar o Rating e a Classificação de acordo com as mesmas.
Entretanto algumas adaptações foram necessárias, diferente do Observer purista, onde há uma lista de objetos a serem atualizados, neste contexto um único usuário é atualizado, dispensando a necessidade de uma lista. Além disso, o usuário é sempre observado no aplicativo, o que dispensa o uso do "attach" para ativar sua observação e do "dettach" para desativá-la.

[[observer.png]]

### 3.1. Código

**Subject:** [Gamification](https://github.com/izacristina/MeAjuda/blob/observer/MeAjuda/app/src/main/java/com/mathheals/meajuda/presenter/Gamification.java)

**Concrete Subject:** [UserGamification](https://github.com/izacristina/MeAjuda/blob/observer/MeAjuda/app/src/main/java/com/mathheals/meajuda/presenter/UserGamification.java)

**Observer:** [GamificationObserver](https://github.com/izacristina/MeAjuda/blob/observer/MeAjuda/app/src/main/java/com/mathheals/meajuda/presenter/GamificationObserver.java)

**Concrete Observer:** [UserGamificationObserver](https://github.com/izacristina/MeAjuda/blob/observer/MeAjuda/app/src/main/java/com/mathheals/meajuda/presenter/UserGamificationObserver.java)

## 4. TemplateMethod
O padrão TemplateMethod foi utilizado na implementação do processamento da avaliação do usuário.
![](https://raw.githubusercontent.com/wiki/izacristina/MeAjuda/template_method.png)

### 4.1. Código

**Classe Abstrata:**
<a href="https://github.com/izacristina/MeAjuda/blob/observer/MeAjuda/app/src/main/java/com/mathheals/meajuda/presenter/ProcessRating.java">ProcessRating</a>
<br>
**Classe Concreta:**
<a href="https://github.com/izacristina/MeAjuda/blob/observer/MeAjuda/app/src/main/java/com/mathheals/meajuda/presenter/ConcreteProcessRating.java">ConcreteProcessRating</a>

## 5. Facade
O padrão Facade foi utilizado na implementação do ranking de usuários.
![](https://raw.githubusercontent.com/wiki/izacristina/MeAjuda/facade.png)

### 5.1. Código

<a href="https://github.com/izacristina/MeAjuda/blob/master/MeAjuda/app/src/main/java/com/mathheals/meajuda/presenter/RankingFacade.java">RankingFacade</a>
<br>
<a href="https://github.com/izacristina/MeAjuda/blob/master/MeAjuda/app/src/main/java/com/mathheals/meajuda/dao/UserDAO.java">UserDAO</a>

## 6. State

O padrão state foi utilizado no controle dos estados de login do usuário, isto é, logado e não logado.

[[state.png]]

### 6.1. Código
  
<a href="https://github.com/izacristina/MeAjuda/blob/master/MeAjuda/app/src/main/java/com/mathheals/meajuda/presenter/State.java">State</a>
<br>
<a href="https://github.com/izacristina/MeAjuda/blob/master/MeAjuda/app/src/main/java/com/mathheals/meajuda/presenter/LoggedIn.java">LoggedIn</a>
<br>
<a href="https://github.com/izacristina/MeAjuda/blob/master/MeAjuda/app/src/main/java/com/mathheals/meajuda/presenter/NotLoggedIn.java">NotLoggedIn</a>