# Project Company

Criando um Dashboard corporativo com integração com MySQL e Azure

OBS.: Após inúmeras tentativas falhas na implementação do Banco de Dados MySQL na Azure, optei por uma solução alternativa, realizando a criação e alimentação do Banco de Dados (modelo apresentado em aula: Company) diretamente pelo MySQL Workbench 8.0. Logo depois, realizei a sua conexão no Power BI e dei andamento ao projeto através dos seguintes passos...

---

## 1) Extração dos dados:

Ocorreu através do banco de dados *company*, anteriormente criado no MySQL - Workbench 8.0.

---

## 2) Transformação dos dados: 

Etapa realizada inteiramente no Power Query do Power BI.

2.1) Visualização dos dados com a ativação da “Qualidade da coluna”, “Distribuição das colunas” e “Perfil da Coluna”. Verificou-se que na tabela *employee* há uma pessoa classificada como “NULL”, na coluna “Super_ssn”, indicando que ela é a gerente.

2.2) Exclusão das colunas mais complexas, isto é, do tipo “Tabela” e “Registro”. Deixando apenas as colunas “simples”, com os valores a serem tratados e manipulados no Power BI.

2.3) Revisão dos cabeçalhos e dos tipos de dados em cada uma das colunas restantes. Foram alterados os tipos das colunas referentes aos números de identificação das pessoas de “Texto” para “Nº inteiro”. Além do tipo de coluna referente ao salário de “Nº Decimal” para “Nº Decimal Fixo”. 

2.4) Análise da consistência dos dados referentes a gerência: Após análise dos dados, pode-se afirmar que o único colaborador sem gerente (Super_ssn = NULL) é o próprio gerente, responsável pelo Departamento 1. Ficando então logo abaixo dele, mais dois supervisores, responsáveis pelos Departamentos 4 e 5. E o restante dos colaboradores são os supervisionados.  

2.5) Na tabela *employee*, realizou-se a transformação de três colunas (*Fname*, *Minit*, *Lname*) em uma (*Name*), através do uso da linguagem M em “Coluna Personalizada”, formando o nome completo dos colaboradores.

2.6) Associação entre colaborador e departamento: Junção das tabelas employee e departament, através de “Mesclar Consultas como Novas”. As tabelas foram combinadas por meio das colunas “Dno” e “Dnumber”, respectivamente. O tipo de junção foi “Externa Esquerda (todas a partir da primeira, correspondência a partir da segunda)”. A nova tabela criada foi renomeada como *employee x departament*. E as colunas desnecessárias foram excluídas e as restantes renomeadas.

2.7) Associação entre colaborador e gerente: Junção da tabela *employee* com ela mesma (*employee*), através de “Mesclar Consultas como Novas”. As tabelas foram combinadas por meio das colunas “Super_ssn” e “Ssn”, respectivamente. O tipo de junção foi “Externa Esquerda (todas a partir da primeira, correspondência a partir da segunda)”. A nova tabela criada foi renomeada como *employee x employee*. E as colunas desnecessárias foram excluídas e as restantes renomeadas. 

2.8) A partir da tabela *company employee x employee*, duplicou-se tal tabela a fim de agrupar os dados para descobrir quantos colaboradores existem por gerente. Foi utilizado o “Agrupar por”, no tipo “Básico” e com a operação “contar linhas”. A nova tabela criada foi renomeada como *gerente x colaboradores*. E suas colunas também foram renomeadas.

2.9) Combinação departamento-local: Junção das tabelas *departament* e *dept_locations*, através de “Mesclar Consultas como Novas”. As tabelas foram combinadas por meio das colunas “Dnumber” e “Dnumber”, respectivamente. O tipo de junção foi “Externa Direita (todas a partir da segunda, correspondência a partir da primeira)”. A nova tabela criada foi renomeada como *departament x dept_locations*. E as colunas desnecessárias foram excluídas e as restantes renomeadas. **OBS.: Neste caso, é permitido somente usar a mesclagem ao invés da atribuição de consultas, pois para se atribuir duas tabelas, tais devem possuir a estrutura de colunas idêntica (o que não se aplica neste caso). Ademais, as tabelas possuem uma coluna em comum (*Dnumber*), o que possibilita a mesclagem.** Por fim, realizou-se a transformação de duas colunas (*Dname*, *dept_locations.Dlocation*) em uma (*Departament_Local*), através do uso da linguagem M em “Coluna Personalizada”, formando a identificação única.

---

## 3) Carregamento dos dados: 

Criação do Dashboard Project Company no Power BI, atendendo as questões do desafio.

---

---

