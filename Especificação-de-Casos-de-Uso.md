# UC01 - Cadastrar Usuário

**Descrição:** Um usuário ainda não registrado no aplicativo deseja efetuar seu cadastro no aplicativo Me Ajuda para ter acesso a mais funcionalidades restritas a quem já é cadastrado no aplicativo.

**Ator:** Usuário Visitante

**Pré-Condição:** O usuário não deve estar conectado à uma conta.

### Fluxo Principal

1. O usuário inicia o aplicativo
2. O usuário  clica no botão “Cadastrar-se” [FA01] [FA02]
3. O usuário preenche as  informações do cadastro [ [RN01] [RN02] [RN03] ](https://github.com/izacristina/Desenho2016-02/wiki/Regras-de-Neg%C3%B3cio) [FE01] [FA01] [FA02]
4. O botão “Enviar” é pressionado
5. Uma mensagem informa o usuário que o cadastro foi efetuado

### Fluxo de Exceção 01

1. O usuário preenche alguma das informações do formulário de cadastro de forma incorreta
2. O sistema apresenta uma mensagem de erro ao usuário
3. O sistema limpa o(s) campo(s) errado(s)
4. O usuário volta ao passo 3 do fluxo principal

### Fluxo Alternativo 01

1. O usuário já iniciou o preenchimento do formulário de cadastro, porém decide cancelar a operação
2. O usuário clica no botão “Cancelar” 
3. O sistema volta para a tela inicial

### Fluxo Alternativo 02

1. O usuário iniciou o seu cadastro
2. O usuário decide clicar no botão “voltar” de seu aparelho smartphone
3. O sistema volta para a tela inicial


# UC02 - Visualizar Perfil

**Descrição:** Um usuário deseja visualizar perfil de um usuário cadastrado na aplicação Me Ajuda para ter acesso a mais informações sobre a pessoa que está interagindo no software.

**Ator:** Usuário Visitante

**Pré-Condição:** não há
### Fluxo Principal

1. O usuário inicia o aplicativo
2. O usuário  acessa a categoria de sua preferência.
3. O usuário clica no  nome do usuário que deseja visualizar perfil.
4. o usuário tem acesso a página de visualizar perfil. [RN01]