# Indicadores-de-Performance
INDICADORES DE DESEMPENHO: CONCEITOS, FERRAMENTAS E APLICAÇÕES INDUSTRIAIS COM FOCO NO OEE
# INDICADORES DE DESEMPENHO: CONCEITOS, FERRAMENTAS E APLICAÇÕES INDUSTRIAIS COM FOCO NO OEE

**Resumo:** O presente trabalho tem como objetivo apresentar os fundamentos dos indicadores de desempenho, sua construção a partir de dados, sua importância estratégica para organizações e sua aplicação prática por meio de plataformas de visualização de dados, especialmente o Power BI. Como indicador central, destaca-se o OEE (Overall Equipment Effectiveness), amplamente utilizado na indústria para mensurar a eficiência global dos equipamentos, sendo decomposto em seus três componentes: Disponibilidade, Desempenho e Qualidade. A metodologia adotada é de caráter bibliográfico, fundamentada em autores clássicos da administração estratégica e gestão do desempenho, como Kaplan e Norton (1996; 2004), Neely (2007) e Ohno (1997).

**Palavras-chave:** Indicadores de desempenho. OEE. Dashboard. Power BI. Gestão industrial.

---

## 1 INDICADORES: APRESENTAÇÃO E FORMATO DAS AULAS

O conteúdo a seguir está estruturado de forma didática, partindo dos conceitos fundamentais de indicadores e dados, passando pela análise de ferramentas de visualização, até chegar à aplicação prática do OEE no Power BI. Cada seção apresenta definições, embasamento bibliográfico e exemplos concretos, permitindo ao estudante compreender não apenas o conceito isolado, mas sua inserção em contextos reais de gestão.

---

### 1.1 O que são indicadores?

O conceito de indicador remete à necessidade humana de medir e acompanhar fenômenos ao longo do tempo. No ambiente organizacional, essa necessidade se torna ainda mais relevante, pois é por meio dos indicadores que gestores obtêm informações objetivas para fundamentar suas decisões.

#### 1.1.1 Fundamentação bibliográfica

Com base em Kaplan e Norton (1996), os indicadores são instrumentos de mensuração que traduzem a estratégia organizacional em objetivos concretos e mensuráveis, permitindo o acompanhamento sistemático do desempenho em diversas perspectivas — financeira, de clientes, de processos internos e de aprendizado e crescimento. Os autores afirmam que:

> "O que não pode ser medido não pode ser gerenciado. O Balanced Scorecard traduz a missão e a estratégia das empresas num conjunto abrangente de medidas de desempenho que serve de base para um sistema de medição e gestão estratégica." (KAPLAN; NORTON, 1996, p. 2)

Neely (2007) complementa essa visão ao definir medição de desempenho como o processo de quantificar a eficiência e a eficácia das ações tomadas por uma organização. Para o autor, um indicador bem construído permite identificar lacunas entre o desempenho atual e o desempenho desejado, subsidiando ações corretivas e preventivas.

No contexto da produção industrial, Ohno (1997), ao descrever o Sistema Toyota de Produção, ressalta que a padronização e o monitoramento contínuo de indicadores operacionais são pilares fundamentais para a eliminação de desperdícios e a melhoria contínua dos processos produtivos.

#### 1.1.2 Como se constrói um indicador?

A construção de um indicador envolve etapas metodológicas bem definidas: identificação da necessidade de mensuração, definição do objetivo do indicador, coleta e tratamento dos dados, estabelecimento de metas e periodicidade de acompanhamento, e definição dos responsáveis pela análise e comunicação dos resultados.

##### 1.1.2.1 O que são dados?

Antes de compreender os indicadores, é fundamental entender o conceito de dado, que é sua matéria-prima. Com base em Neely (2007), dados são registros brutos de fatos, eventos ou transações, sem interpretação ou contexto atribuídos. Por si só, um dado isolado possui pouco valor analítico; é a organização, o tratamento e a contextualização dos dados que os transformam em informações e, posteriormente, em indicadores.

Exemplos de dados brutos no ambiente industrial incluem: número de peças produzidas por turno, horas de parada de máquina, quantidade de produtos com defeito, tempo de ciclo de cada operação, entre outros. Quando esses dados são coletados sistematicamente, tratados e apresentados de forma organizada, tornam-se indicadores de desempenho.

##### 1.1.2.2 Da coleta de dados à construção do indicador

Indicadores são construídos a partir de dados coletados conforme a necessidade a ser apresentada, controlada e referenciada, de modo que todos os envolvidos tenham conhecimento sobre a demanda e o desempenho do processo. Kaplan e Norton (2004) destacam que a escolha dos indicadores certos está diretamente ligada ao mapa estratégico da organização: cada objetivo estratégico deve ser traduzido em pelo menos um indicador mensurável, com metas, responsáveis e frequência de acompanhamento claramente definidos.

Para que um indicador seja eficaz, Neely (2007) sugere que ele atenda aos seguintes critérios: ser relevante para a decisão a ser tomada; ser objetivo e não ambíguo; ser de fácil coleta e atualização; permitir comparação ao longo do tempo; e ser compreensível para todos os envolvidos.

---

### 1.2 Qual a importância dos indicadores?

#### 1.2.1 Indicadores como ferramentas de apoio à decisão

Os indicadores são importantes ferramentas que auxiliam na tomada de decisões relevantes tanto para as áreas de negócios quanto para a vida cotidiana. Kaplan e Norton (1996) argumentam que as organizações que adotam sistemas estruturados de indicadores tendem a apresentar maior alinhamento entre suas estratégias e suas ações operacionais, resultando em melhor desempenho global.

No âmbito pessoal, o raciocínio por indicadores também se aplica: ao monitorar gastos mensais, horas de estudo ou metas de saúde, o indivíduo passa a tomar decisões mais embasadas e a identificar desvios com maior agilidade. O princípio é o mesmo: medir para gerenciar.

#### 1.2.2 Quais áreas utilizam os indicadores?

Os indicadores de desempenho permeiam praticamente todas as áreas do conhecimento e da gestão organizacional. A seguir, são apresentados exemplos de aplicação em contextos industriais e em fontes de dados abertos.

##### 1.2.2.1 Exemplos de aplicações industriais

No ambiente industrial, os indicadores são utilizados para monitorar a eficiência dos processos produtivos, a qualidade dos produtos, a segurança do trabalho e a manutenção dos equipamentos. Entre os principais, destacam-se:

- **OEE (Overall Equipment Effectiveness):** mede a eficiência global dos equipamentos, combinando disponibilidade, desempenho e qualidade;
- **Taxa de Refugo:** percentual de produtos fora de especificação em relação ao total produzido;
- **MTBF (Mean Time Between Failures):** tempo médio entre falhas de um equipamento;
- **MTTR (Mean Time To Repair):** tempo médio para reparo de uma falha;
- **Índice de Acidentes:** número de acidentes de trabalho por período, utilizado na gestão de segurança;
- **Produtividade por Turno:** quantidade de unidades produzidas por hora trabalhada.

Ohno (1997) ressalta que o monitoramento constante desses indicadores é indispensável para a filosofia do Sistema Toyota de Produção, especialmente no que se refere ao Kaizen (melhoria contínua) e à eliminação dos sete tipos de desperdício: superprodução, espera, transporte, processamento excessivo, estoque, movimentação desnecessária e defeitos.

##### 1.2.2.2 Áreas diferentes e dados abertos

Além do setor industrial, os indicadores são amplamente utilizados em outras áreas, sustentados por bases de dados públicas. Alguns exemplos:

- **ANEEL:** disponibiliza indicadores como DEC (Duração Equivalente de Interrupção por Consumidor) e FEC (Frequência Equivalente de Interrupção por Consumidor), que medem a qualidade do fornecimento de energia elétrica;
- **IBGE:** indicadores como IPCA, taxa de desemprego, PIB per capita e Índice de Gini são amplamente utilizados por gestores públicos, pesquisadores e empresas;
- **DataSUS:** indicadores de mortalidade, internações e cobertura vacinal, permitindo o monitoramento do sistema de saúde pública;
- **INEP:** o IDEB (Índice de Desenvolvimento da Educação Básica) combina aprovação escolar e desempenho em provas para avaliar a qualidade da educação no Brasil.

---

## 2 PLATAFORMAS DE APRESENTAÇÃO DE DADOS

Uma vez coletados e tratados, os dados precisam ser apresentados de forma clara, acessível e visualmente eficiente. É nesse contexto que surgem os dashboards e painéis de controle.

### 2.1 O que é um Dashboard / Painel de Controle?

Um dashboard é uma interface visual que concentra os principais indicadores de desempenho de uma organização, apresentando-os de forma sintética por meio de gráficos, tabelas e medidores. O objetivo central é permitir uma leitura rápida da situação atual, facilitando a identificação de desvios e a tomada de decisões.

#### 2.1.1 Ferramentas desenvolvidas internamente

Os dados podem ser processados e apresentados por meio de programas internos da organização, desenvolvidos de forma orgânica pelas próprias equipes de tecnologia. Esses sistemas customizados têm a vantagem de atender especificamente às necessidades da empresa, integrando-se aos processos e sistemas já existentes (ERP, MES, SCADA, entre outros). No entanto, demandam investimento em desenvolvimento e manutenção contínua.

#### 2.1.2 Power BI como plataforma de visualização

O Power BI, desenvolvido pela Microsoft, é uma das ferramentas de Business Intelligence mais utilizadas no mundo. Permite conectar diversas fontes de dados (planilhas, bancos de dados, APIs, arquivos CSV), transformar e tratar esses dados, e criar visualizações interativas e dinâmicas.

Entre suas principais funcionalidades destacam-se: atualização automática dos dados, criação de medidas e cálculos via linguagem DAX (Data Analysis Expressions), publicação de relatórios na nuvem para acesso compartilhado, e integração com Excel e Azure.

No contexto das aulas, o Power BI será a plataforma utilizada para o desenvolvimento prático dos indicadores, permitindo ao estudante construir e visualizar indicadores reais, incluindo o OEE e seus componentes.

---

## 3 O INDICADOR OEE (OVERALL EQUIPMENT EFFECTIVENESS)

O OEE, ou Eficiência Global de Equipamentos, é um dos indicadores mais relevantes na manufatura. Desenvolvido no âmbito da metodologia TPM (Total Productive Maintenance), tem como objetivo mensurar o quanto um equipamento está sendo utilizado eficientemente em relação ao seu potencial máximo.

Ohno (1997) destaca que a busca pela máxima eficiência dos equipamentos é um dos pilares do Sistema Toyota de Produção, pois perdas de disponibilidade, desempenho e qualidade representam desperdícios que devem ser continuamente eliminados.

### 3.1 Quais indicadores formam o OEE?

O OEE é um indicador composto, calculado a partir de três índices independentes:

$$\text{OEE} = \text{Disponibilidade} \times \text{Desempenho} \times \text{Qualidade}$$

Cada índice pode ser analisado de forma independente, fornecendo informações sobre diferentes tipos de perdas no processo produtivo.

#### 3.1.1 Apresentação dos indicadores: conceito e exemplos de aplicação

##### 3.1.1.1 Disponibilidade

Mede o percentual de tempo em que o equipamento esteve efetivamente em operação em relação ao tempo planejado. É afetada por paradas não planejadas (quebras) e planejadas (setups, manutenções).

$$\text{Disponibilidade} = \frac{\text{Tempo de Operação}}{\text{Tempo Planejado}} \times 100$$

> **Exemplo:** com 8 horas planejadas e 1 hora de parada por quebra, o Tempo de Operação é 7 horas → **Disponibilidade = 87,5%**

Além do OEE, esse indicador é utilizado na gestão de manutenção junto ao MTBF e MTTR para avaliar a confiabilidade dos equipamentos.

##### 3.1.1.2 Desempenho

Compara a velocidade real de produção com a velocidade ideal do equipamento. Perdas de desempenho ocorrem quando o equipamento opera abaixo de sua capacidade máxima.

$$\text{Desempenho} = \frac{\text{Quantidade Real Produzida}}{\text{Quantidade Ideal}} \times 100$$

> **Exemplo:** capacidade nominal de 100 peças/hora, 7 horas de operação → ideal = 700 peças. Produzidas = 630 peças → **Desempenho = 90%**

Utilizado isoladamente para análise de capacidade produtiva e dimensionamento de linhas.

##### 3.1.1.3 Qualidade

Mede o percentual de produtos que atendem às especificações em relação ao total produzido, descontando refugos e retrabalhos. Kaplan e Norton (2004) ressaltam que indicadores de qualidade são essenciais para a perspectiva de processos internos no Balanced Scorecard.

$$\text{Qualidade} = \frac{\text{Quantidade de Produtos Bons}}{\text{Quantidade Total Produzida}} \times 100$$

> **Exemplo:** das 630 peças produzidas, 20 foram descartadas por defeito → Qualidade = (610/630) × 100 = **96,8%**

Amplamente utilizado em programas como Six Sigma e ISO 9001.

##### 3.1.1.4 Cálculo final e desenvolvimento no Power BI

Com os três índices calculados, o OEE é obtido pela multiplicação dos três componentes:

$$\text{OEE} = 0{,}875 \times 0{,}90 \times 0{,}968 = 0{,}7623 \rightarrow \textbf{OEE = 76,2\%}$$

**Referências de benchmark:**

| Faixa de OEE | Classificação |
|---|---|
| Acima de 85% | Excelente |
| Entre 60% e 85% | Espaço significativo para melhoria |
| Abaixo de 60% | Perdas graves — ação imediata necessária |

No Power BI, cada indicador será desenvolvido individualmente por meio de medidas DAX, conectadas a uma base de dados com registros de produção, paradas e qualidade. Os resultados serão apresentados em dashboard integrado com gráficos de barras, cards de indicadores e filtros por período e por equipamento.

---

## 4 CONSIDERAÇÕES FINAIS

O presente trabalho percorreu os principais conceitos relacionados aos indicadores de desempenho, desde sua fundamentação teórica até a aplicação prática no contexto industrial. Ficou evidenciado que indicadores bem construídos e acompanhados sistematicamente são instrumentos indispensáveis para a gestão eficaz de qualquer organização ou processo.

A adoção de plataformas de visualização de dados, como o Power BI, potencializa o uso dos indicadores ao tornar as informações mais acessíveis, dinâmicas e visualmente compreensíveis para todos os níveis da organização. O OEE demonstra como um indicador composto pode integrar múltiplas dimensões de desempenho — Disponibilidade, Desempenho e Qualidade — em uma única métrica de alto valor gerencial.

Espera-se que o conteúdo apresentado sirva como base sólida para o desenvolvimento das aulas práticas, capacitando os estudantes a compreender, construir e analisar indicadores de desempenho com propriedade teórica e habilidade técnica no uso das ferramentas de Business Intelligence.

---

## REFERÊNCIAS

KAPLAN, Robert S.; NORTON, David P. **A estratégia em ação: Balanced Scorecard.** Rio de Janeiro: Campus, 1996.

KAPLAN, Robert S.; NORTON, David P. **Mapas estratégicos – Balanced Scorecard:** convertendo ativos intangíveis em resultados tangíveis. Rio de Janeiro: Elsevier, 2004.

NEELY, Andy. **Business performance measurement:** theory and practice. Cambridge: Cambridge University Press, 2007.

OHNO, Taiichi. **O Sistema Toyota de Produção:** além da produção em larga escala. Porto Alegre: Bookman, 1997.
