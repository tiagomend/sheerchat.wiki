# Caso de Uso: Pesquisar Usuário

**1. Nome do Caso de Uso:**
Pesquisar Usuário

**2. Escopo:**
Aplicação SheerChat

**3. Nível:**
Usuário-Objetivo (User-goal)

**4. Ator Primário:**
Usuário

**5. Interessados e Interesses:**

* **Usuário:** deseja localizar outro usuário para iniciar contato ou iniciar uma conversa.
* **Sistema (SheerChat):** deve retornar resultados relevantes, corretos e rápidos de acordo com os critérios de pesquisa.
* **Administrador do Sistema:** deseja manter a integridade dos dados de pesquisa e evitar abusos (ex.: consultas excessivas ou maliciosas).

**6. Pré-condições:**

* O usuário deve estar autenticado no sistema.
* O sistema deve ter usuários previamente cadastrados para possibilitar a pesquisa.

**7. Pós-condições de Sucesso (Garantia de Sucesso):**

* O sistema apresenta ao usuário uma lista de resultados compatíveis com o termo pesquisado.
* O usuário pode visualizar dados básicos do resultado (ex.: nome, foto e e-mail/username).

**8. Pós-condições Mínimas (Garantia Mínima):**

* O sistema retorna uma mensagem de “nenhum usuário encontrado”, caso não haja correspondências.
* Nenhuma informação sensível é exibida indevidamente.

**9. Cenário Principal (Fluxo Básico):**

1. O usuário acessa a funcionalidade de pesquisa.
2. O sistema apresenta um campo de entrada para digitar o termo da pesquisa (nome ou e-mail).
3. O usuário insere o termo da pesquisa.
4. O sistema valida a entrada (verifica se não está vazia e se segue o formato esperado).
5. O sistema consulta a base de dados de usuários.
6. O sistema exibe a lista de resultados compatíveis com o termo informado.
7. O usuário visualiza os resultados e pode selecionar um usuário encontrado.
8. O caso de uso termina com sucesso.

**10. Extensões (Fluxos Alternativos):**

* **4a. Campo vazio:**

  1. O sistema informa que o campo de pesquisa não pode estar vazio.
  2. O fluxo retorna ao passo 3.

* **5a. Falha de comunicação com a base de dados:**

  1. O sistema exibe mensagem de erro técnico.
  2. O caso de uso termina sem apresentar resultados.

* **6a. Nenhum resultado encontrado:**

  1. O sistema informa “nenhum usuário encontrado para o termo pesquisado”.
  2. O fluxo termina.

**11. Requisitos Especiais:**

* O sistema deve permitir pesquisa parcial por nome (ex.: buscar por “Ana” retorna “Ana Silva”, “Ana Clara”).
* O sistema deve ser responsivo, exibindo resultados em tempo adequado (tempo aceitável de resposta).
* O sistema deve exibir apenas informações básicas públicas do usuário pesquisado.

**12. Frequência de Ocorrência:**
Alta – realizado frequentemente por usuários que desejam expandir sua rede de contatos.

**13. Questões em Aberto:**

* A pesquisa será sensível a maiúsculas/minúsculas?
* O sistema suportará autocomplete ou sugestão de usuários enquanto o termo é digitado?
* Haverá limitação de quantidade de resultados exibidos por pesquisa?