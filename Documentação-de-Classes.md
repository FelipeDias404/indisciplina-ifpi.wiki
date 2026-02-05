# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

# 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo.

# 3. Catálogo de Classes
A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.

|Classe|Descrição|Atributos Principais|
|------|---------|--------------------|
|Pessoa|Superclasse abstrata que representa qualquer pessoa que interage com o sistema.|Nome, email, telefone,cpf|
|Usuário| Representação da entidade pessoa dentro do sistema|Login, senha, ativo|
|Aluno|Subclasse de Pessoa. Representa o estudante que cometeu a infração.|matricula, turma|
|Responsável|Subclasse de Pessoa. É o responsável lega do estudante, podendo ser o pai, a mãe, avós, etc.|Nível de Parentesco|
|Servidor|Subclasse de Pessoa. Representa o profissional que atua no Instituto, como Professor(a), Coordenador(a), Pedagogo(a), etc.| Siape|
|Histórico|Armazena informações já processadas sobre infrações, Advertências e Penalidades do Aluno.|Observações|
|Infração|Representa a indisciplina cometida por um aluno|Descrição, Gravidade e Data|
|Advertência|Consequência de infração, podendo ser aplicado ao Aluno uma Advertência oral ou escrita.Porém, sem ainda uma punição de fato.|Tipo, Data|
|Penalidade|Possível reposta a uma Infração e Advertência graves, podendo o Aluno ser posto a uma atividade educativa ou até mesmo a uma suspensão.|Descrição, Duração|



# 4. Dicionário de Dados
Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.

|Classe|Atributo|Tipo|Descrição|Regras/Restrições|
|------|--------|----|---------|-----------------|
|Pessoa|nome|String(100)|Nome completo da pessoa.|Obrigatório|
||email|String(100)|Email para login e notificações.|Obrigatório,Único|
||||||
|Aluno|matricula|String(50)|Matrícula única do aluno.|Chave primária|
||||||