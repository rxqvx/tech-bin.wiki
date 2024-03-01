# **TechBin Wiki**

**Definição**

A TechBin é uma solução tecnológica voltada para gestão de resíduos para coleta e reciclagem de diversos tipos de resíduos como por exemplo, lixo eletrônico, resíduos tóxicos, hospitalares, inflamáveis, e também eletrodomésticos, móveis, entulhos de construção, e produtos químicos perigosos. 
Um exemplo de uso da aplicação, ocorre quando o usuário, com necessidade de descarte de lixos tóxicos, utiliza o aplicativo para auxiliá-lo no descarte, sendo esse, intermediário entre aquele e o coletor. O aplicativo possui o sistema de agendamento, por parte do usuário, e coleta, que será realizada pelo coletores de lixo.

**Justificativa**

**Análise de reuso**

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
- Reuso de Aplicações (ou Sistemas):
Neste nível, podemos considerar a reutilização de soluções de gestão de resíduos completas que já estão disponíveis no mercado, como mencionado anteriormente. Isso envolveria a adaptação dessas soluções para atender às necessidades específicas do seu projeto.

- Reuso de Componentes (Subsistemas):
No nível de componentes, nós podemos identificar e reutilizar partes específicas de sistemas existentes que são relevantes para a gestão de resíduos. Isso pode incluir componentes para registro de usuários, gestão de estoque de resíduos, cálculo de rotas, entre outros.

- Reuso de Objetos e Funções:
No nível mais granular, nos podemos reutilizar objetos e funções específicas de bibliotecas de software ou frameworks que são úteis para o desenvolvimento do seu projeto. Por exemplo, funções matemáticas para cálculos de volume de resíduos, ou funções de manipulação de dados para análise de relatórios.
Ao aplicar essas técnicas de reuso em diferentes níveis do seu projeto, podemos aproveitar eficientemente soluções existentes, acelerar o desenvolvimento e garantir a qualidade e consistência do sistema resultante.

Ao utilizar técnicas de reuso em diferentes níveis do projeto de gestão de resíduos, é importante considerar os benefícios e possíveis problemas associados a essas práticas:

*Benefícios do Reuso:*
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

Integrantes:

- Henrique Kenji Konishi (22121030-5)
- Erico Medeiros Correia da Silva (22221051-0)
- Lucas Guglielmi Pereira (22121013-1)
- Vinicius Gabriel F. Lopes (22121095-8)
