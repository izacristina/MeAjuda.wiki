# UC06 - Criar tópico

**Descrição:** O sistema deve permitir que o usuário cadastrado crie um tópico a fim de fazer uma pergunta ou compartilhar um comentário no aplicativo.

**Ator:** Usuário Registrado

**Pré-Condição:** O usuário deve estar logado no sistema.

### Fluxo Principal

1. O usuário  clica na opção "Criar Tópico"
2. O usuário preenche o título e o conteúdo da pergunta. [ [RN12] ](https://github.com/izacristina/Desenho2016-02/wiki/Regras-de-Neg%C3%B3cio) [FA01] [FA02]
3. O botão “Enviar” é pressionado
4. Uma mensagem informa o usuário que a perguntada foi registrada.
5. O usuário é redirecionado para a visualização do tópico.
6. O caso de uso é encerrado.

### Fluxo Alternativo 01

1. O usuário digitou informações inválidas no título.
2. O sistema informa o erro para o usuário e solicita a informação novamente.
3. O sistema volta para o passo 2 do casso de uso.

### Fluxo Alternativo 02

1. O usuário digitou informações inválidas no conteúdo do tópico.
2. O sistema informa o erro para o usuário e solicita a informação novamente.
3. O sistema volta para o passo 2 do casso de uso.

