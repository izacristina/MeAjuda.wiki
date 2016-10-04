# UC05 - Fazer Login

**Descrição:** Um usuário deseja fazer login para ter acesso a mais funcionalidades na aplicação.

**Ator:** Usuário Visitante

**Pré-Condição:** O usuário não deve estar conectado à uma conta.

### Fluxo Principal
1. O usuário inicia a aplicação e seleciona a opção "Entrar".
2. O usuário preenche os campos solicitados. [ [RN14] ](https://github.com/izacristina/Desenho2016-02/wiki/Regras-de-Neg%C3%B3cio) [FE01] [FE02]
3. O usuário clica no botão "Entrar"

### Fluxo de Exceção 01
1. O usuário digita um e-mail ou login inexistente.
2. Uma mensagem informa o usuário o erro e solicita a informação novamente.
3. O sistema volta para o passo 2 do fluxo principal.

### Fluxo de Exceção 02
1. O usuário digita uma senha incompatível com o e-mail ou login digitado.
2. Uma mensagem informa o usuário o erro e solicita a informação novamente.
3. O sistema volta para o passo 2 do fluxo principal.