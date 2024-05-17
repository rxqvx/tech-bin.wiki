# Serviço escolhido

SERVIÇO TAREFA REALIZAR PAGAMENTO
- Validar Pagamento
- Insere dados de pagamento caso a escolha seja pix

# 3 métricas para garantir o funcionamento do seu serviço

**1.) Tempo médio para a realização de um pagamento:** Tempo de operação para processamento de um pagamento.

**2.) Dados corrompidos durante a operação:** Dados durante a operação foram corrompidos por agente externo.

**3.) Downtime (Tempo offline) do banco ultrapasse mais de 15 minutos, durante alguma manutenção preditiva ou atualização:** Banco está em status de manutenção/atualização.

# Para cada métrica definida especifique um tipo de alerta para a equipe de DEVOPS.

**1.) Tempo médio para a realização de um pagamento:** Enviar uma mensagem para a equipe de suporte caso o tempo da operação ultrapasse 2 segundos em mais de uma ocasião em um intervalo de 5 minutos.

**2.) Dados corrompidos durante a operação:** Enviar uma mensagem para a equipe de suporte caso a operação seja cancelada pelo motivo de dados corrompidos em mais de uma ocasião em um intervalo de 1 minutos.

**3.) Downtime (Tempo offline) do banco ultrapasse mais de 15 minutos, durante alguma manutenção preditiva ou atualização:** Enviar uma mensagem para a equipe de suporte caso o downtime do banco ultrapasse o tempo limite para alertas, durante uma manutenção planejada


# Para cada métrica e levando em considerações os alertas definidos especifique uma possível incidência.
# Para cada incidente especificado determine possíveis ações corretivas.
# Defina 4 métricas de negócio que ajudem a identificar o sucesso do projeto orientado a serviço.

