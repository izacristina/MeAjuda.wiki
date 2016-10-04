# Padrões GRASP

## 1. Creator

Além do padrão Creator nativo da Orientação a Objetos, onde as classes criam suas próprias instâncias, houve a aplicação do padrão Creator nos relacionamentos de composição do projeto, sendo eles entre:

- **Tópico (Todo) e Avaliação (Parte):** Uma avaliação deve necessariamente estar vinculada a um tópico, logo, o todo, no caso, o Tópico, deverá ser o responsável por disparar a criação da instância da parte (Avaliação).

- **Tópico (Todo) e Resposta (Parte):** A resposta é uma resposta a um tópico, logo não existe resposta se não existe um tópico, dessa forma, o todo, no caso, o Tópico, deverá ser o responsável por disparar a criação da instância da parte (Resposta).

## 2. Controller

O padrão Controller define quem deve lidar com os eventos do sistema. No Android as Activities e Fragments disparam estes eventos, entretanto, no projeto MeAjuda? quem realmente define o que deve ser feito quando os eventos são disparados são as Presenters. Desta forma, as Activities e Fragments apenas captam os eventos, enquanto as Presenters definem o que fazer com eles, logo, são nelas que o padrão Controller foi aplicado.

Além disso, pode-ser dizer que as Presenter também são um tipo Indireção, visto que funcionam como mediadoras entre a View e a Model.

## 3. Invenção Pura