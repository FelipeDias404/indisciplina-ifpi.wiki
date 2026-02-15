# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

# 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo.

![Diagrama de Classes](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Diagrama%20de%20Classes%20Final2.drawio&dark=auto#R%3Cmxfile%3E%3Cdiagram%20name%3D%22P%C3%A1gina-1%22%20id%3D%22zDgjZd9cgiX4YN-bUPBZ%22%3E7V1bd5u4Fv41Xqs5a%2BHFHfvRl6TtOu1Mp%2BmcaedNBsVWg8EV4Kb99UfiYkAoGDtc7eQhtmUspL2l%2Fe2rGCmL7dNbDHabj64F7ZEsWk8jZTmSZUVRVPJCW35FLZqmTqOWNUZW1CalDffoN4wbxbg1QBb0chf6rmv7aJdvNF3HgaafawMYuz%2Fzlz24dv6uO7CGhYZ7E9jF1n%2BQ5W%2Bi1olspO3vIFpvkjtLejy%2FLUgujmfibYDl%2Fsw0KbcjZYFd14%2FebZ8W0KbUS%2BgS%2Fe7umW8PA8PQ8av84K%2Bv5nf97Z9%2FucFv9R95qchTRxOUYi9xx57%2FK6HBHmIfEZLMbLR2SJPv7kbKHMSfbPhAfjl3yVUPdjjBB0RurMw3%2Fpa8LCXy9ucG%2BfB%2BB0za40%2ByVEgbvWrh2i6mfVAKChbAj29GsiKKmnh7N5IX4XtRvLu7Idd7PnYfYfKL8CtpOV%2FQnlzH5%2Fd0F%2F5FPUXvb%2BLr7%2BPpxczZAzuIZzuSdZtOaJcjgv4joIyabwFeIzLtmbh7OnwUQorM1LDJh0%2B%2BEBNnZhKyQjKuedoDebeOX8P7oKThby8YLZTRTMLIJW1gS6nkrLxd5mLCXsR2QNp2bNsG09Enuym5tZQdBWdyKxdbEAvxFzPPteniKRn7KTSK1klMpGKXAunKcbeQvJCryP97HyNnXTbJmu8OtwDZ3d3eh%2BQi1%2BmQAA7wzMPdl8CHl7XCRjIdE%2FADsjl%2FA7wgUgD47publigc3R5DE64g%2FsP10QORqeGGN8L%2FyrNDCQUUkcHwKSOhYyH%2FFpI94%2BNf5JJNFoe0WLD9TEFLmsRtCTrHH2NoFqSkAcSYuT70ncIKeRMjywkoo%2FUDZULMmE5FkY8m%2Bu3sjkET0v4Q%2FqV86A4oVknDwqW7yCHqBC7BiRX7%2B0vZxVGX3g44%2FMEB83GN3cCxBDNiIxVnPgaOlyzAeagwHr7L6Ax4vXpDlNRQYxCzb26id%2FR7aRK9T19vbp6VqR4Cu1Skvyd3T7kRTeE4k66Xehbwwa1D7m6BF9JwiAs9wos1IrIK4E9kw5O7Awu2hlhCZFd5ge0DPLMDp1aEkrQCQsmSnkMotQBRk6YgKrbnoFUwB4uY5QbYhCV9SUVwC3cUtEKDg6AY9jfu2iUM%2FeBSQAjR6zv0%2FV%2BxAQwC381jG3SsGTVnyUfTBp6HzKjxLkTB8BKPcMlPLnKoJhm3xdeIB1aRxjX0S2ag8%2FmHoQ18tM9TqHZWTC%2BMFelFWW5I1bkhKV2yQyohf8vam7QCEpQHrr2FgvTy9TQhXFfxZLuyaLfAx6FxtTQDGxTH8Zzu3PS4iCDwA684gL6Mj%2Bpd7501hp6Xci%2BveF3IEj3oN%2B%2BImuViZLbnEBAipSn0A%2BB75AftegN0xhtg5HUtZaI1BSg9cTqHsLFYDN4d8Bl6O7KKI9%2FxngZgrgNb4nmDcMqd%2BUwjeCFj%2BBQuZ%2BiZp%2BDdMGm%2FR17sRJ1ZoShyTAS8lj2pRHwQAYHIy2cYOAjUKjBljsA08gJTYCWmKjZlnEpqnSaR1oBJ9IT8r%2FHP6ftv9P1Yiz8tnzJfLX8lH1IzKjZWUxvqBFNVnrZkHP1tBPo378OH4N748R3fzv%2F99N9%2FBTl2WMThZ7BKSCoWGVTK2gw3KJc%2FgBVk4CyBvgM0sAi5RZZF%2B5gTtY3szVUc3yRbz0WOH85cm4%2B0ZQxqMTMlmQdmUuVtw6Vz%2FBNxbCiGzLhwStSKuPdPdLyZS9yHB4%2BsAZZXh0G8YGP1KTJB%2F4oKRxzC7pPCkboir0XVyM64Lzaaj3YdWtYWUXSItQQ4Q%2BjMaA0weNmAhrc845j2zqY2ZOuh7L27fv6u56hdynG1S5LYoIAiNaZ3TZp1RWdUoJXtmo%2BRDpQAs15QiTKIklfZKupKCgdDKmM6z3dQAcSTUM40zzXZYLqI6Bf%2FKpvGxnSk6fmOFJXpKKJCoaPaVIY6wxNFVfyKloTEcpLNP6m6JARNYi2xVpdEouzXIyaUa14TGiPcC6ysuiZ0Vt60vSb6Y1nc3c0Vna6SgpNzNdFULV0YfbAtuIlxl29mJF2%2BMC%2BHb70kND1JOeYl1qxwFepbaJ9pyvUfxuSg44E13FYfSr7DKveg8auNi8Gts0dsAOu8u2R7%2FUxzOBGZB3WDFSNjpw%2BXmpaHUc5dG4ak5w60yIIhLnY6Jkh4c8xmYanZUOyL2BRaDi30xvKM5DpNCnlaQJTaXLnJ%2B8iVa7Tiy%2B007SghZg8QW9eJLszxBR6Cj8%2FXwvQHyQ8B9ctH7whmMxPuyivnrjyI98B0oXeNbjALmYgIO%2FzeecDVkimaHkkHWbvRCGxEkw0ZQsw12HaUNhpHV2TIr3kitmkaGP4MkWMiq%2FWo9SlKdAc3rku5Yhy2RnLNwV%2FLmuK1QXjiPKikXOUDrkk9aKox3aat8%2FoC5Ieg%2BLfMN3yl6oXKEN8vMmG5oSUR6FM9LMd7atjFokg1qtKK3JYqLZer0qf46LpSlRNi9UFVVg19YoxOUJUVSVU0NZV4PVCV70GYnPw%2FhGlx6rXoy%2FGsexI9tpHz2J%2FRJK6mBUZXGtM2ycwxXSItK6xEK4QYtx5MTy2GJK2RiI9aQ%2BvGOEnFKvGECYqe94QJ5GfSNPvXFKbovcEUUdT1BXuwSD9TsT4enOnXVgceYcjHk4MJLRTM%2BjCw%2BpQXRbDkHcGSUT4O0h6w8oIbAzd8p%2FI48eRnpanGSFODSUyQpqkUrl%2BCGr2RoLo1MXS1KEFLtPKZpippTWwHsjWsIkgDzhesYCXlM2HVRH%2FkVD818I6kJvC8gMaXe0OPpGS1D%2BNpUrBPxhP9uJpcEOxjSRWzf3pDQl6Va3R6qcVcszpPR%2BCGgms8pSKq3qjdRSqxiYmCXjFZtS7PptphhWwemS34AIJwZzEIH9uCQ7CRZp7nIYdILyrMr8EsotDVEWx1iJg%2FAridUU67QRGlLojDDYJfkvV0UvmF3ljZq15JDFK5cKpYi3EnK9PiphOqLDmp1WdVUGY5wCmAYXPVRCazWTgUm9bPgEopUX1lwHg8%2Fs9ZTFCPMiGleVJx0NjZmcn%2BGyYPGtoECkv%2BskqDl5G%2FUgZBT8l%2F3vKvIoPUPP3laWP0rxRq7in9m1r%2BGrv8G8uoMdQBk188GwGkClvAYAJlhQqj%2BphQybF7cUw4vg8EZh8IWmMsmAyYBU2JIUFmvGCNKaLGoBXRpsivGS2Rf%2FKqg3LIrzKrvzEddDJkHbQ18kuNHQMxGbIO2ij%2BahOGB6yjvL6DtqqwoJXYNtRoqKfASvLNXOYf4dTDMyO%2FoJ27hMU6mZKA3gU7zNcY7NnzrF7mSVWLh9sXik5VZvPIujGu4cxV7vaJPamnFkbwYnnZc%2BOePWmCPWDODPA%2B%2FLLqQfXh52wPvILSTk4tkafiOBvpzZuBMntsbtVyCknV1XE2z%2FJIvw0XV3SYjVkiV5%2BRxP2Xt1xJewWSFVm8mXdVHhsdWteXwbBpmUNO8TnLx8aJNjKPKJMkmRGDdTjZuAiZWA%2B1JNboFaC0MnZmoXCSw%2BAJi6xnnbqQHIJ6FE2z3Es8bccQtswj9xzAMl49iQ0uVIZUmXGQSM0dAsVfUwMy3LOrTudh53mG%2FLS4yVV2jzNcSt2K9W%2FyAVnyDTGEE9xWGIawG1CuI8ODz49K4aWWin4m4NQzVzRDfMYY6UjN%2FITdB%2FrMFnyddnzZwxbbUOfKH1V4AURODv6NHv7wp%2Bni6PFKM3qURp3VijzdcMqIKRY2asnB4Yup%2FtQm6iKYSifVu8tLQ%2B%2BZmFoiDF%2Fdjr0TV9dTXB7mCVc5lqg22aXlZFchf1CoJYWHL7zOfLRpqcLWxOnEpT7jirZsl8dZi6wZwx4iWdVuldn6k0JPTdutZx5SWQqer0umeHC5xIoB%2Bdwz0NVjHTW8ZOQB5eoftaxri5cfs6wFrY6cHT5DKh1APhCGNFZMUTAilDpSCPkMGVAWZ2cMmbLVRbUktfH5MaCUzqP8aDLLR5IKp1g0xpM6H64ilz5dpW9RGL2iGtJWEIbRZvVzH8Qhycw5kRq7eurTTObit632x9cfn7%2BAvfXnu%2BXb9%2B%2BQ8KqYVNjibCZ3LTDIZcerWnKGWlLYfbWxQ69R4JY%2BuehV3pbJW52tpDjXDpyqR7C6YWmbzOMi9vd54pYT8j5WPFbXuWB8lrxmIRwXuSwACnXYHXx21Pkw7%2BTMN77MtRDYuo71ZUPd5BkxKeXkqaye7WLLLwebElywAH58kz7QWF4cToW5OcEpJ1cUz0145RTGCC1UllR%2BMCGL44WempbGtcJ7qSO3ibVWvrw08fZuiMtLZfPbzjWtBDZQ0GB%2BG395DagssyFkqVAprrLPtKyjSIrLD1m%2BIH40ZusqbMnGGe4s8hG7NLCcbidCts1H14L0iv8D%3C%2Fdiagram%3E%3C%2Fmxfile%3E)

# 3. Catálogo de Classes
A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.

|Classe|Descrição|Atributos Principais|
|------|---------|--------------------|
|Usuário|Superclasse abstrata que representa qualquer pessoa que interage com o sistema.|Nome, email, telefone,cpf|
|Coordenador|Subclasse de Usuário. Representante a autoridade que tem o poder de decidir e definir uma penalidade.|Siape|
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

