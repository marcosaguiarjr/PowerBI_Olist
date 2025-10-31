## Power BI - Projeto Olist: Transformação e Análise de Dados

### 📋 Visão Geral

Este projeto de Power BI foi desenvolvido para atender a uma demanda da Olist, focando na importação, transformação e análise de dados provenientes de múltiplas fontes e formatos, incluindo arquivos `.xlsx`, `.csv`, `.xml` e `.json`. O objetivo principal foi construir um modelo de dados robusto e visualizações intuitivas, demonstrando a capacidade do Power BI em integrar e harmonizar informações heterogêneas para insights de negócios.

### 🔄 Transformação de Dados no Power Query

As seguintes operações de transformação foram realizadas extensivamente no Power Query para garantir a qualidade e a estrutura dos dados:

1.  **Remoção de Linhas Superiores Específicas**: Identificação e exclusão de linhas iniciais que continham metadados ou cabeçalhos desnecessários.
2.  **Promoção de Primeira Linha como Cabeçalho**: Definição da primeira linha de dados válida como os nomes das colunas para facilitar a manipulação.
3.  **Extração de Texto após Delimitadores**: Utilização de funções de extração para isolar partes específicas de strings, como IDs ou categorias, após um determinado caractere ou padrão.
4.  **Mesclagem de Consultas para Correlação de Dados**: Combinação de diferentes tabelas (consultas) com base em chaves comuns para enriquecer os conjuntos de dados e criar relações.
5.  **Substituição de Valores para Manipulação Direta**: Alteração de valores específicos em uma coluna para padronização ou correção de inconsistências.
6.  **Manipulação de Etapas Aplicadas para Restauração de Registros**: Ajuste e revisão do histórico de etapas aplicadas para reverter ou modificar transformações, garantindo a integridade dos dados originais.
7.  **Coluna de Exemplos para Substituição Inteligente baseada em Exemplos**: Criação rápida de novas colunas ou transformação de existentes fornecendo exemplos de resultados desejados.
8.  **Tradução e Renomeação de Colunas com Remoção de Duplicatas**: Padronização dos nomes das colunas, incluindo tradução para o português e eliminação de registros duplicados para garantir a unicidade dos dados.
9.  **Coluna Personalizada como Recurso Adicional**: Inserção de colunas com lógica de cálculo específica usando a linguagem M para derivar novas informações.

### 🗂️ Processamento de Formatos Diversos

O projeto envolveu o tratamento de diferentes estruturas de dados, com atenção especial para:

-   **Consulta de Dados JSON e Conversão em Tabelas**: Importação de arquivos JSON, expansão de registros e listas aninhadas, e conversão eficiente em formatos de tabela relacionais.
-   **Transposição de Dados (linhas para colunas e vice-versa)**: Reorganização da estrutura dos dados, transformando linhas em colunas e vice-versa, conforme a necessidade de análise ou modelagem.
-   **Substituição de Caracteres Especiais (underlines por espaços)**: Limpeza de texto, substituindo caracteres não alfanuméricos como underscores por espaços para melhorar a legibilidade.
-   **Formatação de Texto (primeira letra maiúscula)**: Padronização de strings para exibição, garantindo que a primeira letra de cada palavra seja maiúscula.

### 📂 Gerenciamento de Caminhos e Parâmetros

Para garantir a portabilidade e flexibilidade do projeto, foram implementadas as seguintes práticas:

-   **Desafios de Compartilhamento com Caminhos Específicos**: Reconhecimento de que caminhos de arquivo hardcoded dificultam o compartilhamento e a execução em diferentes ambientes.
-   **Recurso "Gerenciar Parâmetros" para Diretórios**: Utilização de parâmetros no Power Query para definir dinamicamente os caminhos das fontes de dados, permitindo fácil atualização e adaptação.
-   **Concatenação de Strings em Linguagem M**: Construção de caminhos completos e dinâmicos através da concatenação de strings na linguagem M, combinando parâmetros e nomes de arquivos.
-   **Otimização de Referências de Caminho**: Estruturação dos parâmetros e variáveis M para otimizar a forma como as fontes de dados são referenciadas e acessadas.

### 🎯 Tipagem e Qualidade de Dados

A garantia da tipagem correta e da qualidade dos dados foi um pilar fundamental:

-   **Problemas de Tipagem Automática**: Enfrentamento de desafios com a detecção automática de tipos do Power Query, que por vezes interpretava incorretamente as colunas.
-   **Reversão de Etapas para Resolução de Erros**: Utilização da capacidade de desfazer etapas para corrigir erros de tipagem ou outras transformações problemáticas.
-   **Definição Manual de Tipo com Localidade Específica**: Atribuição explícita de tipos de dados (texto, número, data, etc.) com a definição da localidade (ex: `pt-BR`) para garantir a correta interpretação de formatos numéricos e de data.
-   **Aplicação de Alterações de Tipo em Múltiplas Colunas**: Seleção e aplicação simultânea de tipos de dados para várias colunas, otimizando o processo.
-   **Desativação de Detecção Automática de Tipo**: Desabilitação da detecção automática para ter controle total sobre a tipagem e evitar surpresas indesejadas.

### 🛠️ Otimização e Boas Práticas

Para construir um projeto eficiente e sustentável, foram seguidas as seguintes boas práticas:

-   **Renomeação de Colunas para Consistência**: Padronização dos nomes das colunas para melhorar a legibilidade e a consistência em todo o modelo de dados.
-   **Seleção de Colunas Relevantes**: Remoção de colunas desnecessárias para reduzir o tamanho do modelo e otimizar o desempenho.
-   **Editor Avançado e Linguagem M (estrutura `let`/`in`)**: Utilização do Editor Avançado para escrever e otimizar o código M, empregando a estrutura `let`/`in` para organizar as etapas de transformação.
-   **Duplicação vs. Referenciação de Consultas**: Entendimento da diferença entre duplicar uma consulta (cria uma cópia independente) e referenciar (cria uma dependência), aplicando a estratégia correta para cada cenário.
-   **Eliminação de Etapas Repetidas**: Identificação e remoção de etapas redundantes no Power Query para simplificar o código e melhorar a performance.
-   **Unificação de Etapas Similares**: Consolidação de transformações semelhantes em uma única etapa, quando possível, para maior eficiência.
-   **Correção de Referências Cíclicas**: Resolução de dependências circulares entre as consultas para evitar erros e garantir o carregamento correto dos dados.
-   **Renomeação e Documentação de Etapas**: Atribuição de nomes descritivos a cada etapa no Power Query e adição de comentários para facilitar a manutenção e o entendimento futuro.

### 💡 Aprendizados Principais

Este projeto proporcionou um aprofundamento significativo nas capacidades do Power BI para tratamento de dados complexos. Desde a ingestão de múltiplos formatos e a manipulação detalhada no Power Query com a linguagem M, até a otimização de caminhos e a garantia da qualidade dos dados, a experiência reforçou a importância de um processo de ETL bem estruturado. A capacidade de lidar com dados heterogêneos, a flexibilidade dos parâmetros e a aplicação de boas práticas de otimização são essenciais para criar soluções de BI robustas, escaláveis e de fácil manutenção, fornecendo insights valiosos para a tomada de decisão.

<img width="1287" height="728" alt="image" src="https://github.com/user-attachments/assets/481758eb-4e6f-4804-8526-0448a6269f52" />

