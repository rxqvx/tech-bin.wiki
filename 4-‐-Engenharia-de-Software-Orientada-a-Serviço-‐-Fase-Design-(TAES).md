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
- Segurança (Criptografia de dados)
- Desempenho (Leitura e escrita rápidas)
- Disponibilidade (Tempo operacional)
- Consistência/Integridade de dados
- Conformidade com Regulamentações (LGPD)

## SERVIÇO DADOS DE PAGAMENTO
- Escalabilidade (Grandes volumes de dados)
- Segurança (Criptografia de dados)
- Desempenho (Leitura e escrita rápidas)
- Disponibilidade (Tempo operacional)
- Consistência/Integridade de dados
- Conformidade com Regulamentações (LGPD)

## SERVIÇO CONSULTAR HISTÓRICO
- Escalabilidade (Grandes volumes de dados)
- Segurança (Criptografia de dados)
- Desempenho (Leitura e escrita rápidas)
- Disponibilidade (Tempo operacional)
- Consistência/Integridade de dados
- Conformidade com Regulamentações (LGPD)

## SERVIÇO TIPO DE RESÍDUO
- Auditabilidade (Gancho para o histórico)
- Escalabilidade (Grandes volumes de dados)
- Segurança (Criptografia de dados)
- Escalabilidade (Grandes volumes de dados)
- Segurança (Criptografia de dados)
- Disponibilidade (Tempo operacional)
- Desempenho (Leitura e escrita rápidas)
- Consistência/Integridade de dados
- Conformidade com Regulamentações (LGPD)

## SERVIÇO REALIZAR AGENDAMENTO
- Disponibilidade/Confiabilidade
- Integridade de dados
- Auditabilidade
- Segurança (Criptografia de dados)
- Desempenho (Rápido e eficaz)
- Disponibilidade (Tempo operacional)
- Consistência/Integridade de dados
- Conformidade com Regulamentações (LGPD)

## SERVIÇO DE REALIZAR PAGAMENTO
- Confiabilidade (Serviço 24H)
- Segurança (Criptografia de dados)
- Desempenho (Leitura e escrita rápidas)
- Resposta a eventos (Notificação de bancos)
- Consistência/Integridade de dados

## SERVIÇO USUÁRIO
- Escalabilidade (Grandes volumes de dados)
- Segurança (Criptografia de dados)
- Desempenho (Leitura e escrita rápidas)
- Confiabilidade (Serviço 24H)
- Resposta a eventos (Notificação de bancos)

## SERVIÇO NOTIFICAÇÃO DE COLETA
- Escalabilidade (Grandes volumes de dados)
- Segurança (Criptografia de dados)
- Desempenho (Leitura e escrita rápidas)
- Confiabilidade (Serviço 24H)
- Interoperabilidade (Capaz de funcionar com sistemas gerais de bancos)
- Resposta a eventos (Notificação de bancos)

# Elaborar os diagramas UML (Classe) dos serviços

![uml](https://github.com/rxqvx/tech-bin/assets/90738204/7eb5001d-e764-4f69-9214-1139b73f5833)
