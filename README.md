# Sistema Clínica

**Problema e público.** Uma clínica precisa oferecer um caminho claro para quem procura atendimento e manter as tarefas da equipe separadas do site público. Este projeto reúne um portal voltado ao paciente e interfaces distintas para profissionais da clínica, com telas para recepção, equipe médica e TI.

**Como funciona.** Na página inicial, o paciente encontra a chamada para o agendamento e atalhos para exames, corpo clínico e unidades. O portal tem telas para cadastro, login, recuperação de senha e área do paciente. O backend define operações de cadastro, verificação de e-mail e login. A equipe usa um fluxo próprio de autenticação para as rotinas internas. Por exemplo, uma pessoa pode consultar as opções de atendimento sem precisar abrir o painel da recepção.

**Como as partes se conectam.** O repositório separa a interface do paciente, os componentes do painel interno, a API e os arquivos SQL. As telas interagem com a API para operações de conta. A API consulta o PostgreSQL por meio do driver `pg`, e os scripts SQL definem as estruturas de dados do sistema.

**Tecnologias.** React monta as telas do portal e React Router cuida da navegação. HTML e CSS definem a estrutura e a apresentação. Node.js executa a API; Express organiza as rotas e recebe os pedidos das interfaces. PostgreSQL guarda os registros estruturados. O GitHub registra implantações em Vercel e Railway.

**Escopo.** O site público pôde ser aberto, mas as rotinas internas, o agendamento de ponta a ponta e o processamento de dados não foram testados nesta revisão.
