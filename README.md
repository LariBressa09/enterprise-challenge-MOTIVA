[README_Frente2.md](https://github.com/user-attachments/files/35548509/README_Frente2.md)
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

- [Contexto e Problema](#contexto-e-problema)
- [Frente 01: Contexto e Problema](#frente-01-contexto-e-problema)
- [Frente 02: Base Técnica e Organização dos Dados](#frente-02-base-técnica-e-organização-dos-dados)
- [Frente 03: Arquitetura e Inteligência de Decisão](#frente-03-arquitetura-e-inteligência-de-decisão)
- [Dados e Indicadores](#dados-e-indicadores)
- [Arquitetura da Solução](#arquitetura-da-solução)
- [Regras de Negócio](#regras-de-negócio)
- [Painel Operacional](#painel-operacional)
- [Uso de Computação e IA](#uso-de-computação-e-ia)
- [Planos para a Sprint 2](#planos-para-a-sprint-2)
- [Referências](#referências)

---

## 1. Contexto e Problema

A **Motiva** é uma das maiores empresas de infraestrutura de mobilidade do Brasil, responsável pela administração e operação de malhas rodoviárias essenciais para o transporte no país. Para garantir a segurança dos motoristas, a fluidez do tráfego e a continuidade das operações, a concessionária depende de uma ampla rede de **Sistemas Inteligentes de Transporte (ITS)**.

Por fazerem uma administração extensa de um número grande de equipamentos, acaba sendo gerado um fluxo contínuo de dados de funcionamento, telemetria e registros de manutenção; porém, essas informações encontram-se **fragmentadas em sistemas heterogêneos e planilhas isoladas**. Essa dispersão cria gargalos operacionais críticos que precisam ser solucionados.

Diante desse cenário, surge a questão norteadora da solução:

> *Como transformar dados dispersos de condição de ativos rodoviários em decisões de manutenção preditiva, rastreáveis e orientadas por risco, por meio de um **Centro Inteligente de Monitoramento de Ativos (CMA)**?*

---

## 2. Frente 01: Contexto e Problema

> **Responsável:** Kelven *(AQUI É SUA PARTE)*

*Espaço reservado para o desenvolvimento da Frente 01.*

---

## 3. Frente 02 — Base Técnica e Organização dos Dados (Opção A)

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
<img width="1979" height="2380" alt="fluxograma_frente2_cma" src="https://github.com/user-attachments/assets/02194826-38ea-4fbb-a5b8-c54edb3100d4" />


[REFERENCIAS.md](https://github.com/user-attachments/files/35548577/REFERENCIAS.md)

---

## 4. Frente 03: Arquitetura e Inteligência de Decisão

> ### 4.1. Principais camadas de funcionalidade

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

> ### 4.4.
O diagrama a seguir apresenta a ingestão de dados até a fila de prioridade.

---

## 5. Dados e Indicadores

*Seção em desenvolvimento.*

---

## 6. Arquitetura da Solução

*Seção em desenvolvimento.*

---

## 7. Regras de Negócio

*Seção em desenvolvimento.*

---

## 8. Painel Operacional

*Seção em desenvolvimento.*

---

## 9. Uso de Computação e IA

A solução do **Centro Inteligente de Monitoramento de Ativos (CMA)** combina fundamentos clássicos da Ciência da Computação com técnicas de Inteligência Artificial para transformar dados brutos da rodovia em decisões de manutenção rápidas e seguras.

### 9.1. O Papel da Computação na Estruturação e Agilidade do CMA
Antes de aplicar qualquer inteligência avançada, o sistema precisa organizar grandes volumes de dados com eficiência e baixo custo computacional:
* **Padronização e Estruturas de Dados:** Uso de registros estruturados (dicionários/JSON e tabelas relacionais) indexados pelo código único do equipamento (`id_ativo`), permitindo localizar o histórico completo de qualquer ativo em frações de segundo (`complexidade O(1)`).
* **Algoritmos de Busca e Ordenação:** Aplicação de filtros por rodovia, quilômetro ou tipo de equipamento e ordenação automática (`Timsort — complexidade O(n log n)`) para colocar no topo da tela os ativos com maior risco operacional.
* **Lógica de Decisão Rastreável:** Uso de regras condicionais claras para calcular o **Índice de Saúde (0 a 100)** e cruzar esse resultado com a criticidade do trecho, garantindo que o gestor entenda exatamente o motivo de cada alerta.

### 9.2. O Papel da Inteligência Artificial e Análise Preditiva no CMA
A Inteligência Artificial atua no CMA para tirar a equipe de manutenção do modo "reativo" (consertar depois que quebra) e levá-la ao modo "preditivo" (agir antes da falha):

* **Detecção de Anomalias Comportamentais:** Identificação de padrões anormais que passariam despercebidos em planilhas comuns — por exemplo, um aumento gradual de temperatura interna combinado com pequenas quedas de comunicação que antecedem a queima de uma fonte.
* **Evolução Futura (Sprints Seguintes):** Preparação da base de dados para incorporar modelos mais avançados de classificação de risco e assistentes de apoio à decisão para os operadores do Centro de Controle Operacional (CCO).

### 9.3. Uso Ético e Transparente de IA no Desenvolvimento do Projeto
Em alinhamento com as diretrizes do **Challenge 2026 (Motiva + FIAP)**, o Grupo 18 utilizou ferramentas de Inteligência Artificial Generativa (como ChatGPT e Gemini) exclusivamente como apoio metodológico durante a Sprint 01 para:
* Estruturar a organização inicial da documentação técnica e revisar a clareza da escrita.
* Explorar referências bibliográficas, padrões normativos de Sistemas Inteligentes de Transportes (ITS) e comparações de ferramentas de mercado.
* Validar a coerência matemática das fórmulas propostas para o Índice de Saúde e para a análise de tendências.

> **Nota de Autoria:** Todas as regras de negócio, critérios de criticidade, pesos dos indicadores, cenários simulados e decisões de arquitetura foram definidos, analisados e validados criticamente pelos integrantes do **Grupo 18**, garantindo total domínio técnico sobre a solução apresentada.


---

## 10. Planos para a Sprint 2

*Seção em desenvolvimento.*

---

## 11. Referências


- `[3]` *Inserir referência correspondente.*
- `[9]# Referências Bibliográficas — Challenge 2026 (Motiva + FIAP)

Este arquivo reúne as fontes técnicas, normativas e acadêmicas utilizadas na pesquisa e especificação do **Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA)**.

---

## Frente 2 — Base Técnica, Estruturação de Dados e Algoritmos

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

---

## Documentação Institucional do Desafio

* **MOTIVA; FIAP.** *Documento Oficial Challenge 2026 — Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA)*. São Paulo: FIAP, 2026.  
  *Aplicação no projeto:* Escopo geral do desafio, descrição dos equipamentos rodoviários da Motiva e diretrizes das Frentes 1, 2 e 3 da Sprint 01.
` *Inserir referência correspondente.*
