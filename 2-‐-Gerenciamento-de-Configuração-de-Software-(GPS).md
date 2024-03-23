# **Plano de Gerenciamento de Configuração de Software**

## **Itens de configuração de software**
- Código
- Banco de dados
- Modelo de processo as is
- Modelo de processo to be
- Casos de uso

## **Critérios de Organizaçao do Repositório do Projeto**

## **Processo de controle de alteraçoes**
![image](https://github.com/rxqvx/tech-bin/assets/90738204/971c2693-860b-47c0-8cd2-2bd4d9696a4b)

##  Processo de versionamento
- adicionar pasta com modelos e versões

xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">



##  Requisitos do Usuário no Modelo de Histórias
H1 -> 
Como um usuário registrado, eu quero poder fazer login na plataforma para acessar os recursos exclusivos do sistema.

H2 ->
Como usuário, quero poder agendar a coleta de resíduos específicos para garantir o descarte apropriado.

H3 ->
Como um usuário, eu quero poder pagar pelos serviços agendados de forma conveniente e segura.

H4 ->
Como um novo usuário, desejo me cadastrar na plataforma para poder acessar os serviços oferecidos.

H5 ->
Como um usuário agendando uma coleta, desejo selecionar o tipo de resíduo que desejo descartar para que a coleta seja feita adequadamente.

H6 ->
Como um usuário que agendou uma coleta, desejo poder confirmar que a coleta foi realizada para garantir que tudo tenha dado certo.

H7 ->
Como um usuário registrado, desejo poder visualizar meu histórico de agendamentos para acompanhar minhas atividades passadas.

H8 ->
Como um coletor registrado, eu quero poder fazer login na plataforma para acessar os recursos exclusivos do sistema.

H9 ->
Como um novo coletor, desejo me cadastrar na plataforma para poder prestar os serviços.

H10 ->
Como um coletor, desejo poder escolher as coletas disponíveis para que eu possa planejar minha rota de coleta eficientemente.

H11 ->
Como um coletor, desejo poder confirmar que uma coleta foi realizada com sucesso para garantir que a coleta seja registrada corretamente.

H12 ->
Como um coletor, desejo poder visualizar um histórico das coletas que realizei para acompanhar minhas atividades passadas.

##  Critérios de Aceite das Histórias

### CA1 - Login na Plataforma:

Positivo:
Ao inserir credenciais válidas, o usuário deve ser redirecionado para a página inicial da plataforma.

Negativo:
Se as credenciais forem inválidas, o usuário deve receber uma mensagem de erro indicando que o login falhou.

### CA2 - Agendamento de Coletas:

Positivo:
O usuário deve ser capaz de selecionar uma data e hora disponíveis para agendar uma coleta.

Negativo:
Se todas as datas e horários estiverem ocupados, o usuário deve receber uma mensagem indicando que não há disponibilidade para agendamento.

### CA3 - Pagamento dos Serviços:

Positivo:
Após o pagamento bem-sucedido, o usuário deve receber uma confirmação da transação.

Negativo:
Se o pagamento falhar devido a problemas técnicos, o usuário deve receber uma mensagem indicando que a transação não pôde ser concluída.

### CA4 - Cadastro na Plataforma:

Positivo:
Após o cadastro bem-sucedido, o usuário deve receber um e-mail de confirmação.

Negativo:
Se o e-mail fornecido já estiver em uso, o usuário deve receber uma mensagem indicando que o e-mail já está cadastrado.

### CA5 - Seleção de Tipo de Resíduo:

Positivo:
O usuário deve ser capaz de selecionar o tipo de resíduo desejado para coleta.

Negativo:
Se o tipo de resíduo desejado não estiver disponível para seleção, o usuário deve receber uma mensagem indicando que o tipo de resíduo não está disponível para coleta.

### CA6 - Confirmação de Coleta Realizada:

Positivo:
Após confirmar que a coleta foi realizada, o usuário deve receber uma mensagem de confirmação.

Negativo:
Se a confirmação da coleta falhar devido a problemas de conexão, o usuário deve receber uma mensagem indicando que a confirmação não pôde ser concluída.

### CA7 - Visualização do Histórico de Agendamentos:

Positivo:
O usuário deve ser capaz de visualizar uma lista de todas as coletas agendadas anteriormente.

Negativo:
Se o usuário não tiver nenhuma coleta agendada anteriormente, ele deve receber uma mensagem indicando que não há histórico de agendamentos disponível.

### CA8 - Login do Coletor:

Positivo:
Ao inserir credenciais válidas, o coletor deve ser redirecionado para a página inicial da plataforma.

Negativo:
Se as credenciais do coletor forem inválidas, ele deve receber uma mensagem de erro indicando que o login falhou.

### CA9 - Cadastro do Coletor:

Positivo:
Após o cadastro bem-sucedido, o coletor deve receber um e-mail de confirmação.

Negativo:
Se o e-mail fornecido pelo coletor já estiver em uso, ele deve receber uma mensagem indicando que o e-mail já está cadastrado.

### CA10 - Escolha de Coletas Disponíveis:

Positivo:
O coletor deve ser capaz de ver uma lista de coletas disponíveis para escolha.

Negativo:
Se não houver coletas disponíveis no momento, o coletor deve receber uma mensagem indicando que não há coletas disponíveis para escolha.

### CA11 - Confirmação de Coleta Realizada pelo Coletor:

Positivo:
Após confirmar que a coleta foi realizada, o coletor deve receber uma mensagem de confirmação.

Negativo:
Se a confirmação da coleta falhar devido a problemas técnicos, o coletor deve receber uma mensagem indicando que a confirmação não pôde ser concluída.

### CA12 - Visualização do Histórico de Coletas Realizadas pelo Coletor:

Positivo:
O coletor deve ser capaz de visualizar um histórico das coletas que realizou anteriormente.

Negativo:
Se o coletor não tiver nenhuma coleta realizada anteriormente, ele deve receber uma mensagem indicando que não há histórico de coletas disponível.

##  Backlog do produto

![image](https://i.imgur.com/jag1B3k_d.webp?maxwidth=760&fidelity=grand)