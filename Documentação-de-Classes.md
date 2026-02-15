# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

# 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo.

![Diagrama de Classes do Sistema](https://github.com/user-attachments/assets/170cc25a-4708-4ee8-8179-8db0285e75cf

# 3. Catálogo de Classes
A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.

|Classe|Descrição|Atributos Principais|
|------|---------|--------------------|
|Usuário|Superclasse abstrata que representa qualquer pessoa que interage com o sistema.|Nome, email, telefone,cpf|
|Coordenador|Subclasse de Usuário. Representante a autoridade que tem o poder de decidir e definir uma penalidade.|Siape|
|ETEP|Subclasse de Usuário. Reapresenta o núcleo pedagógico da instituição.|SIAPE|
|Professor|Subclasse de Usuário. Orientador do aluno e autoridade que notifica ocorrência de Infrações.|Siape|
|Direção|Subclasse de Usuário. Reapresenta o Diretor Geral e Estudantil da instituição.|Siape|
|Aluno|Subclasse de Usuário. Representa o estudante que cometeu a infração.|Matricula, Turma|
|Responsável|Subclasse de Usuário. É o responsável legaL do estudante, podendo ser o pai, a mãe, avós, etc.|Nível de Parentesco|
|Histórico|Armazena informações já processadas sobre infrações e Penalidades do Aluno.|Observações|
|Infração|Representa a indisciplina cometida por um Aluno.|Descrição, Data e Hora|
|Tipo de Infração|Representa o tipo é grau de Infração.|Gravidade|
|Penalidade|Possível reposta a uma Infração, podendo o Aluno passar por uma advertência leve ou até mesmo ser posto a uma suspensão.|Descrição, Duração|
|Assinatura |Assinatura disponibilizada ao Aluno, Responsável e Direção para confirmação de ciência e penalidade ao discente.|Data, Hora|
|Notificação|Alerta ou sinal informativo nascido de uma infração.|Mensagem, Data de Envio e Recebimento|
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
|Responsável|nível de parentesco|String(50)|Nível de parentesco entre o responsável e o aluno|Obrigatório|
|Aluno|matricula|String(50)|Matrícula única do Aluno.|Chave primária|
||status|String(50)|Situação do Aluno|Opcional|
||Data de Ingresso|date| Data de entrada do Aluno na instituição| Obrigatório|
|Coordenador|siape|Int|Número administrativo de recursos humanos do Coordenador.|Obrigatório, Único|
||data de entrada|date|Data que o Coordenador entrou no sistema.|Obrigatório|
|Professor|siape|Int|Número administrativo de recursos humanos do Professor.|Obrigatório, Único|
||data de entrada|date|Data que o Professor entrou no sistema.|Obrigatório|
|ETEP|siape|Int|Número administrativo de recursos humanos do núcleo pedagógico.|Obrigatório, Único|
|Direção|siape|Int|Número administrativo de recursos humanos da Direção.|Obrigatório, Único|
||data de entrada|date|Data que o Direção entrou no sistema.|Obrigatório|
|Infração|descrição|String(500)|Descrição detalhada de como aconteceu a Infração.|Obrigatório|
||data e hora|String(50)|Data e Hora que aconteceu a Infração.|Obrigatório|
||status|String(50)|Situação da Infração.|Obrigatório|
|Tipo de Infração|gravidade|String(20)|Medida do quão ruim é a Infração.|Obrigatório|
|Notificação|mensagem|String(100)|Conteúdo significativo da Notificação.|Obrigatório|
||data de envio|date|Data que a Notificação foi enviada|Obrigatório|
||data de recebimento|date|Data que a Notificação foi recebida.|Obrigatório|
||lida|Bolean|Situação da Notificação se ela foi lida ou não.|Obrigatório|
|Penalidade|tipo|String(50)|Tipo da Penalidade conforme o regime interno.|Obrigatório|
||descrição|String(500)|Descrição de como é o porquê da Penalidade.|Obrigatório|
||duração|String(50)|Até quando o discente será posto a penalidade.|Obrigatório|
|Assinatura|data|date|Quando foi a assinatura.|Obrigatório|
||hora|Int|Que horas foi a assinatura.|Obrigatório|
||quem assinou|String(20)|Quem assinou a assinatura.|Obrigatório|
|Histórico|observações|String(100)|Notas e pontuações de cada coisa dentro do histórico.|Obrigatório|
|Sala Virtual|link|String(300)|Endereço virtual da Sala.|Obrigatório|
||data e hora de criação|String(50)|Data e Hora da criação da Sala Virtual.|Obrigatório|
|Reunião|link|String(300)|Endereço virtual da Reunião.|Obrigatório|
||data e hora|String(50)|Data e Hora que aconteceu a reunião.|Obrigatório|
||assunto|String(200)|Do que se trata a reunião.|Obrigatório|
||status|String(50)|Situação da reunião.|Obrigatório|
|Mensagem|conteúdo|String(500)|Significado da mensagem.|Obrigatório|
||data e hora|String(50)|Data e Hora que a mensagem foi enviada ou recebida.|Obrigatório|
||lida|Bolean|Situação da Mensagem se ela foi lida ou não.|Opcional|

