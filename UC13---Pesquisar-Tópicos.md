# UC13 - Pesquisar Tópicos

**Descrição:** Permite que o usuário busque tópicos pelo título ou parte do título do mesmo.

**Ator:** Usuário Visitante ou Registrado

**Pré-Condição:** Não Há

### Fluxo Principal

1. O usuário seleciona a opção de busca
2. O usuário seleciona a opção de tópicos
3. O usuário digita o título do tópico ou parte do título do tópico a ser buscado
4. O sistema lista os tópicos que contém aquele título ou parte dele [FE01]
5. O caso de uso é encerrado

### Fluxo de Exceção - FE01
1. Se no passo 4 do fluxo principal nenhum tópico for encontrado com o título ou parte do título digitado, então deve ser mostrada uma mensagem que informe que nenhum tópico foi encontrado.
2. O fluxo retorna para o passo 5 do fluxo principal.