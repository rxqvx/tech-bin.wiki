<h1>
  <img src="https://i.imgur.com/8kFE4xp.png" style="height:30px; vertical-align:bottom;" /> TechBin 
</h1>

A TechBin é uma solução tecnológica voltada para gestão de resíduos para coleta e reciclagem de diversos tipos de resíduos como por exemplo, lixo eletrônico, resíduos tóxicos, hospitalares, inflamáveis, e também eletrodomésticos, móveis, entulhos de construção, e produtos químicos perigosos. 
Um exemplo de uso da aplicação, ocorre quando o usuário, com necessidade de descarte de lixos tóxicos, utiliza o aplicativo para auxiliá-lo no descarte, sendo esse, intermediário entre aquele e o coletor. O aplicativo possui o sistema de agendamento, por parte do usuário, e coleta, que será realizada pelo coletores de lixo.

## Integrantes:

- Henrique Kenji Konishi (22121030-5)
- Erico Medeiros Correia da Silva (22221051-0)
- Lucas Guglielmi Pereira (22121013-1)
- Vinicius Gabriel F. Lopes (22121095-8)

## **Justificativa**

No Brasil, a gestão de resíduos enfrenta desafios significativos que são agravados pela capacidade de reciclagem do país e pela falta de infraestrutura necessária para tornar esse processo mais eficiente. De acordo com informações da Associação Brasileira de Empresas de Limpeza Pública e Resíduos Especiais (Abrelpe), na reportagem da Agência Brasil, apenas 4% dos resíduos gerados no país são reciclados. Isso evidencia a falta de instalações adequadas para o descarte separado dos resíduos e de sistemas eficientes de coleta seletiva, além de apontar para a necessidade de políticas que incentivem a indústria a utilizar material reciclável.

A TechBin é um tipo de uso excelente para enfrentar esses desafios. Uma das principais vantagens da tecnologia é a possibilidade de facilitar a coleta seletiva, que é fundamental para a reciclagem. Além disso, a tecnologia pode ajudar a resolver o problema da falta de padronização dos materiais recicláveis. Muitas vezes, a ausência de identificação adequada complica a separação correta dos materiais, dificultando sua reciclagem.

No mais, o aplicativo ajuda na escalabilidade da solução do problema de atendimento de coleta seletiva, que como mostra a BBC, atendia apenas 17% da população brasileira. 

## **Análise de reuso**

- Waste Management Software:
Exemplos: Soluções como Waste Management da Oracle, WasteWorks da AMCS, ou Rehrig Pacific Waste Management Software.
Esses softwares oferecem funcionalidades abrangentes para gestão de resíduos, incluindo coleta, rastreamento, relatórios e análise de dados.

- Recycling Management Software:
Exemplos: RecycleProX da ScrapRight, RecyPro da AMCS, ou RecycleSolutions da Soft-Pak.
Estes softwares se concentram especificamente na gestão de processos de reciclagem, oferecendo ferramentas para monitoramento de materiais recicláveis, rastreamento de fluxo de trabalho e relatórios de desempenho.

- Environmental Compliance Software:
Exemplos: Enablon Environmental Management, VelocityEHS Environmental Management, ou Enviance Environmental Management.
Esses softwares ajudam na conformidade com regulamentações ambientais, gerenciando licenças, relatórios de emissões, e garantindo que as operações estejam em conformidade com padrões ambientais.

- Mobile Waste Management Apps:
Exemplos: CleanRiver Mobile Waste, Rubicon Waste Management, ou Enevo One Collect.
Aplicativos móveis focados em facilitar o gerenciamento de resíduos, permitindo que os usuários solicitem coleta, rastreiem o progresso da coleta, recebam notificações e relatórios, e até mesmo enviem fotos de locais de descarte.
Esses produtos de software fornecem uma variedade de funcionalidades que podem ser relevantes para o seu projeto de gestão de resíduos. Ao estudar essas soluções, você pode identificar boas práticas, padrões de design, e funcionalidades essenciais que podem ser adaptadas e reutilizadas em sua própria aplicação. Isso pode acelerar o desenvolvimento, reduzir custos e garantir que sua solução atenda às necessidades e expectativas dos usuários finais.

No contexto do  projeto de gestão de resíduos, podemos identificar algumas técnicas de reuso e diferentes níveis de aplicação dessas técnicas:

Técnicas de Reuso:
- Desenvolvimento Baseado em Componentes:
Esta técnica envolve a identificação e o desenvolvimento de componentes modulares que podem ser reutilizados em diferentes partes do sistema. Por exemplo, componentes para gerenciamento de clientes, rastreamento de resíduos, cálculo de rotas de coleta, entre outros.

- Orientação a Serviços (SOA - Service-Oriented Architecture):
Esta técnica consiste em projetar o sistema como um conjunto de serviços interconectados e independentes. Cada serviço realiza uma função específica e pode ser reutilizado em diferentes contextos. Por exemplo, um serviço para cálculo de rotas de coleta pode ser reutilizado em diferentes módulos do sistema.

**Níveis de Reuso no Projeto:**
- Reuso de Componentes (Subsistemas):
No nível de componentes, nós podemos identificar e reutilizar partes específicas de sistemas existentes que são relevantes para a gestão de resíduos. Isso pode incluir componentes para registro de usuários, gestão de estoque de resíduos, cálculo de rotas, entre outros.

- Reuso de Objetos e Funções:
No nível mais granular, nos podemos reutilizar objetos e funções específicas de bibliotecas de software ou frameworks que são úteis para o desenvolvimento do seu projeto. Por exemplo, funções matemáticas para cálculos de volume de resíduos, ou funções de manipulação de dados para análise de relatórios.
Ao aplicar essas técnicas de reuso em diferentes níveis do seu projeto, podemos aproveitar eficientemente soluções existentes, acelerar o desenvolvimento e garantir a qualidade e consistência do sistema resultante.

Ao utilizar técnicas de reuso em diferentes níveis do projeto de gestão de resíduos, é importante considerar os benefícios e possíveis problemas associados a essas práticas:

## *Benefícios do Reuso:*
- Desenvolvimento Mais Rápido:
 A reutilização de componentes e sistemas existentes pode acelerar significativamente o desenvolvimento do seu projeto, pois você não precisa começar do zero.

- Redução de Custos:
 Ao reutilizar soluções existentes, podemos economizar recursos financeiros, já que não precisa investir em desenvolvimento completo de novos componentes ou sistemas.

- Maior Confiabilidade:
Componentes e sistemas que foram testados e utilizados anteriormente tendem a ser mais confiáveis, pois já passaram por processos de validação e correção de bugs.

- Foco em Inovação:
Ao nos concentrarmos na reutilização de soluções existentes para funcionalidades comuns, sua equipe pode dedicar mais tempo e esforço à inovação em áreas específicas que agregam valor ao seu projeto.

- Padronização e Consistência:
O reuso de componentes e sistemas pode promover a padronização e consistência em todo o projeto, garantindo uma experiência uniforme para os usuários finais.

*Possíveis Problemas com o Reuso:*

- Compatibilidade e Integração:
Integrar componentes e sistemas reutilizados pode ser desafiador, especialmente se eles não foram projetados para interoperabilidade. Problemas de compatibilidade podem surgir e exigir esforços adicionais de integração.

- Dependência de Terceiros:
Ao reutilizar componentes de terceiros, você pode se tornar dependente de suas atualizações e suporte. Mudanças ou descontinuação desses componentes podem afetar seu projeto.

- Complexidade Adicional:
A introdução de componentes reutilizados pode aumentar a complexidade do seu sistema, especialmente se não forem bem documentados ou se não houver uma compreensão clara de como eles funcionam.

- Risco de Qualidade:
Componentes e sistemas reutilizados podem conter falhas ou problemas de segurança que não foram identificados anteriormente. Isso pode representar um risco para a qualidade e segurança do seu próprio projeto.

- Limitações Funcionais:
Componentes reutilizados podem não atender totalmente às necessidades específicas do seu projeto, exigindo modificações ou adaptações que podem aumentar a complexidade e os custos.
Ao considerar esses benefícios e possíveis problemas, é importante avaliar cuidadosamente quais componentes e sistemas são adequados para reuso em seu projeto e planejar estratégias de mitigação de riscos para lidar com quaisquer desafios que possam surgir.

## **As Is - BPMN**
As Is é a visão dos processos atuais de uma organização, que mostra como uma empresa realiza suas atividades em um determinado momento. Neste modelo de processo abaixo, está representando como funciona hoje em dia (15/03/2024) uma coleta de lixo.
![](https://i.imgur.com/JGZbvxQ.png)

## **Melhorias do nosso projeto em relação ao processo de negócio As Is**
- Praticidade no descarte de resíduos não comuns;
- Incentiva o a separação e descarte apropriado de resíduos;
- Agendar o descarte em data específica;
- Permite descarte, com destino adequado, de qualquer tipo, quantidade ou tamanho de resíduos.

## **Modelo de processo TO BE**
O TO BE representa o processo futuro, ou seja, aprimora o processo, aquele que a empresa deseja seguir. 
![TO BE](https://i.imgur.com/1uGBIUZ.png)

## **Descrição das tarefas do TO BE**
[tasks of to be description](https://github.com/rxqvx/tech-bin/blob/main/desc.pdf)

## **Diagrama casos de uso**
![Diagrama de caso de uso](https://github.com/rxqvx/tech-bin/blob/main/diagrama%20de%20caso%20de%20uso.drawio.png)

## **Especificações dos casos de uso**
[Especificações dos casos de uso](https://github.com/rxqvx/tech-bin/blob/main/Identifica%C3%A7%C3%A3o%20casos%20de%20uso.pdf)


## **Requistos não funcionais**
**Segurança:** Garantir que os dados dos usuários, como informações de pagamento e endereço, sejam protegidos por medidas de segurança adequadas.

**Desempenho:** O aplicativo deve ser responsivo e rápido, garantindo uma experiência de usuário fluida durante o uso.

**Disponibilidade:** O sistema deve estar disponível e acessível para os usuários durante o horário de funcionamento do serviço de coleta.

**Escalabilidade:** O aplicativo deve ser capaz de lidar com um aumento no número de usuários e agendamentos sem comprometer o desempenho.

**Compatibilidade:** Garantir que o aplicativo seja compatível com uma variedade de dispositivos móveis e sistemas operacionais.

**Usabilidade:** O aplicativo deve ser intuitivo e fácil de usar, mesmo para usuários iniciantes.

**Confiabilidade:** Garantir que o sistema seja confiável, minimizando falhas e interrupções no serviço.

**Manutenibilidade:** O código do aplicativo deve ser bem estruturado e documentado para facilitar futuras atualizações e manutenções.

**Conformidade com Regulamentações:** O aplicativo deve estar em conformidade com as regulamentações de privacidade de dados e outras leis relevantes.

**Conformidade de normais regulamentares federais, estaduais e municipais:** O aplicativo deve ser as leis de coleta e agir em conformidade


## Refêrencias:

https://agenciabrasil.ebc.com.br/geral/noticia/2022-06/indice-de-reciclagem-no-brasil-e-de-4-diz-abrelpe

https://www.bbc.com/portuguese/geral-50564869
