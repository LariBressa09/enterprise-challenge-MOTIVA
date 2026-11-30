
# Enterprise Challenge - Motiva

> Repositório para a elaboração do Projeto **Enterprise Challenge - Motiva** por alunos da **FIAP**.

## Identificação da Equipe

| Campo | Informação |
| :--- | :--- |
| **Nome da equipe** | Grupo 18 |
| **Turma / Curso** | 1º ano — 1CCOR — 2026/2 |
| **RM 575105** | Kelven Carlos Luiz de Souza |
| **RM 575601** | Aldo Roschel |
| **RM 575921** | Larissa Bressanini Lehn |
| **RM 575981** | Nicole Luiza Mascarenhas Zerbato |

---

## Sumário

1. [Contexto e Problema](#1-contexto-e-problema)
2. [Frente 01: Contexto e Problema](#2-frente-01-contexto-e-problema)
3. [Frente 02: Base Técnica e Organização dos Dados](#3-frente-02-base-técnica-e-organização-dos-dados)
4. [Frente 03: Arquitetura e Inteligência de Decisão](#4-frente-03-arquitetura-e-inteligência-de-decisão)
5. [Uso de Computação e IA](#5-uso-de-computação-e-ia)
6. [Planos para a Sprint 2](#6-planos-para-a-sprint-2)
7. [Conclusão](#7-conclusão)
8. [Referências](#8-referências)

---

## 1. Contexto e Problema

A **Motiva** é uma das maiores empresas de infraestrutura de mobilidade do Brasil, responsável pela administração e operação de malhas rodoviárias essenciais para o transporte no país. Para garantir a segurança dos motoristas, a fluidez do tráfego e a continuidade das operações, a concessionária depende de uma ampla rede de **Sistemas Inteligentes de Transporte (ITS)**.

Por fazerem uma administração extensa de um número grande de equipamentos, acaba sendo gerado um fluxo contínuo de dados de funcionamento, telemetria e registros de manutenção; porém, essas informações encontram-se fragmentadas em sistemas heterogêneos e planilhas isoladas. Essa dispersão cria gargalos operacionais críticos que precisam ser solucionados.

Diante desse cenário, surge a questão norteadora da solução:

> *Como transformar dados dispersos de condição de ativos rodoviários em decisões de manutenção preditiva, rastreáveis e orientadas por risco, por meio de um **Centro Inteligente de Monitoramento de Ativos (CMA)**?*

---

## 2. Frente 01: Contexto e Problema

### 2.1. Principais Equipamentos Tecnológicos das Operações Rodoviárias

As operações rodoviárias dependem de diferentes Sistemas Inteligentes de Transporte (ITS), responsáveis por coletar informações, monitorar as condições da rodovia, orientar os usuários e apoiar a atuação do Centro de Controle Operacional (CCO).

De acordo com o material oficial do Challenge FIAP × Motiva, os principais equipamentos considerados no contexto do projeto são:

| Equipamento | Função | Contribuição para a segurança e continuidade dos serviços |
| :--- | :--- | :--- |
| **CFTV — Circuito Fechado de Televisão** | Câmeras utilizadas para monitorar visualmente os trechos rodoviários. | Permite identificar acidentes, congestionamentos, veículos parados e outras ocorrências, auxiliando o CCO no direcionamento das equipes. |
| **PMV — Painel de Mensagens Variáveis** | Painéis eletrônicos utilizados para transmitir mensagens aos motoristas. | Comunica informações sobre acidentes, interdições, condições de tráfego e riscos na rodovia. |
| **SAT — Sistema de Análise de Tráfego** | Sensores e equipamentos responsáveis pela coleta de informações sobre o fluxo de veículos. | Fornece dados de volume, velocidade e classificação dos veículos, apoiando o planejamento e o acompanhamento do tráfego. |
| **SCA — Sistema de Controle Ambiental** | Estações meteorológicas automatizadas que coletam informações sobre as condições ambientais. | Permite identificar alterações climáticas, como chuva e redução de visibilidade, que podem aumentar os riscos de acidentes. |
| **Callbox — Telefone de Emergência** | Dispositivos instalados ao longo das rodovias para permitir a comunicação dos usuários com o atendimento da concessionária. | Facilita a solicitação de socorro e o acionamento das equipes operacionais, inclusive em locais com cobertura limitada de telefonia móvel. |

Além desses equipamentos, o material do Challenge também apresenta outras tecnologias utilizadas em operações rodoviárias:

- **Free Flow:** sistema de cobrança eletrônica que utiliza pórticos, antenas e câmeras para identificar veículos sem a necessidade de parada em praças de pedágio convencionais.
- **HS WIM (High Speed Weigh-in-Motion):** sistema de pesagem de veículos em movimento, utilizado para obter informações sobre o peso dos veículos pesados.

A utilização desses equipamentos permite que a concessionária acompanhe as condições da rodovia e tome decisões com base em informações coletadas em campo. Entretanto, para que esses recursos cumpram suas funções, é necessário garantir sua disponibilidade e seu funcionamento adequado.

A operação da CCR SPVias, por exemplo, apresenta publicamente a utilização de CCO, telefones de emergência, painéis de mensagens variáveis e sistemas de análise de tráfego. Em divulgação institucional, a concessionária informa a quantidade desses equipamentos distribuídos em sua malha rodoviária.

### 2.2. Falhas Possíveis, Dados de Monitoramento e Impactos Operacionais

Os equipamentos rodoviários estão sujeitos a falhas de hardware, problemas elétricos, interrupções de comunicação, degradação de componentes e inconsistências nas informações coletadas.

A identificação dessas condições depende do acompanhamento de informações técnicas específicas de cada equipamento. Não basta verificar se o ativo está ligado: também é necessário avaliar se está executando corretamente sua função.

A tabela apresenta exemplos de falhas possíveis e informações que poderiam ser utilizadas pelo CMA para identificar problemas.

| Equipamento | Possíveis falhas | Informações que permitem identificar problemas | Impactos da indisponibilidade |
| :--- | :--- | :--- | :--- |
| **CFTV** | Perda de imagem, falha de alimentação, câmera desconectada, imagem congelada ou problemas no mecanismo PTZ. | Estado de comunicação, disponibilidade, horário da última imagem recebida, qualidade da imagem e registros de falhas. | Redução da visibilidade do CCO sobre determinado trecho, dificultando a identificação de acidentes e outras ocorrências. |
| **PMV** | Falha nos módulos de LED, mensagens ilegíveis, perda de comunicação ou falha no controlador. | Estado de comunicação, mensagem solicitada, confirmação da mensagem exibida, temperatura interna e alimentação elétrica. | Motoristas podem deixar de receber informações importantes sobre acidentes, interdições e condições de tráfego. |
| **SAT** | Falha nos sensores, ausência de leituras, medições inconsistentes ou interrupção da transmissão. | Volume de veículos, velocidade, classificação, frequência de atualização e quantidade de leituras inválidas. | Perda de informações sobre o comportamento do tráfego, prejudicando análises e decisões operacionais. |
| **SCA** | Falha nos sensores meteorológicos, medições incorretas, perda de comunicação ou ausência de atualização. | Medições de chuva, visibilidade, horário da última leitura, estado de comunicação e histórico das medições. | O CCO pode deixar de receber informações ambientais relevantes para avaliar riscos e orientar ações preventivas. |
| **Callbox** | Falha no botão de acionamento, problemas de áudio, perda de comunicação ou falha de alimentação. | Resultado de testes funcionais, estado de comunicação, localização, alimentação elétrica e histórico de chamadas. | Dificuldade para o usuário solicitar atendimento emergencial por esse canal. |
| **Free Flow** | Falha nas câmeras OCR, antenas, comunicação ou identificação dos veículos. | Taxa de leitura de placas, identificação de TAGs, registros de transações e falhas de comunicação. | Erros de identificação, falhas no processamento de cobranças e necessidade de tratamento manual. |
| **HS WIM** | Falha nos sensores de pesagem, leituras inconsistentes ou problemas de calibração. | Leituras de peso, registros de calibração, frequência das medições e estado de comunicação. | Redução da confiabilidade das informações de pesagem e do apoio à fiscalização. |

#### Principais informações para o monitoramento dos ativos

Para que o CMA consiga identificar anomalias e acompanhar a condição dos equipamentos, algumas categorias de dados são especialmente relevantes:

1. **Disponibilidade:** informa o percentual de tempo em que o equipamento permanece operacional.
2. **Comunicação:** indica se o equipamento consegue transmitir informações ao sistema central.
3. **Integridade dos dados:** permite identificar medições ausentes, inconsistentes ou fora dos padrões esperados.
4. **Histórico de alarmes:** possibilita identificar falhas recorrentes e alterações no comportamento do ativo.
5. **Dados elétricos:** tensão, alimentação e temperatura, quando disponibilizadas pelo equipamento, podem ajudar a identificar problemas em fontes, baterias e componentes eletrônicos.
6. **Histórico de manutenção:** registra inspeções, reparos, substituições e intervenções anteriores.
7. **Tempo de funcionamento:** auxilia na avaliação do desgaste e do ciclo de utilização do equipamento.

A disponibilidade dessas informações depende das características de cada equipamento, dos sensores instalados e das integrações existentes. Portanto, os dados apresentados representam possibilidades de monitoramento que devem ser verificadas para cada família de ativos.

#### Impactos operacionais

A indisponibilidade de um equipamento pode provocar consequências diferentes, dependendo de sua função e localização.

Uma câmera indisponível, por exemplo, reduz a capacidade de acompanhamento visual de um trecho. Já a falha de um painel de mensagens pode impedir a comunicação de um alerta importante aos motoristas.

Por esse motivo, a prioridade de manutenção não deve considerar somente a existência de uma falha ou a quantidade de alarmes. Também precisa considerar a importância do equipamento para a operação e as consequências de sua indisponibilidade.

### 2.3. Manutenção Corretiva, Preventiva e Preditiva

A manutenção de ativos pode ser organizada em diferentes estratégias, conforme o momento em que a intervenção ocorre e as informações utilizadas para determinar sua necessidade.

| Tipo de manutenção | Característica | Exemplo aplicado à operação rodoviária | Vantagens | Limitações |
| :--- | :--- | :--- | :--- | :--- |
| **Corretiva** | A intervenção ocorre após a identificação de uma falha. | Substituição de uma câmera CFTV que deixou de transmitir imagens. | Resolve problemas existentes e pode ser adequada para falhas simples ou de baixo impacto. | Pode provocar indisponibilidade inesperada, atendimento emergencial e impactos operacionais. |
| **Preventiva** | A intervenção é realizada em intervalos planejados, considerando tempo ou utilização do equipamento. | Inspeções periódicas em painéis de mensagens, conectores e sistemas de alimentação. | Ajuda a reduzir falhas associadas ao desgaste e permite programar as intervenções. | Pode gerar intervenções desnecessárias e não identificar problemas que surgem entre as inspeções. |
| **Preditiva** | A intervenção é planejada a partir da análise da condição do equipamento e da evolução de seus dados. | Identificação de alterações recorrentes na temperatura ou comunicação de um equipamento antes de sua indisponibilidade. | Permite antecipar problemas, priorizar ativos e planejar intervenções com base em evidências. | Depende de dados confiáveis, histórico de funcionamento e critérios adequados de diagnóstico. |

A principal diferença entre as estratégias está no critério utilizado para determinar o momento da intervenção:

- Na **corretiva**, a manutenção ocorre depois que a falha acontece.
- Na **preventiva**, a manutenção é planejada antecipadamente, seguindo intervalos definidos.
- Na **preditiva**, a manutenção é orientada pela condição observada e pelos sinais de degradação do equipamento.

#### Benefícios do acompanhamento contínuo

O acompanhamento contínuo permite identificar alterações no comportamento dos ativos antes que uma falha completa aconteça.

Entre seus principais benefícios estão:

- Identificação antecipada de anomalias.
- Redução de indisponibilidades inesperadas.
- Identificação de falhas recorrentes.
- Acompanhamento da evolução da condição dos equipamentos.
- Melhor planejamento das intervenções.
- Priorização dos ativos conforme sua criticidade operacional.
- Melhor utilização das equipes e dos recursos de manutenção.
- Rastreabilidade entre alertas, diagnósticos, decisões e intervenções.

No contexto do CMA, esse acompanhamento permite que a concessionária deixe de depender exclusivamente de registros de falhas já ocorridas e passe a utilizar informações sobre a condição dos equipamentos para orientar suas decisões de manutenção.

---

### 2.4. Opção A — Análise de Equipamentos Rodoviários

Esta opção aprofunda a análise de cinco equipamentos utilizados nas operações rodoviárias, relacionando suas funções, possíveis problemas, informações monitoráveis e consequências de uma falha.

#### 2.4.1. CFTV — Circuito Fechado de Televisão

**Função:** realizar o monitoramento visual dos trechos rodoviários, permitindo que o CCO acompanhe o tráfego e identifique ocorrências.

**Principais problemas:**
- Perda de comunicação com o CCO.
- Falha de alimentação elétrica.
- Imagem congelada ou indisponível.
- Obstrução da lente.
- Falha no mecanismo de movimentação PTZ.
- Degradação da qualidade da imagem.

**Dados que poderiam ser monitorados:**
- Identificação e localização da câmera.
- Estado de disponibilidade.
- Horário da última imagem recebida.
- Estado de comunicação.
- Qualidade da imagem.
- Histórico de alarmes e reinicializações.
- Histórico de manutenção.

**Consequências de uma falha:** o CCO pode perder a visibilidade de determinado trecho, dificultando a identificação de acidentes, veículos parados, objetos na pista e congestionamentos.

#### 2.4.2. PMV — Painel de Mensagens Variáveis

**Função:** transmitir informações e orientações aos motoristas por meio de painéis eletrônicos instalados ao longo da rodovia.

**Principais problemas:**
- Falha nos módulos de LED.
- Mensagens incompletas ou ilegíveis.
- Perda de comunicação com o CCO.
- Problemas no controlador.
- Falha de alimentação elétrica.
- Exibição de mensagem diferente daquela solicitada pelo operador.

**Dados que poderiam ser monitorados:**
- Identificação e localização do painel.
- Estado de disponibilidade.
- Mensagem solicitada pelo CCO.
- Confirmação da mensagem efetivamente exibida.
- Estado de comunicação.
- Temperatura interna.
- Estado de alimentação elétrica.
- Histórico de comandos e intervenções.

**Consequências de uma falha:** os motoristas podem deixar de receber orientações importantes sobre acidentes, interdições, congestionamentos e condições de segurança.

#### 2.4.3. SAT — Sistema de Análise de Tráfego

**Função:** coletar informações sobre o fluxo de veículos, permitindo acompanhar volume, velocidade e classificação dos veículos.

**Principais problemas:**
- Sensor sem leitura.
- Falha de comunicação.
- Leituras inconsistentes.
- Erros na classificação dos veículos.
- Interrupção da transmissão.
- Descalibração ou degradação dos sensores.

**Dados que poderiam ser monitorados:**
- Volume de veículos por período.
- Velocidade média.
- Classificação por categoria.
- Frequência de atualização.
- Quantidade de leituras inválidas.
- Estado de comunicação.
- Histórico de calibração e manutenção.

**Consequências de uma falha:** a concessionária pode perder informações relevantes sobre o comportamento do tráfego, prejudicando análises operacionais e a identificação de alterações no fluxo de veículos.

#### 2.4.4. SCA — Sistema de Controle Ambiental

**Função:** monitorar condições ambientais que podem interferir na segurança viária, como chuva e visibilidade.

**Principais problemas:**
- Falha nos sensores meteorológicos.
- Leituras incorretas de chuva ou visibilidade.
- Perda de comunicação.
- Falha de alimentação.
- Obstrução ou sujeira nos sensores.
- Ausência de atualização dos dados.

**Dados que poderiam ser monitorados:**
- Medições de chuva.
- Intensidade da precipitação.
- Condições de visibilidade.
- Horário da última leitura.
- Estado de comunicação.
- Histórico de medições.
- Registros de inspeção e calibração.

**Consequências de uma falha:** o CCO pode deixar de receber informações ambientais importantes para avaliar condições de risco e orientar ações preventivas.

#### 2.4.5. Callbox — Telefone de Emergência

**Função:** permitir que usuários solicitem assistência diretamente na rodovia, estabelecendo comunicação com o atendimento da concessionária.

**Principais problemas:**
- Botão de acionamento danificado.
- Falha de áudio.
- Interrupção da comunicação.
- Falha de alimentação.
- Problema na identificação do ponto de origem.
- Falha no registro das chamadas.

**Dados que poderiam ser monitorados:**
- Identificação do dispositivo.
- Quilômetro e localização.
- Estado de comunicação.
- Resultado dos testes periódicos.
- Estado de alimentação.
- Data e horário dos testes.
- Histórico de chamadas e falhas.

**Consequências de uma falha:** o usuário pode encontrar dificuldades para solicitar atendimento emergencial por esse canal, especialmente em locais com pouca cobertura de telefonia móvel.

#### 2.4.6. Síntese da análise dos equipamentos

| Equipamento | Principal dimensão de monitoramento | Exemplo de indicador |
| :--- | :--- | :--- |
| CFTV | Disponibilidade e qualidade da imagem | Percentual de disponibilidade |
| PMV | Comunicação e execução dos comandos | Percentual de comandos confirmados |
| SAT | Consistência e atualização das medições | Percentual de leituras válidas |
| SCA | Integridade e atualização das medições ambientais | Tempo desde a última leitura |
| Callbox | Capacidade de comunicação e acionamento | Percentual de testes funcionais aprovados |

Os indicadores apresentados são propostas para o CMA. Sua utilização depende da disponibilidade dos dados e da definição de parâmetros adequados para cada tipo de equipamento.

---

### 2.5. Opção B — Pesquisa de Soluções Existentes

Esta opção apresenta três soluções de mercado relacionadas ao monitoramento de condição, à gestão de ativos e ao planejamento de manutenção.

A comparação considera funcionalidades, indicadores utilizados, vantagens e limitações, buscando identificar recursos que possam servir de referência para o desenvolvimento do CMA.

#### 2.5.1. TRACTIAN — Monitoramento de Condição e Manutenção

A TRACTIAN oferece sensores e uma plataforma de monitoramento industrial voltada à identificação antecipada de falhas e ao acompanhamento da condição de equipamentos.

**Funcionalidades oferecidas:**
- Monitoramento de vibração, ultrassom, temperatura, RPM e horímetro.
- Coleta contínua de informações por sensores.
- Identificação de padrões anormais de funcionamento com apoio de inteligência artificial.
- Análise de tendências e histórico dos equipamentos.
- Classificação de alertas por severidade e criticidade.
- Diagnóstico assistido e indicação de possíveis causas.
- Gestão do ciclo de vida das falhas.
- Integração entre monitoramento e ordens de serviço.

**Indicadores e dados utilizados:**

| Indicador ou dado | Aplicação |
| :--- | :--- |
| Vibração RMS | Acompanhar alterações nos níveis de vibração. |
| Espectro de vibração | Investigar frequências relacionadas a determinados modos de falha. |
| Temperatura | Identificar elevações anormais de temperatura. |
| RPM | Relacionar a condição do equipamento com sua rotação. |
| Ultrassom | Identificar fenômenos como atrito e problemas de lubrificação. |
| Horímetro | Acompanhar o tempo de funcionamento do equipamento. |
| MTBF e MTTR | Acompanhar indicadores de confiabilidade e manutenção quando os registros necessários estão disponíveis. |
| Disponibilidade | Avaliar a proporção do tempo em que os ativos permanecem operacionais. |

**Vantagens:**
- Monitoramento contínuo por sensores.
- Identificação antecipada de falhas mecânicas.
- Análise de tendências e histórico.
- Priorização de alertas por criticidade.
- Integração entre detecção, diagnóstico e intervenção.

**Limitações:**

A solução tem foco principal no monitoramento de máquinas e equipamentos industriais, especialmente ativos rotativos, como motores, bombas, ventiladores e compressores.

Por isso, não se deve presumir que seus sensores sejam diretamente aplicáveis a câmeras CFTV, painéis PMV, sensores SAT ou telefones Callbox. Entretanto, seus recursos podem ser úteis para equipamentos auxiliares da infraestrutura rodoviária que possuam componentes mecânicos compatíveis.

**Contribuição potencial para o CMA:** utilizar como referência a coleta contínua de dados, a análise de tendências, a identificação de anomalias e a classificação de alertas por criticidade.

#### 2.5.2. IBM Maximo Application Suite — Asset Performance Management

A IBM oferece o Maximo Application Suite, que possui recursos de Asset Performance Management (APM), voltados à gestão da condição, confiabilidade e desempenho de ativos.

**Funcionalidades oferecidas:**
- Monitoramento da condição dos ativos.
- Análise de dados operacionais e históricos.
- Identificação de anomalias.
- Análise preditiva.
- Avaliação da saúde dos equipamentos.
- Engenharia de confiabilidade.
- Planejamento de estratégias de manutenção.
- Recomendações de manutenção com apoio de inteligência artificial.

**Indicadores e dados utilizados:**

| Indicador ou dado | Aplicação |
| :--- | :--- |
| Índice de saúde do ativo | Consolidar informações sobre a condição do equipamento. |
| Tendência de condição | Identificar a evolução ou deterioração do ativo. |
| Dados operacionais | Relacionar o funcionamento do equipamento com sua condição. |
| Histórico de manutenção | Identificar recorrências e avaliar intervenções anteriores. |
| Detecção de anomalias | Identificar desvios no comportamento esperado. |
| Probabilidade de falha | Apoiar a avaliação de riscos futuros por meio de modelos preditivos. |
| Criticidade e risco | Apoiar a definição de prioridades de manutenção. |

**Vantagens:**
- Integração entre gestão de ativos e execução da manutenção.
- Análise de informações históricas e operacionais.
- Apoio à manutenção preditiva e baseada em condição.
- Avaliação de risco e criticidade.
- Recursos de inteligência artificial para apoiar diagnósticos e decisões.

**Limitações:**

É uma plataforma corporativa abrangente, cuja implantação depende de configuração, integração, qualidade dos dados e adequação aos processos da organização.

A documentação pública consultada não comprova uma integração pronta e específica com os equipamentos ITS da Motiva. Portanto, seria necessário avaliar a compatibilidade com os sistemas e equipamentos existentes.

**Contribuição potencial para o CMA:** utilizar como referência a consolidação de informações de diferentes ativos, o cálculo de indicadores de saúde e a relação entre condição, risco e ações de manutenção.

#### 2.5.3. Bentley AssetWise Inspections — Gestão e Inspeção de Ativos

A Bentley Systems oferece o AssetWise Inspections, uma solução voltada à gestão de inspeções e informações de ativos de infraestrutura de transporte.

**Funcionalidades oferecidas:**
- Repositório centralizado de informações dos ativos.
- Registro e acompanhamento de inspeções.
- Coleta de informações em campo por dispositivos móveis.
- Armazenamento de imagens, relatórios e históricos.
- Fluxos de revisão e aprovação.
- Organização de informações para planejamento de manutenção.
- Agendamento e acompanhamento de inspeções.
- Relatórios e painéis de condição dos ativos.

**Indicadores e dados utilizados:**

| Indicador ou dado | Aplicação |
| :--- | :--- |
| Histórico de inspeções | Acompanhar as condições observadas ao longo do tempo. |
| Registros de não conformidades | Identificar problemas encontrados durante inspeções. |
| Histórico de intervenções | Acompanhar reparos e atividades executadas. |
| Dados de localização e identificação | Organizar os ativos e facilitar sua consulta. |
| Condição registrada | Apoiar a avaliação da necessidade de manutenção. |
| Relatórios e evidências | Garantir rastreabilidade das avaliações e intervenções. |
| Inspeções pendentes ou vencidas | Apoiar o planejamento das atividades de campo. |

**Vantagens:**
- Centralização das informações dos ativos.
- Histórico estruturado de inspeções.
- Registro de evidências em campo.
- Organização de relatórios.
- Apoio ao planejamento de intervenções.
- Rastreabilidade das atividades de manutenção.

**Limitações:**

Seu foco está na inspeção e gestão de ativos de infraestrutura, incluindo pontes e outros elementos de transporte. Não é, por si só, uma solução equivalente a um sistema de telemetria contínua para sensores eletrônicos de CFTV, PMV, SAT, SCA e Callbox.

**Contribuição potencial para o CMA:** utilizar como referência para estruturar inspeções, históricos, evidências, relatórios e registros de manutenção dos ativos rodoviários.

#### 2.5.4. Comparação das Soluções

| Critério | TRACTIAN | IBM Maximo APM | Bentley AssetWise |
| :--- | :--- | :--- | :--- |
| Monitoramento contínuo por sensores | Forte | Possível, conforme integração e configuração | Não é o foco principal |
| Análise de condição | Forte | Forte | Baseada principalmente em inspeções e registros |
| Inteligência artificial | Sim | Sim | Não é o foco principal |
| Gestão de inspeções | Recursos relacionados à confiabilidade | Integrável à gestão de ativos | Forte |
| Histórico de manutenção | Sim | Sim | Sim |
| Priorização por criticidade | Sim | Sim | Apoia o planejamento priorizado |
| Adequação direta aos equipamentos ITS da Motiva | Não comprovada | Depende de integração e configuração | Não comprovada como solução de telemetria desses equipamentos |

#### 2.5.5. Contribuições das Soluções para o CMA

As três soluções apresentam abordagens complementares:

- **TRACTIAN:** demonstra como dados coletados continuamente podem ser analisados para identificar sinais de falha e gerar alertas priorizados.
- **IBM Maximo:** demonstra como integrar informações de condição, histórico, risco e manutenção em uma plataforma corporativa.
- **Bentley AssetWise:** demonstra a importância de organizar inspeções, evidências, relatórios e histórico de intervenções.

Para o CMA, essas abordagens podem servir como referências para a construção de uma solução que reúna:

1. **Aquisição:** recebimento de informações dos equipamentos e sistemas existentes.
2. **Monitoramento:** acompanhamento de disponibilidade, comunicação e variáveis específicas de cada tecnologia.
3. **Diagnóstico:** identificação de anomalias e comparação do comportamento atual com o histórico.
4. **Gestão:** registro de inspeções, intervenções e ordens de serviço.
5. **Priorização:** avaliação da condição do equipamento, criticidade e impacto operacional.

A pesquisa não identificou evidências públicas de que a Motiva utilize qualquer uma das três plataformas. A comparação tem como finalidade identificar funcionalidades existentes no mercado que possam orientar o desenvolvimento do CMA.

---

### 2.6. Opção C — Análise de Cenários Operacionais

Esta opção apresenta três cenários hipotéticos para demonstrar como o CMA poderia interpretar informações técnicas e recomendar ações de manutenção.

Os cenários representam as condições **normal, de atenção e crítica** de um equipamento CFTV.

Os valores são simulados e têm finalidade exclusivamente ilustrativa. Não representam medições reais, limites oficiais ou registros históricos da Motiva.

#### 2.6.1. Cenário Normal

**Situação:** a câmera CFTV está funcionando corretamente e transmite imagens continuamente ao CCO.

| Dado monitorado | Valor simulado |
| :--- | :--- |
| Disponibilidade nos últimos 30 dias | 99,8% |
| Tempo desde a última comunicação | 5 segundos |
| Falhas de comunicação nas últimas 24 horas | 0 |
| Imagem recebida | Normal |
| Alarmes técnicos nas últimas 24 horas | 0 |
| Histórico recente de manutenção | Sem ocorrências relevantes |

**Interpretação:** os dados indicam funcionamento dentro do comportamento esperado. Não existem sinais relevantes de degradação ou indisponibilidade.

**Riscos:** baixo risco de indisponibilidade identificado pelos dados apresentados, embora ainda exista a possibilidade de falhas inesperadas.

**Ações recomendadas pelo CMA:**
- Manter o monitoramento contínuo.
- Preservar o histórico de funcionamento.
- Executar as inspeções preventivas programadas.
- Não abrir uma intervenção corretiva sem evidências de falha.

#### 2.6.2. Cenário de Atenção

**Situação:** a câmera permanece operacional, mas apresenta interrupções de comunicação mais frequentes do que o habitual.

| Dado monitorado | Valor simulado |
| :--- | :--- |
| Disponibilidade nos últimos 30 dias | 96,5% |
| Tempo desde a última comunicação | 45 segundos |
| Falhas de comunicação nas últimas 24 horas | 8 |
| Imagem recebida | Disponível, com interrupções |
| Alarmes técnicos nas últimas 24 horas | 8 |
| Histórico recente de manutenção | Uma intervenção no último mês |

**Interpretação:** a câmera ainda está operacional, mas a recorrência das falhas de comunicação pode indicar degradação de algum componente ou problema na infraestrutura de comunicação.

O fato de o equipamento continuar transmitindo imagens não significa que sua condição esteja normal. A repetição das falhas é um sinal que merece investigação.

**Riscos:**
- Interrupções futuras mais prolongadas.
- Perda temporária da visualização do trecho.
- Possibilidade de indisponibilidade durante uma ocorrência operacional.

**Ações recomendadas pelo CMA:**
- Registrar a condição de atenção.
- Aumentar a frequência de acompanhamento.
- Verificar conectores, alimentação e infraestrutura de comunicação.
- Comparar os registros atuais com o histórico de falhas.
- Programar uma inspeção técnica.
- Registrar o resultado da inspeção no histórico do equipamento.

#### 2.6.3. Cenário Crítico

**Situação:** a câmera perdeu completamente a comunicação com o CCO e não transmite imagens.

| Dado monitorado | Valor simulado |
| :--- | :--- |
| Disponibilidade nos últimos 30 dias | 82% |
| Tempo desde a última comunicação | 2 horas |
| Falhas de comunicação nas últimas 24 horas | 35 |
| Imagem recebida | Indisponível |
| Alarmes técnicos nas últimas 24 horas | 35 |
| Histórico recente de manutenção | Falhas recorrentes |

**Interpretação:** o equipamento está indisponível. A perda de comunicação e a ausência de imagens representam uma falha que compromete diretamente a capacidade de monitoramento do trecho.

**Riscos:**
- Redução da visibilidade operacional do CCO.
- Dificuldade de identificar acidentes e ocorrências.
- Possível atraso no direcionamento das equipes de atendimento.
- Maior exposição operacional caso o trecho não possua cobertura alternativa.

**Ações recomendadas pelo CMA:**
- Gerar alerta de criticidade elevada.
- Priorizar o atendimento técnico.
- Verificar alimentação, conectividade e estado físico do equipamento.
- Avaliar se existe outra câmera cobrindo o trecho.
- Registrar a indisponibilidade e comunicar as áreas responsáveis.
- Acompanhar a execução da manutenção até a recuperação.
- Confirmar o retorno da transmissão de imagens após o reparo.

#### 2.6.4. Comparação dos Cenários

| Critério | Normal | Atenção | Crítico |
| :--- | :--- | :--- | :--- |
| Disponibilidade | 99,8% | 96,5% | 82% |
| Comunicação | Estável | Intermitente | Indisponível |
| Imagem | Normal | Com interrupções | Indisponível |
| Alarmes | Nenhum | Recorrentes | Frequentes |
| Risco operacional | Baixo | Moderado | Elevado |
| Ação recomendada | Monitorar | Inspecionar | Priorizar atendimento |

Os limites numéricos utilizados são exemplos didáticos. Para aplicação em produção, seria necessário estabelecer parâmetros técnicos adequados a cada equipamento, considerando especificações dos fabricantes, histórico de funcionamento, condições de instalação e criticidade operacional.

#### 2.6.5. Relação entre Condição, Criticidade e Decisão

O CMA não deve classificar os ativos considerando somente a quantidade de alarmes.

Duas câmeras podem apresentar a mesma quantidade de falhas em determinado período, mas uma pode estar instalada em um trecho com cobertura redundante, enquanto a outra pode ser a única câmera de uma região de elevada importância operacional.

Por isso, a classificação deve considerar três dimensões:

1. **Condição do equipamento:** disponibilidade, comunicação, qualidade dos dados e histórico de falhas.
2. **Criticidade operacional:** importância daquele equipamento para a segurança e continuidade da operação.
3. **Consequência da falha:** impacto esperado caso o equipamento deixe de funcionar.

A combinação dessas dimensões permite diferenciar falhas técnicas de baixo impacto de indisponibilidades que exigem atendimento prioritário.

---

### 2.7. Síntese da Frente 01

A pesquisa demonstra que os equipamentos tecnológicos rodoviários possuem funções diferentes, mas todos contribuem para a segurança, a fluidez do tráfego e a continuidade da operação.

O monitoramento precisa considerar as características de cada ativo. Enquanto uma câmera exige acompanhamento da disponibilidade e qualidade da imagem, um sistema de análise de tráfego exige avaliação da consistência das medições, e um painel de mensagens variáveis exige confirmação de que as mensagens foram efetivamente exibidas.

Os três aprofundamentos contribuem de formas complementares para o entendimento do problema:

| Aprofundamento | Resultado | Contribuição para o CMA |
| :--- | :--- | :--- |
| **Opção A — Análise de equipamentos** | Identificação das funções, falhas, dados monitoráveis e impactos de cinco tecnologias. | Define quais informações devem ser acompanhadas em cada tipo de ativo. |
| **Opção B — Soluções existentes** | Comparação entre TRACTIAN, IBM Maximo e Bentley AssetWise. | Identifica funcionalidades e referências tecnológicas para orientar a solução. |
| **Opção C — Cenários operacionais** | Desenvolvimento de três situações simuladas de funcionamento de um equipamento. | Demonstra como os dados podem ser interpretados e convertidos em ações de manutenção. |

O principal desafio do monitoramento de ativos rodoviários não está apenas em identificar se um equipamento está ligado ou desligado, mas em compreender sua condição e a consequência operacional de uma possível falha.

Dessa forma, o CMA deve funcionar como uma ferramenta de apoio à decisão, reunindo dados técnicos, histórico de manutenção e criticidade operacional para identificar anomalias, acompanhar a evolução da condição dos ativos e orientar as equipes sobre quais equipamentos precisam de atenção ou intervenção prioritária.

### 2.8. Limitações e Informações Não Confirmadas

Para diferenciar informações documentadas de propostas técnicas, é necessário registrar algumas limitações da pesquisa:

| Informação | Situação identificada |
| :--- | :--- |
| Existência de CFTV, PMV, SAT e Callbox em operações da Motiva | Confirmada por materiais institucionais públicos. |
| Utilização de SCA e demais tecnologias apresentadas no Challenge | Descrita no material oficial do projeto. |
| Quantidade total de cada tipo de equipamento em toda a Motiva | Não foi identificado um inventário consolidado de todas as concessões. |
| Histórico real de falhas dos equipamentos | Não foi identificado um conjunto público de ocorrências técnicas detalhadas. |
| MTBF e MTTR reais dos ativos | Não foram encontrados indicadores consolidados para os equipamentos analisados. |
| Sensores e variáveis efetivamente disponíveis em cada ativo | Não há documentação pública suficiente para confirmar todos os sinais propostos. |
| Software de gestão de manutenção utilizado pela Motiva | Não foi possível confirmar publicamente o nome e as funcionalidades completas da plataforma. |
| Utilização de TRACTIAN, IBM Maximo ou Bentley pela Motiva | Não foi encontrada evidência pública que confirme a adoção dessas soluções. |
| Limites oficiais para classificação normal, atenção e crítica | Não foram identificados parâmetros públicos específicos para todos os equipamentos analisados. |

As lacunas identificadas não impedem o desenvolvimento da proposta. O próprio Challenge permite a utilização de dados simulados, desde que sejam identificados como simulações e apresentem coerência técnica.

Para avançar no desenvolvimento do CMA, seria importante obter, quando disponíveis, o inventário de ativos, os históricos de alarmes e manutenção, os parâmetros técnicos dos equipamentos e os critérios de criticidade utilizados pelas equipes operacionais.

---

## 3. Frente 02: Base Técnica e Organização dos Dados

### 3.1. O Problema Atual e a Proposta do CMA
Atualmente, as informações dos equipamentos instalados nas rodovias da **Motiva** (câmeras CFTV, painéis PMV, sensores SAT, estações SCA e telefones Callbox) ficam dispersas em planilhas e sistemas isolados. Quando ocorre uma falha, a equipe operacional precisa cruzar dados manualmente para descobrir onde o ativo está instalado, qual é o seu histórico de falhas e qual o impacto na segurança viária.

**Solução Proposta (Cadastro Único e Inteligente):**  
Cada equipamento passa a ter uma **ficha digital padronizada** dentro do **Centro Inteligente de Monitoramento de Ativos (CMA)**, reunindo sua localização exata, grau de criticidade, histórico de manutenções e os sinais vitais enviados pela telemetria em tempo real.

---

### 3.2. Estruturação dos Dados do Ativo (Opção A)
Para facilitar a leitura e a gestão pelas equipes de operação e manutenção, os atributos de cada ativo foram organizados em **quatro blocos lógicos**:

| Bloco de Informação | Atributo (Campo) | Tipo de Dado | Exemplo Realista | Finalidade Operacional na Motiva |
| :--- | :--- | :--- | :--- | :--- |
| **1. Identificação e Local** | `id_ativo` | Texto (Chave Única) | `PMV-BR116-KM210` | Identifica o equipamento de forma única, evitando erros entre ativos próximos. |
| **1. Identificação e Local** | `tipo_equipamento` | Texto (Categoria) | `PMV` | Permite filtrar rapidamente por família (`CFTV`, `PMV`, `SAT`, `SCA`, `CALLBOX`). |
| **1. Identificação e Local** | `rodovia_trecho` | Texto | `BR-116 / Pista Sul` | Define a rodovia e o sentido da pista para despacho correto da viatura. |
| **1. Identificação e Local** | `km_localizacao` | Número Decimal | `210.5` | Facilita o cálculo de rota e o agrupamento de atendimentos próximos. |
| **2. Criticidade** | `criticidade_operacional` | Inteiro (`1` a `5`) | `5` | Mede o risco viário caso o ativo pare (nota `5` para túneis, serras e neblina). |
| **3. Telemetria (Saúde)** | `status_comunicacao` | Texto | `ONLINE` | Indica se o ativo está respondendo ao Centro de Controle Operacional (CCO). |
| **3. Telemetria (Saúde)** | `temperatura_interna_c` | Número Decimal | `56.4` | Detecta superaquecimento interno antes da queima de placas ou fontes. |
| **3. Telemetria (Saúde)** | `tensao_alimentacao_v` | Número Decimal | `11.8` | Identifica falhas na rede elétrica, baterias fracas ou problemas no painel solar. |
| **3. Telemetria (Saúde)** | `disponibilidade_7d` | Percentual (`%`) | `94.2%` | Mede a estabilidade do funcionamento do equipamento nos últimos 7 dias. |
| **4. Histórico e Decisão** | `alarmes_ultimos_7d` | Número Inteiro | `6` | Diferencia um evento isolado de uma instabilidade recorrente no equipamento. |
| **4. Histórico e Decisão** | `dias_sem_manutencao` | Número Inteiro | `145` | Controla o desgaste natural e o cumprimento do ciclo preventivo. |
| **4. Histórico e Decisão** | `indice_saude` | Número (`0` a `100`) | `52.1` | Nota única e visual que resume a condição técnica atual do equipamento. |
| **4. Histórico e Decisão** | `diagnostico_atual` | Texto | `ATENCAO` | Traduz os indicadores em uma classificação clara (`NORMAL`, `ATENCAO` ou `CRITICO`). |

---

### 3.3. Como os Dados São Organizados, Consultados e Atualizados
Para garantir rapidez na tomada de decisão mesmo com milhares de equipamentos monitorados simultaneamente, o fluxo de dados segue quatro princípios:

* **Consulta Instantânea por Índice (`O(1)`):** Os registros são estruturados em dicionários/tabelas indexadas pelo `id_ativo`. Na prática, isso funciona como o índice de um livro, permitindo localizar a ficha completa de qualquer equipamento em frações de segundo.
* **Filtragem Operacional:** O sistema permite buscar ativos por trecho da rodovia (ex.: *km 200 ao km 250*) ou por categoria (ex.: *todas as câmeras CFTV em estado de atenção*), ajudando a planejar rotas eficientes para as equipes de campo.
* **Ordenação por Prioridade de Risco (`O(n log n)`):** Utilizando algoritmos eficientes de ordenação (como o *Timsort* nativo do Python), o CMA reorganiza a fila automaticamente para que os equipamentos com maior risco apareçam sempre no topo do painel do operador.
* **Ciclo Duplo de Atualização:**
  * **Automática (Telemetria):** Em intervalos regulares (ex.: a cada 5 ou 15 minutos), o sistema recebe temperatura, tensão e disponibilidade, recalculando o Índice de Saúde.
  * **Por Ordem de Serviço (Manutenção):** Quando a equipe técnica conclui um reparo na rodovia, o registro da manutenção zera o contador `dias_sem_manutencao` e atualiza o histórico do ativo.

---

### 3.4. Fluxograma de Processamento e Atualização dos Dados
O diagrama abaixo ilustra o caminho completo da informação desde a leitura no equipamento em campo até a atualização da fila de atendimento no CCO:

![Fluxograma de Dados e Classificação — Frente 2](docs/fluxograma_frente2_cma.png)

---

### 3.5. Exemplos de Registros Simulados
Para demonstrar na prática como o cadastro único orienta a equipe da Motiva, apresentamos três cenários simulados:

#### Exemplo A — Equipamento Saudável (`NORMAL`)
```json
{
  "id_ativo": "CFTV-BR116-KM185",
  "tipo_equipamento": "CFTV",
  "rodovia_trecho": "BR-116 / Pista Norte",
  "km_localizacao": 185.0,
  "criticidade_operacional": 3,
  "status_comunicacao": "ONLINE",
  "temperatura_interna_c": 37.5,
  "tensao_alimentacao_v": 12.4,
  "disponibilidade_7d": 99.9,
  "alarmes_ultimos_7d": 0,
  "dias_sem_manutencao": 25,
  "indice_saude": 97.9,
  "diagnostico_atual": "NORMAL"
}
```
* **Interpretação para a Motiva:** Câmera operando dentro dos padrões ideais. Nenhuma ação de campo necessária; apenas monitoramento contínuo.

#### Exemplo B — Equipamento em Degradação (`ATENCAO`)
```json
{
  "id_ativo": "PMV-BR116-KM210",
  "tipo_equipamento": "PMV",
  "rodovia_trecho": "BR-116 / Pista Sul",
  "km_localizacao": 210.5,
  "criticidade_operacional": 5,
  "status_comunicacao": "ONLINE",
  "temperatura_interna_c": 56.4,
  "tensao_alimentacao_v": 11.8,
  "disponibilidade_7d": 94.2,
  "alarmes_ultimos_7d": 6,
  "dias_sem_manutencao": 145,
  "indice_saude": 52.1,
  "diagnostico_atual": "ATENCAO"
}
```
* **Interpretação para a Motiva:** Painel posicionado antes de curva acentuada apresenta aquecimento acima do normal (`56,4 °C`) e 6 quedas rápidas na semana. O sistema recomenda **agendar inspeção preventiva** antes que o equipamento apague.

#### Exemplo C — Equipamento Crítico (`CRITICO`)
```json
{
  "id_ativo": "SCA-BR116-KM242",
  "tipo_equipamento": "SCA",
  "rodovia_trecho": "BR-116 / Trecho de Serra",
  "km_localizacao": 242.8,
  "criticidade_operacional": 5,
  "status_comunicacao": "INSTAVEL",
  "temperatura_interna_c": 58.0,
  "tensao_alimentacao_v": 10.9,
  "disponibilidade_7d": 81.0,
  "alarmes_ultimos_7d": 9,
  "dias_sem_manutencao": 195,
  "indice_saude": 7.5,
  "diagnostico_atual": "CRITICO"
}
```
* **Interpretação para a Motiva:** Estação meteorológica em ponto crítico de neblina com queda grave de bateria (`10,9 V`) e perda de dados. O ativo sobe automaticamente para o **topo da fila de emergência** para atendimento imediato.
* 

---

## 4. Frente 03: Arquitetura e Inteligência de Decisão

### 4.1. Principais camadas de funcionalidade

* Camada de aquisição e ingestão (Baseada no fluxo da imagem):
	• Recepção: Os registros são recebidos em arquivos/ planilhas para conversão dos dados.
	• Padronização e validação: Converte as entradas para o formato JSON e valida integridade, tipos e faixas aceitáveis. Dados corrompidos são rejeitados com feedback imediato; dados válidos seguem para o banco.
* Camada de armazenamento e organização:
	• Persistência inicial: Todo novo registro entra na base de equipamentos com criticidade zero (estado neutro), aguardando enriquecimento.
	• Estruturação: Separa dados cadastrais (tipo de ativo, localização, especificações) de séries temporais (histórico de medições).
* Camada de processamento e diagnóstico:
	• Motor de regras e análise: Cruza as medições atuais com limites operacionais e histórico para detectar anomalias e calcular o índice de saúde.
	• Atualização de registro: Sobrescreve a criticidade inicial no banco de dados conforme os atributos do equipamento e seu estado atual, definindo sua posição na fila de manutenção.

### 4.2. Combinação de variáveis para recomendações de manutenção

Para transformar dados brutos em ações práticas, o motor de decisão cruza três dimensões em uma Matriz de Priorização:
1. Condição do equipamento (Índice de Saúde - 0 a 100%): Mede o estado físico atual com base nos desvios dos sensores em relação à operação normal.
2. Risco de falha: Avalia a velocidade de degradação (tendência) e a probabilidade de quebra no curto prazo.
3. Criticidade operacional: Reflete o impacto da parada daquele ativo específico na produção, segurança ou meio ambiente (conforme os atributos de cada tipo de equipamento).

### 4.3. Apresentação dos resultados aos gestores

O painel gerencial consolida as saídas do sistema em três visões principais para facilitar a tomada de decisão:
* Gráficos de tendências: Exibem a evolução temporal dos parâmetros críticos (ex.: aumento gradual de temperatura) e projetam o tempo estimado até a falha, permitindo agir antes da quebra.
* Comparação dos índices de saúde: Apresenta rankings e gráficos de barras agrupados por setor, linha ou tipo de equipamento, destacando rapidamente os ativos mais degradados e a distribuição da fila de prioridades.
* Visualização da localização dos ativos: Utiliza mapas de regiões ou plantas baixas georreferenciadas com marcadores, segundo a criticidade atual, facilitando o deslocamento das equipes de campo.

### 4.4. Fluxograma da Arquitetura da Solução

O diagrama a seguir apresenta a ingestão de dados até a fila de prioridade.

![Fluxograma de Arquitetura da Solução — Frente 3](docs/fluxograma_frente3.png)

---

## 5. Uso de Computação e IA

O CMA se apoia em duas bases complementares: os **fundamentos da Ciência da Computação**, responsáveis por organizar, consultar e priorizar os dados dos ativos de forma eficiente, e a **Inteligência Artificial**, que amplia a capacidade de antecipar falhas a partir do comportamento histórico dos equipamentos. A combinação dessas duas frentes permite que dados operacionais dispersos se convertam em recomendações de manutenção objetivas e justificáveis.

### 5.1. Fundamentos Computacionais Aplicados ao CMA

A primeira etapa da solução não depende de IA, mas de uma boa organização da informação. Sem dados padronizados e acessíveis, nenhuma análise posterior seria confiável. Nesse sentido, o CMA aplica:

* **Estruturas de dados indexadas:** cada equipamento é identificado por um código único (`id_ativo`), utilizado como chave em dicionários/JSON e tabelas relacionais. Isso possibilita recuperar o cadastro e o histórico de um ativo em tempo constante (`O(1)`), mesmo com milhares de registros.
* **Busca, filtragem e ordenação:** os ativos podem ser filtrados por rodovia, quilômetro, tipo de equipamento ou estado de criticidade, e ordenados automaticamente (`Timsort — O(n log n)`) para que os casos de maior risco apareçam primeiro na fila de atendimento.
* **Regras de decisão explícitas:** o **Índice de Saúde (0 a 100)** é calculado por regras condicionais e pesos definidos pela equipe, e depois cruzado com a criticidade operacional do trecho. Como cada etapa é rastreável, o gestor consegue compreender por que determinado alerta foi gerado.

### 5.2. Inteligência Artificial e Análise Preditiva

Sobre essa base estruturada, a IA tem como papel apoiar a transição da manutenção **reativa** — em que a equipe atua somente após a falha — para a manutenção **preditiva**, em que a intervenção ocorre antes da interrupção do serviço. As principais aplicações previstas são:

* **Identificação de anomalias:** reconhecimento de padrões que dificilmente seriam percebidos em análises manuais, como a elevação gradual da temperatura interna de um equipamento associada a perdas intermitentes de comunicação, sinais que costumam anteceder a falha de uma fonte de alimentação.
* **Análise de tendência:** uso de técnicas como regressão linear para estimar a velocidade de degradação dos indicadores e projetar o tempo provável até que um limite crítico seja atingido.
* **Evolução nas próximas sprints:** preparação da base de dados para receber modelos de classificação de risco mais sofisticados e, futuramente, assistentes de apoio à decisão voltados aos operadores do Centro de Controle Operacional (CCO).

> [!NOTE]
> A IA atua como **apoio** à decisão, e não como substituta do julgamento técnico. As recomendações geradas pelo sistema devem sempre ser validadas pela equipe de manutenção.

### 5.3. Uso Responsável de IA na Elaboração do Projeto

Seguindo as orientações do **Challenge 2026 (Motiva + FIAP)**, o Grupo 18 utilizou ferramentas de IA Generativa (como ChatGPT e Gemini) de forma pontual e transparente durante a Sprint 01, com as seguintes finalidades:

* Apoiar a organização da estrutura da documentação e a revisão da clareza dos textos.
* Auxiliar na busca de referências bibliográficas, normas de Sistemas Inteligentes de Transportes (ITS) e soluções de mercado para comparação.
* Conferir a consistência das fórmulas propostas para o Índice de Saúde e para a análise de tendências.

> **Nota de Autoria:** as regras de negócio, os critérios de criticidade, os pesos dos indicadores, os cenários simulados e as decisões de arquitetura foram elaborados, discutidos e validados pelos integrantes do **Grupo 18**. As ferramentas de IA foram utilizadas apenas como suporte, cabendo à equipe a análise crítica e a responsabilidade técnica sobre todo o conteúdo apresentado.

---

## 6. Planos para a Sprint 2

Na Sprint 02, o objetivo é transformar a modelagem conceitual construída na Sprint 01 em um **protótipo funcional** do CMA, capaz de gerar dados simulados, calcular indicadores de saúde, priorizar ativos e exibir os resultados em um painel visual. Para isso, o trabalho será dividido em duas partes: uma **pré-pesquisa de tecnologias** e o **desenvolvimento incremental** das funcionalidades.

### 6.1. Pré-pesquisa de Tecnologias

Antes de iniciar a implementação, a equipe fará um estudo comparativo das tecnologias candidatas, avaliando curva de aprendizado, aderência ao problema, bibliotecas disponíveis e viabilidade dentro do prazo da sprint.

| Tecnologia | Possível aplicação no CMA | Pontos fortes | Pontos de atenção |
| :--- | :--- | :--- | :--- |
| **Python** | Geração de dados simulados, motor analítico (Índice de Saúde, risco, tendência), API e dashboard. | Linguagem já utilizada no curso; ecossistema maduro para dados e IA (Pandas, NumPy, Scikit-learn, Plotly, Streamlit, Flask/FastAPI). | Menor desempenho em aplicações de tempo real com alto volume; interfaces gráficas mais simples. |
| **Unity (C#)** | Simulação visual e interativa dos equipamentos rodoviários (CFTV, PMV, SAT, SCA, Callbox) em um trecho de rodovia, permitindo acionar falhas e acompanhar o comportamento dos ativos e o controle dos equipamentos. | Representação visual imersiva (2D/3D); facilita demonstrações e o entendimento dos cenários operacionais. | Curva de aprendizado maior; exige integração com o motor analítico (por exemplo, via API REST com o back-end em Python). |
| **Java** | Back-end corporativo para cadastro de ativos, regras de negócio e integração com bancos de dados (por exemplo, com Spring Boot). | Linguagem robusta e amplamente usada em sistemas corporativos; forte tipagem e boa escalabilidade. | Maior verbosidade e tempo de desenvolvimento; ecossistema de análise de dados menos prático que o do Python. |

**Critérios de escolha:** ao final da pré-pesquisa, a equipe definirá a combinação de tecnologias considerando (1) o domínio atual dos integrantes, (2) o tempo disponível na sprint, (3) a facilidade de integração entre os módulos e (4) o potencial de evolução da solução nas sprints seguintes.

> [!TIP]
> Uma alternativa em estudo é adotar **Python** como núcleo de dados e análise, expondo os resultados por meio de uma API, e utilizar **Unity** como camada de simulação e controle visual dos equipamentos. O **Java** permanece como opção para um back-end mais estruturado, caso o projeto evolua para uma arquitetura corporativa.

**Entregável da pré-pesquisa:** documento comparativo com a justificativa das tecnologias escolhidas e uma prova de conceito simples (por exemplo, leitura dos dados simulados e cálculo do Índice de Saúde de um ativo).

### 6.2. Plano de Desenvolvimento

| Etapa | Funcionalidade a desenvolver | Tecnologias previstas | Entregável |
| :--- | :--- | :--- | :--- |
| **1. Pré-pesquisa** | Estudo comparativo de Python, Unity e Java e definição da stack do protótipo. | Python, Unity (C#), Java | Documento de decisão tecnológica e prova de conceito. |
| **2. Base de dados** | Gerador de dataset simulado realista (30+ ativos com histórico de 30 dias). | Python, Pandas, JSON/CSV | Base de dados estruturada. |
| **3. Motor analítico** | Cálculo do Índice de Saúde, Matriz de Risco e análise de tendência por regressão linear. | Python, NumPy, Scikit-learn | Módulo de diagnóstico. |
| **4. Estrutura e busca** | Busca por ID/trecho e ordenação por prioridade de atendimento. | Python (estruturas de dados) ou Java | API / CLI de consulta. |
| **5. Simulação dos equipamentos** | Ambiente visual para representar os equipamentos e simular cenários normal, de atenção e crítico. | Unity (C#) integrado via API | Protótipo de simulação (opcional, conforme resultado da pré-pesquisa). |
| **6. Dashboard visual** | Painel interativo com gráficos de tendência, ranking de criticidade e status dos ativos. | Streamlit ou Flask + Plotly | Protótipo funcional v1. |

---

## 7. Conclusão

Cada equipamento que para de funcionar em uma rodovia representa mais do que um custo de reparo: é uma câmera que deixa de registrar um acidente, um painel que não alerta sobre congestionamento à frente ou um Callbox que não atende um motorista em situação de emergência. Hoje, as informações que poderiam evitar essas falhas existem, mas estão espalhadas em sistemas e planilhas que não conversam entre si.

O **Centro Inteligente de Monitoramento de Ativos (CMA)** proposto pos nós foi concebido para resolver exatamente todos esses problemas: reunir os dados dos ativos rodoviários em uma base única, avaliar continuamente a condição de cada equipamento e indicar, de forma clara e justificada, **onde, quando e por que** a equipe de manutenção deve agir.

### 7.1. Por que escolher o CMA do nosso grupo

* **Solução pensada para a realidade da rodovia:** o CMA não é uma ferramenta industrial genérica adaptada. A modelagem foi construída a partir dos equipamentos que a Motiva efetivamente opera — CFTV, PMV, SAT, SCA e Callbox —, considerando suas falhas típicas, seus dados de monitoramento e o impacto operacional de cada parada.
* **Decisões explicáveis, não "caixas-pretas":** o Índice de Saúde e a Matriz de Priorização seguem regras e pesos transparentes. O gestor sabe exatamente por que um ativo foi classificado como `ATENCAO` ou `CRITICO`, o que gera confiança na ferramenta e facilita auditorias e prestação de contas.
* **Prioridade orientada por risco real:** a fila de manutenção não considera apenas o estado do equipamento, mas cruza condição, tendência de degradação e criticidade operacional do trecho. Assim, recursos limitados de equipes e peças são direcionados para onde o risco à segurança e à operação é maior.
* **Da manutenção reativa à preditiva:** a análise de tendência permite antecipar falhas antes que elas interrompam o serviço, reduzindo deslocamentos emergenciais, tempo de indisponibilidade e custos com reparos corretivos.
* **Inspirado no mercado, ajustado à Motiva:** analisamos soluções consolidadas, como TRACTIAN, IBM Maximo e Bentley AssetWise, incorporando suas melhores práticas — monitoramento contínuo, índices de saúde e gestão de inspeções — em uma proposta mais enxuta e direcionada às operações rodoviárias específicas à Motiva.

### 7.2. Valor Entregue à Motiva

| Benefício | Como o nosso CMA entrega |
| :--- | :--- |
| **Mais segurança ao usuário** | Equipamentos críticos para a segurança viária são identificados e priorizados antes de falharem. |
| **Maior disponibilidade dos ativos** | Alertas antecipados reduzem o tempo em que câmeras, painéis e sensores ficam inoperantes. |
| **Redução de custos operacionais** | Menos intervenções emergenciais e melhor planejamento de equipes, rotas e peças de reposição. |
| **Gestão baseada em dados** | Painel com tendências, rankings e localização dos ativos apoia decisões rápidas e fundamentadas. |
| **Rastreabilidade e conformidade** | Histórico de condição e de intervenções registrado por ativo, apoiando auditorias e indicadores de nível de serviço. |

> **Em resumo:** o nosso CMA transforma dados dispersos em decisões de manutenção inteligentes, rastreáveis e orientadas por risco. Mais do que um painel de monitoramento, é uma ferramenta de gestão que ajuda a Motiva a proteger quem trafega pelas suas rodovias, otimizar seus recursos e manter a excelência operacional que é referência no setor.

---

## 8. Referências

### 8.1. Frente 01

* **CORMEN, Thomas H. et al.** *Algoritmos: Teoria e Prática*. 3. ed. Rio de Janeiro: Elsevier, 2012.  
  *Aplicação no projeto:* Fundamentação teórica sobre estruturas de dados, tabelas hash para busca em tempo constante $O(1)$ e análise de eficiência de algoritmos de ordenação $O(n \log n)$.

* **DATE, C. J.** *Introdução a Sistemas de Bancos de Dados*. 8. ed. Rio de Janeiro: Elsevier, 2004.  
  *Aplicação no projeto:* Conceitos de modelagem relacional, definição de chaves primárias (`id_ativo`), integridade referencial e normalização de registros históricos.

* **DNIT — Departamento Nacional de Infraestrutura de Transportes.** *Manual de Sistemas Inteligentes de Transportes (ITS)*. Brasília: DNIT, 2021.  
  *Aplicação no projeto:* Classificação oficial, requisitos operacionais e parâmetros técnicos de equipamentos de campo em rodovias (CFTV, PMV, SAT, SCA e Callbox).

* **ELMASRI, Ramez; NAVATHE, Shamkant B.** *Sistemas de Banco de Dados*. 7. ed. São Paulo: Pearson, 2018.  
  *Aplicação no projeto:* Estruturação de atributos de telemetria, indexação de dados e estratégias de consulta e atualização de registros operacionais.

* **KARDEC, Alan; NASCIF, Júlio.** *Manutenção: Função Estratégica*. 4. ed. Rio de Janeiro: Qualitymark, 2013.  
  *Aplicação no projeto:* Definição dos indicadores de condição de ativos, controle de histórico de intervenções e critérios técnicos para transição da manutenção corretiva para a preditiva.

* **PRESSMAN, Roger S.; MAXIM, Bruce R.** *Engenharia de Software: Uma Abordagem Profissional*. 8. ed. Porto Alegre: AMGH, 2016.  
  *Aplicação no projeto:* Boas práticas de documentação técnica, rastreabilidade de requisitos e modelagem de fluxos de dados para sistemas de apoio à decisão.

### 8.2. Frente 02

* **CORMEN, Thomas H. et al.** *Algoritmos: Teoria e Prática*. 3. ed. Rio de Janeiro: Elsevier, 2012.  
  *Aplicação no projeto:* Fundamentação teórica sobre estruturas de dados, tabelas hash para busca em tempo constante $O(1)$ e análise de eficiência de algoritmos de ordenação $O(n \log n)$.

* **DATE, C. J.** *Introdução a Sistemas de Bancos de Dados*. 8. ed. Rio de Janeiro: Elsevier, 2004.  
  *Aplicação no projeto:* Conceitos de modelagem relacional, definição de chaves primárias (`id_ativo`), integridade referencial e normalização de registros históricos.

* **DNIT — Departamento Nacional de Infraestrutura de Transportes.** *Manual de Sistemas Inteligentes de Transportes (ITS)*. Brasília: DNIT, 2021.  
  *Aplicação no projeto:* Classificação oficial, requisitos operacionais e parâmetros técnicos de equipamentos de campo em rodovias (CFTV, PMV, SAT, SCA e Callbox).

* **ELMASRI, Ramez; NAVATHE, Shamkant B.** *Sistemas de Banco de Dados*. 7. ed. São Paulo: Pearson, 2018.  
  *Aplicação no projeto:* Estruturação de atributos de telemetria, indexação de dados e estratégias de consulta e atualização de registros operacionais.

* **KARDEC, Alan; NASCIF, Júlio.** *Manutenção: Função Estratégica*. 4. ed. Rio de Janeiro: Qualitymark, 2013.  
  *Aplicação no projeto:* Definição dos indicadores de condição de ativos, controle de histórico de intervenções e critérios técnicos para transição da manutenção corretiva para a preditiva.

* **PRESSMAN, Roger S.; MAXIM, Bruce R.** *Engenharia de Software: Uma Abordagem Profissional*. 8. ed. Porto Alegre: AMGH, 2016.  
  *Aplicação no projeto:* Boas práticas de documentação técnica, rastreabilidade de requisitos e modelagem de fluxos de dados para sistemas de apoio à decisão.

### 8.3. Documentação Institucional do Desafio

* **MOTIVA; FIAP.** *Documento Oficial Challenge 2026 — Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA)*. São Paulo: FIAP, 2026.  
  *Aplicação no projeto:* Escopo geral do desafio, descrição dos equipamentos rodoviários da Motiva e diretrizes das Frentes 1, 2 e 3 da Sprint 01.