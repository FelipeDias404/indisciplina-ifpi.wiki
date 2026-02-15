# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

# 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo.

# 3. Catálogo de Classes
A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.

|Classe|Descrição|Atributos Principais|
|------|---------|--------------------|
|Usuário|Superclasse abstrata que representa qualquer pessoa que interage com o sistema.|Nome, email, telefone,cpf|
|Aluno|Subclasse de Usuário. Representa o estudante que cometeu a infração.|Matricula, Turma|
|Responsável|Subclasse de Usuário. É o responsável legaL do estudante, podendo ser o pai, a mãe, avós, etc.|Nível de Parentesco|
|Histórico|Armazena informações já processadas sobre infrações e Penalidades do Aluno.|Observações|
|Infração|Representa a indisciplina cometida por um Aluno|Descrição, Gravidade e Data|
|Penalidade|Possível reposta a uma Infração, podendo o Aluno passar por uma advertência leve ou até mesmo ser posto a uma suspensão.|Descrição, Duração|
|Assinatura |Assinatura disponibilizada ao Aluno, Responsável e Direção para confirmação de ciência e penalidade ao discente.|Data, Hora|
|Notificação|Alerta ou sinal informativo nascido de uma infração.|Mensagem, Data de Envio|
|Sala Virtual|Local no sistema onde serão feitas reuniões.|Link, Data e Hora de Criação|
|Reunião|Roda de conversa entre o responsável e colegiado.|Data e Hora, Assunto, Status|
|Mensagem|Uma das formas dos integrantes da reunião de se comunicarem.|Conteúdo, Data e Hora|

# 4. Dicionário de Dados
Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.

|Classe|Atributo|Tipo|Descrição|Regras/Restrições|
|------|--------|----|---------|-----------------|
|Usuário|nome|String(100)|Nome completo da pessoa.|Obrigatório|
||email|String(100)|Email para login e notificações.|Obrigatório,Único|
||CPF|String(50)|Documento de comprovação física do Usuário|Obrigatório,Único|
|Aluno|matricula|String(50)|Matrícula única do aluno.|Chave primária|
||status|String(50)|Situação do Aluno|Opcional|
||Data de Ingresso| Int| Data de entrada do aluno na instituição| Obrigatório|