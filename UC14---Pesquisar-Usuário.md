# UC14 - Pesquisar Usuários

**Descrição:** Permite que o usuário busque usuários pelo nome ou parte do nome do mesmo.

**Ator:** Usuário Visitante ou Registrado

**Pré-Condição:** Não Há

### Fluxo Principal

1. O usuário seleciona a opção de busca
2. O usuário seleciona a opção de usuários
3. O usuário digita o nome ou parte do nome do usuário a ser buscado
4. O sistema lista os usuários que contém aquele nome ou parte dele [FE01]
5. O caso de uso é encerrado

### Fluxo de Exceção - FE01
1. Se no passo 4 do fluxo principal nenhum usuário for encontrado com o nome ou parte do nome digitado, então deve ser mostrada uma mensagem que informe que nenhum usuário foi encontrado.
2. O fluxo retorna para o passo 5 do fluxo principal.