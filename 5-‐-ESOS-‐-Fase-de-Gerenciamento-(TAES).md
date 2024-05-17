# Serviço escolhido

SERVIÇO TAREFA REALIZAR PAGAMENTO
- Validar Pagamento
- Insere dados de pagamento caso a escolha seja pix

## 3 métricas para garantir o funcionamento do seu serviço

**1.) Tempo médio para a realização de um pagamento:** Tempo de operação para processamento de um pagamento.

**2.) Dados corrompidos durante a operação:** Dados durante a operação foram corrompidos por agente externo.

**3.) Downtime (Tempo offline) do banco ultrapasse mais de 15 minutos, durante alguma manutenção preditiva ou atualização:** Banco está em status de manutenção/atualização.

## Para cada métrica definida especifique um tipo de alerta para a equipe de DEVOPS.

**1.) Tempo médio para a realização de um pagamento:** Enviar uma mensagem para a equipe de suporte caso o tempo da operação ultrapasse 2 segundos em mais de uma ocasião em um intervalo de 5 minutos.

**2.) Dados corrompidos durante a operação:** Enviar uma mensagem para a equipe de suporte caso a operação seja cancelada pelo motivo de haver dados corrompidos em mais de uma ocasião em um intervalo de 1 minutos.

**3.) Downtime (Tempo offline) do serviço ultrapasse mais de 15 minutos, durante alguma manutenção preditiva ou atualização:** Enviar uma mensagem para a equipe de suporte caso o serviço ultrapasse o tempo limite offline.

## Para cada métrica e levando em considerações os alertas definidos especifique uma possível incidência.

**1.) Tempo médio para a realização de um pagamento:** Um congestionamento na demora de processamento tornar outros serviços que o utilizam indisponíveis.

**2.) Dados corrompidos durante a operação:** O corrompimento do dados pode gerar inconsistências nas operações de pagamento, e até sanções legais de acordo com a lei geral de proteção de dados (LGPD)

**3.) Downtime (Tempo offline) do serviço ultrapasse mais de 15 minutos, durante alguma manutenção preditiva ou atualização:** durante o downtime todos os serviços que utilizam do pagamento se tornam indisponíveis.

##  Para cada incidente especificado determine possíveis ações corretivas.

**1.) Tempo médio para a realização de um pagamento:** Derrubar o serviço e verificar o motivo da lentidão nos serviços, verificar os processamentos feitos e perceber semelhanças nas lentidões, e fazer os ajustes necessários na implementação.

**2.) Dados corrompidos durante a operação:** Derrubar o serviço e verificar os atores externos que interagiram com os dados que foram corrompidos, e se possível realizar alterações na implementação e evitar interagir com um ator que pode ser o causador do problema ou realizar medidas protetivas para a infraestrutura (DDOS).

**3.) Downtime (Tempo offline) do serviço ultrapasse mais de 15 minutos, durante alguma manutenção preditiva ou atualização:** Verificar o andamento da manutenção, se o problema é maior do que o esperado, ou até se uma atualização está causando erros no serviço, e por isso a mesma não progrediu.

## Defina 4 métricas de negócio que ajudem a identificar o sucesso do projeto orientado a serviço.

**1.) Redução de custos a longo prazo associados à disposição inadequada de resíduos:** Pois com a coleta adequada de resíduos a degradação/poluição do solo associada a resíduos vai ser menor, assim como seu impacto na sociedade, demandando menos recurso de entidades governamentais. 

**2.) Criação de empregos relacionados à coleta:** Com o ecossistema que nosso projeto vai criar, quanto mais pessoas que participam dele, se faz necessário um incremento no quadro de coletores, com o aumento da criação de empregos acaba por impulsionar a economia do pais, como um todo.

**3.) Conservação de recursos naturais:** Com a coleta adequada de resíduos, reservas naturais terão uma preservação maior, aliado com as proteções que o governo provem, conservara ainda mais a fauna e flora do pais.

**4.) Destinação correta de resíduos:** Por último uma métrica que define o sucesso do projeto é a destinação ambientalmente adequada de resíduos sólidos, que após os lixos e resíduos coletados serem destinados ao ambiente adequado, ele passa pelo uso de estratégias de reutilização, reciclagem, compostagem, recuperação, aproveitamento energético, entre outras. Estas administradas pelos órgãos públicos de modo a evitar danos ou riscos à saúde e segurança pública e meio ambiente.


