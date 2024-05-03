## Especifição dos Esquemas de Mensagens dos serviços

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

<body link="#0563C1" vlink="#954F72">


Entidade | Tarefa |   |   | Utilitários |   |  
-- | -- | -- | -- | -- | -- | --
<< Mensagem >> | << CONSULTAR HISTÓRICO >> |   |   | << SERVIÇO DE   COLETA >>
<< SERVIÇO AGENDAMENTO   >> | data_coleta, data_agendamento date |   |   | statuscollector   boolean |  
dAgendamento date | status string |   |   | statususer boolean |  
is_agendamento_available   boolean | type int |   |   | id_coleta int |   |  
  | endereco_usuario char |   |   | id_agendamento int |  
  | endereco_coletor char |   |   |   |   |   |  
  | id_coletor |   |   | << SERVIÇO DE   PAGAMENTO >>
  | id_usuario |   |   | status_message string |  
<< Mensagem >> |   |   |   |   |   |   |  
<< SERVIÇO USUARIO   >> | << REALIZAR PAGAMENTO >> |   |   |   |   |   |  
login string | n_cartao string |   |   |   |   |   |  
password string | cvc int |   |   |   |   |   |  
e-mail e-mail | valid_date date |   |   |   |   |   |  
nome string | nome_cartao string |   |   |   |   |   |  
endereço string | cpf string |   |   |   |   |   |  
CEP int | codigopix string |   |   |   |   |   |  
numero_contato string | is_pagamento_valid boolean |   |   |   |   |   |  
type_user var |   |   |   |   |   |   |  
  |   |   |   |   |   |   |  
<< RESÍDUO >> |   |   |   |   |   |   |  
tipo_residuo string |   |   |   |   |   |   |  
id_residuo int |   |   |   |   |   |   |  



</body>

</html>

## Especificação das Políticas e SLA's das Operações dos Serviços

# Serviços e suas Características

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
