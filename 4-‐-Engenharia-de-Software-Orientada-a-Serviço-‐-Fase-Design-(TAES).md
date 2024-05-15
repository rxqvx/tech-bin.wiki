# Especifição dos Esquemas de Mensagens dos serviços
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/T-Gamer/AppData/Local/Packages/oice_16_974fa576_32c1d314_389b/AC/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/T-Gamer/AppData/Local/Packages/oice_16_974fa576_32c1d314_389b/AC/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<body link="#0563C1" vlink="#954F72">


Entidade |   | Tarefa |   | Utilitários
-- | -- | -- | -- | --
<< Mensagem >> |   | << Mensagem >> |   | << Mensagem >>
AGENDAMENTO |   | REALIZAR PAGAMENTO |   | << NOTIFICAÇÃO DE COLETA >>
id_agendamento int |   | id_pagamento int |   | id_agendamento int
datetime_agendamento datetime |   | id_agendamento int |   | estado_agendamento int
id_coletor int |   | data_cobranca date |   | mensagem_estado_coleta string
id_usuario int |   |   |   |  
  |   | << Mensagem >> |   | << Mensagem >>
<< Mensagem >> |   | REALIZAR AGENDAMENTO |   | << NOTIFICAÇÃO DE PAGAMENTO >>
USUARIO |   | id_usuario int |   | mensagem_estado_pagamento string
id_usuario int |   | datetime_agendamento datetime |   | id_pagamento int
login string |   |   |   |  
password string |   | << Mensagem >> |   |  
email string |   | REALIZAR COLETA |   |  
nome string |   | id_agendamento_selecionado id |   |  
endereco string |   | id_coletor int |   |  
CEP string |   | estado_agendamento int |   |  
numero_contato string |   |   |   |  
tipo_usuario int |   |   |   |  
  |   |   |   |  
<< Mensagem >> |   |   |   |  
RESIDUO |   |   |   |  
id_residuo int |   |   |   |  
tipo_residuo string |   |   |   |  
  |   |   |   |  
<< Mensagem >> |   |   |   |  
HISTÓRICO |   |   |   |  
id_historico int |   |   |   |  
agendamento_id int |   |   |   |  
estado_agendamento int |   |   |   |  
  |   |   |   |  
<< Mensagem >> |   |   |   |  
PAGAMENTO |   |   |   |  
id_pagamento int |   |   |   |  
numero_cartao string |   |   |   |  
cvc string |   |   |   |  
data_vencimento date |   |   |   |  
nome_cartao string |   |   |   |  
cpf string |   |   |   |  
tipo_cartao int |   |   |   |  
cartao_valido boolean |   |   |   |  
id_usuario int |   |   |   |  



</body>

</html>

# Especificar as Interfaces dos Serviços 

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/T-Gamer/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/T-Gamer/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<body link="#467886" vlink="#96607D">


Entidade |   | Tarefa |   | Utilitarios |   |   |  
-- | -- | -- | -- | -- | -- | -- | --
<<Interface serviço>> |   | <<Interface serviço>> |   | <<Interface serviço>> |   |  
AGENDAMENTO |   | REALIZAR PAGAMENTO |   | NOTIFICAÇÃO DE COLETA |   |  
+Vizualisar datas de agendamento/coleta |   | +Pagar |   | +Notificar coleta |   |   |  
=> input: mes: string |   | => input: EscolherCartao: TipoPagamento |   | => input: notificação :   RealizarColeta |  
<= output: ListadeAgendamentos/Coleta:   Array |   | <= output: notificação:   NOTIFICACAO DE PAGAMENTO |   |   |   |   |  
  |   | ====================== |   |   |   |   |   |  
  |   | => input: Dadosusuario: string |   |   |   |   |   |  
  |   | <= output: QRCODE: RealizarPagamento |   | <<Interface serviço>> |   |  
<<Interface serviço>> |   |   |   | NOTIFICAÇÃO DE PAGAMENTO |   |  
USUARIO |   |   |   | + Notificar Pagamento |   |  
+Logar usuario/coletor |   | <<Interface serviço>> |   | `=> input: notificação :   RealizarPagamento
=> input: credenciais: SERVIÇO USUARIO |   | REALIZAR AGENDAMENTO |   |   |   |   |   |  
+CadastrarUsuario/Coletor |   | + Obter data de agendamento |   |   |   |   |   |  
=> input: credenciais: DadosUsuario |   | => input: mes: string |   |   |   |   |   |  
  |   | <= output: residuo: Agendamento |   |   |   |   |   |  
<<Interface serviço>> |   | + Escolher data desejada |   |   |   |   |   |  
RESIDUO |   | => input: data : agendamento |   |   |   |   |   |  
+Mostrar Residuos |   |   |   |   |   |   |   |  
=> input: informações: RESIDUOS |   |   |   |   |   |   |   |  
<= output: RESIDUOS: RESIDUOS array |   |   |   |   |   |   |   |  
  |   | <<Interface serviço>> |   |   |   |   |   |  
<<Interface serviço>> |   | REALIZAR COLETA |   |   |   |   |   |  
TipoPAGAMENTO |   | + Ver Coletas pendentes |   |   |   |   |   |  
+Cadastrar dados de pagamento |   | => input: dia: string |   |   |   |   |   |  
=> input: dadoscartao: string |   | <= output: ColetasPendentes: array |   |   |   |   |   |  
<=   output: notificação: TipoPagamentoCadastrado |   |   |   |   |   |   |  
  |   |   |   |   |   |   |   |  
  |   |   |   |   |   |   |   |  
  |   |   |   |   |   |   |   |  
<<Interface serviço>> |   |   |   |   |   |   |   |  
HISTORICO |   |   |   |   |   |   |   |  
+CONSULTAR HISTORICO |   |   |   |   |   |   |   |  
=> input: informações: HISTORICO |   |   |   |   |   |   |   |  
<= output: Historico: array |   |   |   |   |   |   |   |  



</body>

</html>


# Especificação das Políticas e SLA's das Operações dos Serviços


## SERVIÇO CONSULTAR AGENDAMENTO
- Escalabilidade (Grandes volumes de dados)
- Segurança (Criptografia de dados) que de alguma forma proteja/dificulte o app/pagina de ataques externos
- Desempenho (Leitura e escrita rápidas trazendos resultados sempre em "real time" menos de 1/2 segundos seria aceitável)
- Disponibilidade/confiabilidade ou Tempo operacional para Servidor/Banco de dados 99% do tempo ativo (1% para atualizações manutenções e etc.)
- Consistência/Integridade de dados (Não duplicar contas para 1 CPF, não ter/permitir alteração de dados por engano ou equivoco)
- Conformidade com Regulamentações (LGPD)

## SERVIÇO DADOS DE PAGAMENTO
- Escalabilidade (Grandes volumes de dados)
- Segurança (Criptografia de dados) que de alguma forma proteja/dificulte o app/pagina de ataques externos alterações na conta de recebimento.
- Desempenho (Leitura e escrita rápidas trazendos resultados sempre em "real time" menos de 1/2 segundos seria aceitável)
- Disponibilidade (Tempo operacional)Sevidor/Banco de dados  99% DO tempo ativo(1% para atualizações manutenções e etc.)
- Consistência/Integridade de dados (Não duplicar contas para 1 CPF, não ter/permitir alteração de dados por engano ou equivoco)
- Conformidade com Regulamentações (LGPD)

## SERVIÇO CONSULTAR HISTÓRICO
- Escalabilidade (Grandes volumes de dados)
- Segurança (Criptografia de dados) que de alguma forma proteja/dificulte o app/pagina de ataques externos alterações na conta de recebimento.
- Desempenho (Leitura e escrita rápidas trazendo resultados sempre em "real time" menos de 1/2 segundos seria aceitável)
- Disponibilidade/confiabilidade ou Tempo operacional para Servidor/Banco de dados 99% do tempo ativo (1% para atualizações manutenções e etc.)
- Consistência/Integridade de dados (Não duplicar/repetir históricos para CPFs diferentes, não ter/permitir alteração de dados por engano ou equivoco)
- Conformidade com Regulamentações (LGPD)

## SERVIÇO TIPO DE RESÍDUO
- Registros de LOG (Utilização futura no histórico)
- Segurança (Criptografia de dados) que de alguma forma proteja/dificulte o app/pagina de ataques externos alterações na conta de recebimento.
- Escalabilidade (Grandes volumes de dados)
- Segurança (Criptografia de dados) que de alguma forma proteja/dificulte o app/pagina de ataques externos alterações na conta de recebimento.
- Disponibilidade/confiabilidade ou Tempo operacional para Servidor/Banco de dados 99% do tempo ativo (1% para atualizações manutenções e etc.)
- Desempenho (Leitura e escrita rápidas trazendo resultados sempre em "real time" menos de 1/2 segundos seria aceitável)
- Consistência/Integridade de dados (Não retornar resíduos inexistentes ou não aceitar tipos de resíduos diferentes dos informados)
- Conformidade com Regulamentações (LGPD)

## SERVIÇO REALIZAR AGENDAMENTO
- Disponibilidade/confiabilidade ou Tempo operacional para Servidor/Banco de dados 99% do tempo ativo (1% para atualizações manutenções e etc.)
-Competitividade (Na hora de selecionar um horário deve haver um certo tipo de fila com limite máximo dependendo da tamanho do app)
- Integridade de dados
- Registro de Log (Utilização futura)
- Segurança (Criptografia de dados) que de alguma forma proteja/dificulte o app/pagina de ataques externos alterações na conta de recebimento.
- Desempenho (Leitura e escrita rápidas trazendo resultados sempre em "real time" menos de 1/2 segundos seria aceitável)
- Consistência
- Conformidade com Regulamentações (LGPD)

## SERVIÇO DE REALIZAR PAGAMENTO
- Disponibilidade/confiabilidade ou Tempo operacional para Servidor/Banco de dados 99% do tempo ativo (1% para atualizações manutenções e etc.)
- Segurança (Criptografia de dados) que de alguma forma proteja/dificulte o app/pagina de ataques externos alterações na conta de recebimento.
- Desempenho (Leitura e escrita rápidas trazendo resultados sempre em "real time" menos de 1/2 segundos seria aceitável)
- Consistência/Integridade de dados (Se os dados não foram corrompidos por fator externo durante os eventos)

## SERVIÇO DE REALIZAR COLETA
- Disponibilidade/confiabilidade ou Tempo operacional para Servidor/Banco de dados 99% do tempo ativo (1% para atualizações manutenções e etc.)
- Segurança (Criptografia de dados) que de alguma forma proteja/dificulte o app/pagina de ataques externos alterações na conta de recebimento.
- Consistência/Integridade de dados (Se os dados não foram corrompidos por fator externo durante os eventos)

## SERVIÇO USUÁRIO
- Escalabilidade (Grandes volumes de dados)
- Segurança (Criptografia de dados) que de alguma forma proteja/dificulte o app/pagina de ataques externos alterações na conta de recebimento.
- Desempenho (Leitura e escrita rápidas trazendo resultados sempre em "real time" menos de 1/2 segundos seria aceitável)
- Confiabilidade (Serviço 24H que não cai facilmente apenas durante manutenções)
- Resposta a eventos (Notificação de bancos em até 5 minutos seriam aceitáveis)

## SERVIÇO NOTIFICAÇÃO DE COLETA
- Escalabilidade (Grandes volumes de dados)
- Segurança (Criptografia de dados) que de alguma forma proteja/dificulte o app/pagina de ataques externos alterações na conta de recebimento.
- Desempenho (Leitura e escrita rápidas trazendo resultados sempre em "real time" menos de 1/2 segundos seria aceitável)
- Confiabilidade (Serviço 24H que não cai facilmente apenas durante manutenções)
- Interoperabilidade (Capaz de funcionar com sistemas gerais de bancos)
- Resposta a eventos (Notificação de bancos em até 5 minutos seriam aceitáveis)

## SERVIÇO NOTIFICAÇÃO DE PAGAMENTO
- Escalabilidade (Grandes volumes de dados)
- Segurança (Criptografia de dados) que de alguma forma proteja/dificulte o app/pagina de ataques externos alterações na conta de recebimento.
- Desempenho (Leitura e escrita rápidas trazendo resultados sempre em "real time" menos de 1/2 segundos seria aceitável)
- Confiabilidade (Serviço 24H que não cai facilmente apenas durante manutenções)
- Interoperabilidade (Capaz de funcionar com sistemas gerais de bancos)
- Resposta a eventos (Notificação de bancos em até 5 minutos seriam aceitáveis)

# Elaborar os diagramas UML (Classe) dos serviços

## Realizar agendamento

![RealizarAgendamento](https://github.com/rxqvx/tech-bin/assets/90738204/8facdc04-ada7-4071-824a-add5ff26b90d)

## TipoResiduo (deprecated service name)

![TipoResiduo](https://github.com/rxqvx/tech-bin/assets/90738204/16d5974c-94ba-4a93-b2f6-4b8984a04da5)

## Agendamento

![DIAGRAMA UML  AGENDAMENTO drawio](https://github.com/rxqvx/tech-bin/assets/55627429/0fa759d1-2818-4ed1-a134-1553a23105f0)


## Pagamento

![DIAGRAMA UML Pagamento drawio](https://github.com/rxqvx/tech-bin/assets/55627429/f3b5ba34-aafd-4f23-90c3-972c11a114b7)

## Usuário
![DIAGRAMA UML Usuário drawio](https://github.com/rxqvx/tech-bin/assets/76178999/1c8f8477-34b5-4386-b48d-961c3cb36ff9)

## Histórico
![DIAGRAMA UML Histórico drawio](https://github.com/rxqvx/tech-bin/assets/76178999/4ecc7ca2-5047-4c26-905e-d2a53362cddd)

## Realizar Pagamento

![DIAGRAMA UML rESIDUO drawio](https://github.com/rxqvx/tech-bin/assets/55627429/afb51c36-02d5-49aa-a050-758debfa64cf)

## Notificação de Pagamento

![Cópia do DIAGRAMA UML rESIDUO drawio](https://github.com/rxqvx/tech-bin/assets/55627429/ac31c0cc-60bf-4069-9c80-3f343fdba80c)

## Realizar Coleta

![Cópia do Cópia do DIAGRAMA UML rESIDUO drawio](https://github.com/rxqvx/tech-bin/assets/55627429/7d0d95f4-700a-4db4-b8eb-e6b54df54261)

## Notificação de Coleta

![DIAGRAMA UML  AGENDAMENTO drawio (1)](https://github.com/rxqvx/tech-bin/assets/55627429/98bf02e8-e9ec-4950-87ec-74036db2bfee)


