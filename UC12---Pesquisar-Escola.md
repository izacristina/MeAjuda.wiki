# UC12 - Pesquisar Escolas

**Descrição:** Permite que o usuário busque escolas pelo nome ou parte do nome da mesma.

**Ator:** Usuário Visitante ou Registrado

**Pré-Condição:** Não Há

### Fluxo Principal

1. O usuário seleciona a opção de busca
2. O usuário seleciona a opção de escolas
3. O usuário digita o nome da escola ou parte do nome da escola a ser buscado
4. O sistema lista as escolas que contém aquele nome ou parte dele [FE01]
5. O caso de uso é encerrado

### Fluxo de Exceção - FE01
1. Se no passo 4 do fluxo principal nenhuma escola for encontrada com o nome ou parte do nome digitado, então deve ser mostrada uma mensagem que informe que nenhuma escola foi encontrada.
2. O fluxo retorna para o passo 5 do fluxo principal.