# Padrões GRASP

## 1. Creator

## 2. Controller

O padrão Controller define quem deve lidar com os eventos do sistema. No Android as Activities e Fragments disparam estes eventos, entretanto, no projeto MeAjuda? quem realmente define o que deve ser feito quando os eventos são disparados são as Presenters. Desta forma, as Activities e Fragments apenas captam os eventos, enquanto as Presenters definem o que fazer com eles, logo, são nelas que o padrão Controller foi aplicado.

Além disso, pode-ser dizer que as Presenter também são um tipo Indireção, visto que funcionam como mediadoras entre a View e a Model.

## 3. Invenção Pura