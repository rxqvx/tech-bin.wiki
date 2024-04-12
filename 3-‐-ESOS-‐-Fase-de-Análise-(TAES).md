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

## Operações candidatas a serviços a partir da análise dos fluxos dos casos de uso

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
- Realizar acesso ao aplicativo
- Obter histórico de agendamentos realizadas

## Operações candidatas do tobe e fluxos dos casos de uso

- Obter tipos de resíduos
- Obter opções de datas e horários disponíveis
- Gerenciamento de agendamentos
- Confirmação de coleta
- Gestão de pagamentos
- Registro e acesso
- Histórico de coletas

## Definição de Serviços Candidatos

**Entidade**

<< Usuários >> 
 * Inserir informações do usuário (dados de conta, acesso ao aplicativo).
 * Obter informações do usuário (dados de conta, acesso ao aplicativo).

<< Coletas >>
 * Inserir informações do Coletas  (agendamentos, confirmações, histórico).
 * Obter informações do Coletas  (agendamentos, confirmações, histórico).

**Tarefa**

<< Agendamento de Coletas >> 
 * Inserir informações do usuário.
 * Obter informações do usuário.


<< Confirmação de Coletas >> 
 * Inserir Confirmação de Coletas.

**Utilitários**

<< Pagamento >>
 * Inserir dados de pagamento
 * Inserir método de pagamento selecionado
 * Processar pagamento

<< Consulta de Datas >> 
 * Obter informações sobre datas e horários.
 * Listar datas e horários sobre o agendamento.

## Análise de Gaps

### Desenvolvimento

Os serviços de Gestão de Coletas e Confirmação de Coletas podem precisar ser desenvolvidos do zero, considerando especificidades do processo.
O Serviço de Pagamento talvez necessite de integrações customizadas com bancos ou sistemas de pagamentos existentes.

### Reuso

Serviços de Entidade como gestão de usuários podem muitas vezes ser adaptados a partir de soluções de terceiros que oferecem gestão de identidade e acesso.
Serviços utilitários, como consulta de datas, podem reutilizar soluções de calendário disponíveis comercialmente.