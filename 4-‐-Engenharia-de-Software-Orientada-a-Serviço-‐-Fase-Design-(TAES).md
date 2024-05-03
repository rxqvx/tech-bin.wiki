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
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.79in .51in .79in .51in;
	mso-header-margin:.31in;
	mso-footer-margin:.31in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{font-size:12.0pt;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;}
.xl64
	{color:#1F2328;
	font-size:12.0pt;
	font-weight:700;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	vertical-align:middle;}
.xl65
	{color:#1F2328;
	font-size:12.0pt;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;}
.xl66
	{font-size:12.0pt;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	text-align:center;}
.xl67
	{font-size:12.0pt;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	white-space:normal;}
.xl68
	{color:#0D0D0D;
	font-size:12.0pt;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;}
.xl69
	{font-size:12.0pt;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	text-align:center;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


<< SERVIÇO CONSULTAR AGENDAMENTO   >> | << SERVIÇO DADOS DE   PAGAMENTO >> |   | << SERVIÇO CONSULTAR   HISTÓRICO >> |   | << SERVIÇO TIPO DE RESÍDUO   >>
-- | -- | -- | -- | -- | --
Escalabilidade ( Grandes   volumes de dados) |   | Escalabilidade ( Grandes volumes de dados) |   | Escalabilidade ( Grandes volumes de dados) | Auditabilidade ( Gancho para o histórico )
Segurança ( Criptografia de   dados ) |   | Segurança ( Criptografia de dados ) |   | Segurança ( Criptografia de dados ) | Escalabilidade ( Grandes volumes de dados)
Desempenho ( Leitura e   escrita rapidas) |   | Desempenho ( Leitura e escrita rapidas) |   | Desempenho ( Leitura e escrita rapidas) | Segurança ( Criptografia de dados )
Disponiblidade (Tempo   Operacional) |   | Disponiblidade (Tempo Operacional) |   | Disponiblidade (Tempo Operacional) | Desempenho ( Leitura e escrita rapidas)
Consistência/Integridade de   dados |   | Consistência/Integridade de dados |   | Consistência/Integridade de dados | Disponiblidade (Tempo Operacional)
Conformidade com   Regulamentações (LGPD) |   | Conformidade com Regulamentações (LGPD) |   | Conformidade com Regulamentações (LGPD) | Consistência/Integridade de dados
  |   |   |   |   | Conformidade com Regulamentações (LGPD)
  |   |   |   |   |  
  |   |   |   |   |  
<< SERVIÇO REALIZAR   AGENDAMENTO >> |   | << SERVIÇO DE REALIZAR PAGAMENTO >> |   | << SERVIÇO USUARIO >> | << SERVIÇO NOTIFICAÇÃO    DE COLETA  >>
Disponibilidade/Confiabilidade |   | Confiabilidade ( Serviço 24H ) |   | Escalabilidade ( Grandes volumes de dados) | Escalabilidade ( Grandes volumes de dados)
Integridade de dados |   | Segurança ( Criptografia de dados ) |   | Segurança ( Criptografia de dados ) | Confiabilidade ( Serviço 24H )
Auditabilidade |   | Desempenho ( Rapido e eficaz ) |   | Desempenho ( Leitura e escrita rapidas) | Segurança ( Criptografia de dados )
  |   |   |   | Disponiblidade (Tempo Operacional) | Resposta a eventos ( Notificação de bancos)
  |   |   |   | Consistência/Integridade de dados |  
  |   |   |   | Conformidade com Regulamentações (LGPD) |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
<< SERVIÇO REALIZAR   COLETA >> |   | << SERVIÇO NOTIFICAÇÃO    DE PAGAMENTO >> |   |   |  
Usabilidade ( Easy go in / UX   ) |   | Escalabilidade ( Grandes volumes de dados) |   |   |  
Auditabilidade |   | Confiabilidade ( Serviço 24H ) |   |   |  
Disponibilidade/Confiabilidade |   | Segurança ( Criptografia de dados ) |   |   |  
  |   | Interoperabilidade (   Capaz de funcionar com sistemas gerais de bancos ) |   |  
  |   | Resposta a eventos ( Notificação de bancos) |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  



</body>

</html>
