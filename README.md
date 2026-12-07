# O Papel dos Bancos de Dados SQL e NoSQL na Engenharia de Dados

Desafio de projeto do bootcamp **Database Experience** (DIO): compreender o papel dos Bancos de Dados Relacionais (SQL) e Não Relacionais (NoSQL) no contexto de um Engenheiro de Dados, anotando os conceitos, definições e insights relevantes neste repositório.

## 1. Contexto geral: o uso de banco de dados na atualidade

- Dados são o principal ativo das empresas: toda decisão, produto e serviço digital depende de dados armazenados, processados e consultados.
- O volume, a variedade e a velocidade dos dados crescem sem parar (Big Data): redes sociais, e-commerce, sensores, aplicativos e sistemas transacionais geram dados o tempo todo.
- Não existe um único tipo de banco de dados que sirva para todos os casos: a escolha depende do formato dos dados, do volume, da velocidade de leitura e escrita, da necessidade de consistência e do tipo de consulta.
- O trabalho com dados envolve um ciclo: coleta, armazenamento, processamento (ETL), análise e disponibilização para consumo (relatórios, dashboards, modelos de machine learning).

## 2. O que é SQL e o que é NoSQL

### SQL (Bancos de Dados Relacionais)

- Dados organizados em tabelas, com linhas (registros) e colunas (atributos), relacionadas por chaves primárias e estrangeiras.
- Esquema rígido e pré-definido: a estrutura precisa ser conhecida antes da inserção dos dados.
- Linguagem padrão: SQL (DDL, DML, DQL, DCL).
- Garantem as propriedades ACID (Atomicidade, Consistência, Isolamento e Durabilidade) e a integridade referencial.
- Exemplos: MySQL, PostgreSQL, Oracle, SQL Server.

### NoSQL (Bancos de Dados Não Relacionais)

- "NoSQL" significa "não apenas SQL" (Not Only SQL): um conjunto de tecnologias para dados não estruturados ou semiestruturados, sem o modelo de tabelas fixo do relacional.
- Esquema flexível: cada registro pode ter uma estrutura diferente; novos campos podem ser adicionados sem alterar toda a base.
- Escalabilidade horizontal: cresce adicionando mais máquinas ao cluster, o que facilita lidar com grandes volumes de dados.
- Em geral priorizam disponibilidade e particionamento, seguindo o teorema CAP (Consistência, Disponibilidade e Tolerância a partições: só é possível garantir duas das três ao mesmo tempo).
- Exemplos: MongoDB, Cassandra, Redis, Neo4j, DynamoDB.

## 3. O NoSQL não foi criado para substituir o SQL

- SQL e NoSQL são complementares, não concorrentes: cada um resolve bem um tipo de problema.
- O SQL continua sendo a melhor escolha quando os dados são estruturados, as relações entre eles são claras e a consistência é crítica (ex.: sistemas financeiros, cadastros, pedidos).
- O NoSQL é a melhor escolha quando os dados são variados, mudam com frequência, o volume é muito grande e a flexibilidade e a escala horizontal são mais importantes que a consistência imediata (ex.: catálogos, logs, redes sociais, IoT).
- Na prática, as arquiteturas modernas usam os dois juntos: o relacional para as transações e o NoSQL para os casos em que ele é mais adequado.

## 4. Tipos de bancos de dados NoSQL

| Tipo | Como armazena | Exemplos | Indicado para |
| --- | --- | --- | --- |
| Orientado a documentos | Documentos (JSON/BSON) em coleções | MongoDB, CouchDB | Catálogos, perfis, conteúdos |
| Chave-valor | Pares chave-valor | Redis, DynamoDB | Cache, sessões, configurações |
| Orientado a grafos | Nós e arestas (relacionamentos) | Neo4j | Redes sociais, recomendações, fraudes |
| Orientado a colunas (família de colunas) | Colunas agrupadas em famílias | Cassandra, HBase | Grandes volumes, escrita intensiva, séries temporais |

## 5. Como se consulta um dado armazenado no NoSQL?

- Cada tipo de NoSQL tem sua própria linguagem ou API de consulta — não existe uma linguagem única como o SQL.
- MongoDB: usa métodos como `db.colecao.find({})` para consultar documentos e `db.colecao.insertOne()` / `insertMany()` para criar documentos; não usa SQL e não suporta chave estrangeira.
- Redis: comandos próprios para manipular chaves (GET, SET) e estruturas como listas, conjuntos e hashes.
- Neo4j: usa a linguagem Cypher para consultar grafos.
- Cassandra: usa a linguagem CQL (Cassandra Query Language).
- Insight: conhecer um SGBD de cada tipo é suficiente para iniciar — a partir daí, o aprendizado de outros SGBDs do mesmo tipo é muito mais rápido, porque os conceitos se repetem.

## 6. A flexibilidade do NoSQL frente ao SQL

- No SQL, mudar a estrutura de uma tabela exige alterar o esquema (e, muitas vezes, migrar os dados existentes).
- No NoSQL orientado a documentos, cada documento pode ter campos diferentes: é possível evoluir o modelo aos poucos, sem migração.
- Essa flexibilidade acelera o desenvolvimento e facilita trabalhar com dados heterogêneos e em evolução.
- O preço da flexibilidade é a responsabilidade: sem as restrições do esquema, a aplicação precisa garantir a qualidade e a consistência dos dados.

## 7. Escalabilidade: vertical x horizontal

- **Escalabilidade vertical**: adicionar mais recursos (CPU, memória, disco) na mesma máquina. É o modelo típico dos bancos relacionais.
- **Escalabilidade horizontal**: adicionar mais máquinas ao sistema, distribuindo os dados entre elas. É o modelo típico dos bancos NoSQL e o que permite lidar com Big Data.
- A escalabilidade horizontal é um dos principais motivos para a adoção do NoSQL em sistemas de grande volume.

## 8. ETL: desafios na hora de realizar a extração, transformação e carga

- **ETL** (Extract, Transform, Load) é o processo de extrair dados das fontes, transformá-los e carregá-los no destino (data warehouse, data lake).
- Maiores desafios: fontes com formatos e qualidades diferentes; dados duplicados, incompletos ou inconsistentes; grandes volumes; necessidade de transformar os dados sem perder o significado; e manter o processo confiável e monitorado.
- O tipo de banco de dados influencia a complexidade: bancos com esquemas rígidos exigem mais trabalho de modelagem e validação; bancos flexíveis aceitam os dados mais rápido, mas transferem parte do trabalho de qualidade para a etapa de transformação.

## 9. Data Lake e Databricks

- **Data Lake**: repositório que armazena grandes volumes de dados em seu formato original (bruto), estruturados ou não, para uso posterior. É a "fonte" de dados da empresa.
- **Databricks**: plataforma de engenharia de dados e analytics (baseada em Apache Spark) que permite processar os dados do data lake em larga escala, com notebooks, pipelines e machine learning.
- Juntos, data lake e Databricks formam uma base comum para engenharia de dados, ciência de dados e analytics.

## 10. Engenheiro de Dados x Cientista de Dados

- **Engenheiro de Dados**: constrói e mantém a infraestrutura de dados — pipelines, ETL, data lakes, data warehouses e a qualidade dos dados. Garante que os dados certos cheguem às pessoas certas, no formato certo.
- **Cientista de Dados**: analisa os dados e constrói modelos (estatística, machine learning) para gerar previsões e insights.
- Os dois papéis se complementam: sem a engenharia, o cientista não tem dados confiáveis para trabalhar; sem a ciência, os dados não viram decisão.
- A demanda por dados é gerada pelas áreas de negócio: são elas que definem quais dados serão coletados e quais perguntas precisam ser respondidas.

## 11. Dicas para quem quer ser Engenheiro de Dados

- Domine os fundamentos: SQL, modelagem de dados, bancos relacionais e NoSQL.
- Aprenda a programar (Python é o mais usado) e a trabalhar com pipelines e ETL.
- Conheça ferramentas de Big Data e nuvem (Spark, Databricks, data lakes).
- Desenvolva a base em estatística: é uma das maiores deficiências apontadas no mercado e um diferencial para quem trabalha com dados.
- Pratique com projetos reais e construa um portfólio — é o que mostra, na prática, o que você sabe fazer.

## Conclusão

SQL e NoSQL não são opostos: são ferramentas diferentes para problemas diferentes. O engenheiro de dados precisa conhecer os dois, entender quando cada um é adequado e saber combiná-los em arquiteturas que atendam às necessidades do negócio. O domínio dos fundamentos — modelagem, SQL, NoSQL, ETL e estatística — é o que sustenta uma carreira em dados.
