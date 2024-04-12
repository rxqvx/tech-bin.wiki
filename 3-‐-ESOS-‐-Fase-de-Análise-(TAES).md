*To Be*

- Obter tipos de resíduos a partir da grafia digitada para o usuário
- Obter opções de data e horarios disponiveis
- Inserir agendamento 
- Obter agendamentos pendentes
- Inserir confirmação do coletor da coleta realizada ou não realizada
- Inserir confirmação do usuário da coleta realizada ou não realizada
- Descontar valor pago do iptu do usuário
- Inserir confirmação da conclusão da coleta

*Caso de uso*

- Obter tipos de resíduo
- Obter datas e horários disponíveis
- Insere dados de pagamento caso a escolha seja pix
- Obter lista de agendamentos
- Obter lista de agendamentos de coleta realizados
- Obter acesso ao aplicativo
- Insere agendamento de coleta selecionada
- Insere confirmação de coleta realizada
- Obter histórico de coletas realizadas
- Insere dados do cartão de crédito
- Insere dados para cadastro de conta

*Operações candidatas do tobe e fluxos dos casos de uso*

- Obter tipos de resíduos
- Obter opções de datas e horários disponíveis
- Gerenciamento de agendamentos
- Confirmação de coleta
- Gestão de pagamentos
- Registro e acesso
- Histórico de coletas

*Definição de Serviços Candidatos*

**Entidade**

- << Serviço de Usuários >> 
 * Inserir informações do usuário (dados de conta, acesso ao aplicativo).
 * Obter informações do usuário (dados de conta, acesso ao aplicativo).

- << Serviço de Coletas >>
 * Inserir informações do Coletas  (agendamentos, confirmações, histórico).
 * Obter informações do Coletas  (agendamentos, confirmações, histórico).

** Tarefa **

- << Serviço de Agendamento de Coletas >> 
 * Inserir informações do usuário.
 * Obter informações do usuário.


- << Serviço de Confirmação de Coletas >> 
 * Inserir Confirmação de Coletas.

** Utilitários **

- << Serviço de Pagamento >>
 * Inserir dados de pagamento
 * Inserir método de pagamento selecionado
 * Processar pagamento

- << Serviço de Consulta de Datas >> 
 * Obter informações sobre datas e horários.
 * Listar datas e horários sobre o agendamento.

