# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

# 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo.

# 3. Catálogo de Classes
A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.

|Classe|Descrição|Atributos Principais|
|------|---------|--------------------|
|Pessoa|Superclasse abstrata que representa qualquer pessoa que interage com o sistema.|Nome, email, telefone,cpf|
|Usuário| Representação da entidade Pessoa dentro do sistema.|Login, senha|
|Aluno|Subclasse de Pessoa. Representa o estudante que cometeu a infração.|Matricula, Turma|
|Responsável|Subclasse de Pessoa. É o responsável legaL do estudante, podendo ser o pai, a mãe, avós, etc.|Nível de Parentesco|
|Servidor|Subclasse de Pessoa. Representa o profissional que atua no Instituto, como Professor(a), Coordenador(a), Pedagogo(a), etc.| Siape|
|Cargo|Representa onde determinado Servidor atua, trabalha no instituto.|Nome, Descrição, Nível de Acesso|
|Curso|Principal elo entre Aluno e Responsável. Nele é onde o professor passa conhecimento ao aluno|Nome, Código|
|Histórico|Armazena informações já processadas sobre infrações, Advertências e Penalidades do Aluno.|Observações|
|Infração|Representa a indisciplina cometida por um Aluno|Descrição, Gravidade e Data|
|RegistroDeOcorrencia|Ação feita pelo Servidor ao ter noção que um aluno cometeu uma Infração.|Descrição, Data, Hora|
|Advertência|Consequência de infração, podendo ser aplicado ao Aluno uma Advertência oral ou escrita.Porém, sem ainda uma punição de fato.|Tipo, Data|
|Penalidade|Possível reposta a uma Infração e Advertência grave, podendo o Aluno ser posto a uma atividade educativa ou até mesmo a uma suspensão.|Descrição, Duração|
|Assinatura de Ciência|Assinatura disponibilizada ao Aluno e seu Responsável quando lhe é aplicado uma penalidade.|Data, Hora|
|Notificação|Alerta ou sinal informativo dado a uma Pessoa no seu papel de usuário do sistema.|Mensagem, Data de Envio|
|Sala Virtual|Local no sistema onde serão feitas reuniões.|Link, Data e Hora de Criação|
|Reunião|Roda de conversa entre o responsável e colegiado.|Data e Hora, Assunto, Status|
|Mensagem|Uma das formas dos integrantes da reunião de se comunicarem.|Conteúdo, Data e Hora|

# 4. Dicionário de Dados
Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.

|Classe|Atributo|Tipo|Descrição|Regras/Restrições|
|------|--------|----|---------|-----------------|
|Pessoa|nome|String(100)|Nome completo da pessoa.|Obrigatório|
||email|String(100)|Email para login e notificações.|Obrigatório,Único|
||||||
|Aluno|matricula|String(50)|Matrícula única do aluno.|Chave primária|
||||||