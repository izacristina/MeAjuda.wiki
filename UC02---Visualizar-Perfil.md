# UC02 - Visualizar Perfil

**Descrição:** Um usuário deseja visualizar perfil de um usuário cadastrado na aplicação Me Ajuda para ter acesso a mais informações sobre a pessoa que está interagindo no software.

**Ator:** Usuário Visitante

**Pré-Condição:** Não há

### Fluxo Principal

1. O usuário inicia o aplicativo
2. O usuário acessa a categoria de sua preferência.
4. O usuário seleciona um tópico da lista de tópicos da categoria.
3. O usuário clica no nome do usuário participante do tópico.
4. o usuário tem acesso a página de visualizar perfil do usuário selecionado. [RN11]
5. O caso de uso é encerrado.

### Fluxo Alternativo 01

**Pré-Condição:** O usuário deve estar logado no sistema

1. O usuário seleciona a opção de ver o seu perfil
2. O sistema volta para o passo 4 do fluxo principal.

### Fluxo Alternativo 02

1. O usuário pesquisa um usuário.
3. O usuário seleciona algum dos resultados da pesquisa.
2. O sistema volta para o passo 4 do fluxo principal.

### Fluxo Alternativo 03

1. O usuário visualiza o ranking de usuário.
3. O usuário seleciona algum dos usuários do ranking.
2. O sistema volta para o passo 4 do fluxo principal.