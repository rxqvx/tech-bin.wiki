## Operações candidatas a serviços a partir do modelo de processo To Be

- Obter tipos de resíduos a partir da grafia digitada para o usuário
- Obter opções de data e horarios disponiveis
- Inserir agendamento 
- Obter agendamentos pendentes
- Inserir confirmação do coletor da coleta realizada ou não realizada
- Inserir confirmação do usuário da coleta realizada ou não realizada
- Descontar valor pago do iptu do usuário
- Inserir confirmação da conclusão da coleta
- Validar Pagamento
- Notificar sucesso ou falha do pagamento ao usuário

## Operações candidatas a serviços a partir da análise dos fluxos dos casos de uso

- Consultar opções de data e horários disponíveis
- Consultar lista de agendamentos
- Consultar lista de agendamentos de coleta realizados
- Cadastrar agendamento
- Cadastrar usuário
- Remover usuário
- Editar usuário
- Consultar usuário
- Consultar tipos de resíduos a partir da grafia digitada para o usuário
- Cadastrar cartão
- Remover cartão
- Editar cartão
- Consultar cartão
- Consultar histórico de coletas realizadas
- Consultar histórico de agendamentos realizadas
- Validar Pagamento
- Insere dados de pagamento caso a escolha seja pix
- Escolher tipo de resíduo
- Selecionar data disponível
- Agendar data
- Confirmar coleta
- Selecionar coleta "to do"
- Confirmar coleta
- Enviar confirmação da coleta realizada ao aplicativo
- Enviar confirmação da coleta realizada ao usuário 
- Enviar notificação de sucesso da coleta
- Notificar sucesso ou falha do pagamento ao usuário


## Operações candidatas do to be e fluxos dos casos de uso

- Obter tipos de resíduos
- Obter opções de datas e horários disponíveis
- Gerenciamento de agendamentos
- Confirmação de coleta
- Gestão de pagamentos
- Registro e acesso
- Histórico de coletas
- Notificar sucesso ou falha do pagamento ao usuário


## Definição de Serviços Candidatos

### **Entidade**


#### AGENDAMENTO
  - Consultar opções de data e horários disponíveis
  - Consultar lista de agendamentos
  - Consultar lista de agendamentos de coleta realizados
  - Cadastrar agendamento

#### USUARIO
   - Cadastrar usuário
   - Remover usuário
   - Editar usuário
   - Consultar usuário

#### RESÍDUO 
   - Consultar tipos de resíduos a partir da grafia digitada para o usuário

#### PAGAMENTO 
   - Cadastrar cartão
   - Remover cartão
   - Editar cartão
   - Consultar cartão

#### HISTÓRICO 
   - Consultar histórico de coletas realizadas
   - Consultar histórico de agendamentos realizadas
------------------------------------------------------

### **Tarefa**


#### REALIZAR PAGAMENTO 
   - Validar Pagamento
   - Insere dados de pagamento caso a escolha seja pix

#### REALIZAR AGENDAMENTO 
   - Escolher tipo de resíduo
   - Selecionar data disponível
   - Agendar data
   - Confirmar coleta

#### REALIZAR COLETA
   - Selecionar coleta "to do"
   - Confirmar coleta
------------------------------------------------------   

### **Utilitários**

#### NOTIFICAÇÃO DE COLETA 
   - Enviar confirmação da coleta realizada ao aplicativo
   - Enviar confirmação da coleta realizada ao usuário 
   - Enviar notificação de sucesso da coleta

#### NOTIFICAÇÃO DE PAGAMENTO ####

  - Notificar sucesso ou falha do pagamento ao usuário


## Análise de Gaps

**AGENDAMENTO**

   - Obter opções de data e horários disponiveis: Buscar datas de agendamento por dia/mes/ano, buscar horários por hora e minuto, operação parcialmente realizada por banco de dados
   - Obter lista de agendamentos: Operação realizada parcialmente por banco de dados, buscar agendamentos por dia/mes/ano
   - Obter lista de coleta realizados: Operação realizada parcialmente por banco de dados, buscar coletas realizadas por dia/mês/ano
   - Inserir agendamento: Operação realizada por banco de dados, adicionar dados de agendamento

**USUARIO**

   - Insere dados para cadastro de conta: Operação realizada por banco de dados, adicionar dados pessoais
   - Realizar acesso ao aplicativo: Operação realizada parcialmente por banco de dados, validar credenciais

**PAGAMENTO**

   - Validar Pagamento: Operação realizada por uma API integrada com um sistema bancário, validar dados de pagamento
   - Insere dados do cartão de crédito: Operação realizada por banco de dados, adicionar dados de cartão de crédito
   - Descontar valor pago do iptu do usuário: Operação realizada por uma API integrada com o governo
   - Insere dados de pagamento caso a escolha seja pix: Operação realizada por banco de dados, adicionar dados de pagamento

**RESÍDUO**

    - Obter tipos de resíduos a partir da grafia digitada para o usuário: Operação realizada parcialmente por banco de dados, buscar tipos de residuos

**CONFIRMAÇÃO**

   - Inserir confirmação do coletor da coleta realizada ou não realizada: Operação realizada por banco de dados, adicionar status da coleta pelo lado do coletor
   - Inserir confirmação do usuário da coleta realizada ou não realizada:  Operação realizada por banco de dados, adicionar status da coleta pelo lado do usuário
   - Inserir confirmação da conclusão da coleta: Operação realizada por banco de dados, adicionar status da coleta
HISTÓRICO
   - Obter histórico de coletas realizadas:  Operação realizada parcialmente por banco de dados, buscar coletas realizada por dia/mes/ano
   - Obter histórico de AGENDAMENTOS realizadas: Operação realizada parcialmente por banco de dados, buscar agendamentos realizadas por dia/mes/ano
