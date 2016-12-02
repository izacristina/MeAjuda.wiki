# UC15 - Visualizar Perfis das escolas

**Descrição:** Permite que o usuário visualize informações de uma escola.

**Ator:** Usuário Visitante ou Registrado

**Pré-Condição:** O usuário deve ter listado as escolas através de um ranking ou de pesquisa

### Fluxo Principal

1. O usuário seleciona uma escola 
3. O sistema deve mostrar nome, e-mail, telefone, endereço, cidade, UF e a esfera administrativa da escola [FE01]
4. O caso de uso é encerrado

### Fluxo de Exceção - FE01
1. Se no passo 3 do fluxo principal alguma das informações não estiver disponível deve ser mostrado "Não informado".
2. O fluxo retorna para o passo 4 do fluxo principal.