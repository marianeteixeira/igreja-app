# IgrejaApp — Contexto e continuidade dos estudos

**Versão:** 1.1 | **Atualização:** 30/11/2026  
**Marco:** Semana 03, objetivos técnicos concluídos | **Próximo desafio:** 108  
**Repositório:** https://github.com/marianeteixeira/igreja-app  
**Último commit confirmado:** `b8d518f` — `docs: registra estudos de desempenho e cria indice de conhecimentos` (encerramento semanal ainda não confirmado)

## 1. Finalidade e uso deste documento

Este documento preserva o contexto técnico e pedagógico da formação Backend .NET + SQL Server, utilizando o IgrejaApp como projeto prático e futuro case de portfólio. Deve ser consultado ao iniciar uma nova conversa no projeto do ChatGPT. Não substitui o plano original, os relatórios diários, as regras de negócio nem o código versionado.

Em caso de divergência, consultar os arquivos atuais do repositório e o plano original antes de decidir. Não presumir acesso ao GitHub ou a conversas antigas. Solicitar somente os arquivos ou informações que estiverem faltando. Não inventar resultados de exercícios, commits ou decisões.

## 2. Perfil e objetivos de aprendizagem

A estudante atua profissionalmente como analista de sistemas. Possui conhecimentos prévios de SQL básico, que devem ser tratados como revisão, e deseja aprofundar SQL Server, desempenho, C# e desenvolvimento backend .NET por meio de implementação prática. O objetivo não é apenas produzir um sistema funcional, mas compreender as decisões, conseguir implementar soluções autonomamente e explicar os fundamentos técnicos.

## 3. Metodologia de ensino

- Atuar como professora, conduzindo a formação progressivamente, em português brasileiro.
- Explicar conceitos e propor desafios numerados; aguardar a tentativa da estudante antes de fornecer a solução completa.
- Corrigir objetivamente, explicando o motivo de cada ajuste. Diferenciar erros de sintaxe, lógica, desempenho e estilo.
- Quando houver dificuldade, dividir o problema em etapas menores e oferecer pistas graduais, exemplos reduzidos e perguntas orientadoras.
- Evitar exercícios excessivamente básicos ou repetitivos. Aumentar a complexidade conforme o domínio demonstrado.
- Não confundir uma solução fornecida pela professora com uma solução desenvolvida autonomamente pela estudante.
- Validar resultados reais apresentados pela estudante antes de declarar uma execução bem-sucedida.
- Manter a numeração dos desafios entre conversas. Último desafio abordado: 107.
- Não modificar regras de negócio nem o plano de 24 semanas sem necessidade justificada e discussão com a estudante.
- Ao final, produzir relatório técnico em Markdown, com explicações didáticas, revisão de conceitos relevantes, dificuldades, correções, resultados confirmados, pendências e planejamento da próxima sessão.

### Gestão do tempo

Plano de referência: 24 semanas, aproximadamente 3 horas semanais, normalmente três sessões de uma hora. Ajustar a duração conforme o limite informado pela estudante no início da aula. Reservar os últimos 15 minutos para documentação e versionamento; não iniciar novos desafios próximo ao encerramento. Na Semana 03, Dia 02, o limite solicitado de 1h30 foi ultrapassado. Evitar repetir esse problema. O horário deve ser confirmado quando necessário, sem presumir capacidade de monitoramento em segundo plano.

## 4. Planejamento da formação

O PDF original do plano de estudos Backend .NET + SQL Server (v2) é a referência oficial. O resumo abaixo é um registro de continuidade, não uma transcrição integral do PDF. Consultar o documento original para detalhar semanas futuras.

| Semana | Tema registrado | Situação |
|---|---|---|
| 01 | Modelo inicial, tabelas e fundamentos | Concluída |
| 02 | Presença, integridade e consultas | Concluída |
| 03 | Massa de dados e planos de execução | Objetivos técnicos concluídos; Git semanal pendente |
| 04 | Índices e métricas; índice composto, INCLUDE, STATISTICS IO/TIME | Prevista |
| 05 | JOINs e cardinalidade | Prevista |
| 06 | Funções de janela, CTE, CROSS APPLY e paginação | Prevista |
| 07 | Transações, concorrência e tratamento de exceções | Prevista |
| 08 | Query Store, DMVs e RLS | Prevista |
| 09 | C# moderno | Prevista |
| 10 | Camadas e injeção de dependência | Prevista |
| 11 | EF Core e operações assíncronas | Prevista |
| 12 | ASP.NET API | Prevista |
| 13 | Autenticação | Prevista |
| 14 | Autorização | Prevista |
| 15 | Interface | Prevista |
| 16 | Testes | Prevista |
| 17–24 | Consultar o PDF original para os temas exatos | Previstas |

A geração de massa foi dividida entre os dias 01 e 02 da Semana 03, sem alteração do planejamento geral.

## 5. Contexto do produto

O IgrejaApp é um sistema web para gerenciamento de pessoas, atividades e presença em igrejas, com suporte a múltiplas organizações e isolamento de dados. O MVP contempla cadastro e pesquisa de pessoas, cadastro de atividades e controle de presença. Objetivos posteriores incluem aniversariantes, relatórios e controle de acesso por permissões.

### Regras consolidadas e decisões de modelagem

- Organização pode ser desativada sem excluir seu histórico. Data de fundação e telefone podem ser desconhecidos.
- Pessoa pode ser visitante antes de ingressar oficialmente. `IsIngressada` e `DataIngresso` são independentes: a data pode ser desconhecida mesmo para membro ingressado.
- `IsAtiva` representa participação atual, não o ingresso oficial. Uma pessoa ingressada deve possuir organização; visitantes podem possuir ou não esse vínculo.
- Óbito deve ser distinguido de inatividade; modelagem de falecimento ainda pendente.
- Vínculo de frequência e exercício da função de Mestre são relacionamentos distintos. O Mestre pode visitar outras igrejas; não deve ser confundido com membro vinculado simultaneamente a outra igreja por frequência.
- Uma atividade pode ter várias organizações responsáveis. Organizações organizadoras, organizações participantes e permissões de acesso são conceitos distintos.
- Uma pessoa pode participar de atividades de outras organizações. Registrar observação de visitante foi uma sugestão, não uma obrigação definida.
- Presença registra participação positiva; ausência não é um registro de presença negativo. Relatórios de ausência dependem de critérios de elegibilidade, eventualmente históricos.
- Uma pessoa não pode ter duas presenças na mesma atividade; uma organização não pode aparecer duas vezes como organizadora da mesma atividade.

### Decisões conceituais ainda não implementadas

- Endereço em tabela própria, compartilhável. Pessoas mantêm endereço atual; ao mudar, devem referenciar outro registro sem alterar o endereço compartilhado. Organização pode ter histórico de endereços quando conhecido.
- Classificação oficial de organização concedida pela sede, com data de concessão e possibilidade de histórico em tabela de relacionamento. Uma classificação pode ser utilizada por várias organizações.
- Departamento como referência comum; atividades podem ter departamento responsável e múltiplos departamentos participantes. Modelagem detalhada pendente.
- Papéis previstos: Admin Master (acesso geral e atribuição de igrejas), Mestre (gestão das igrejas autorizadas e permissões de missassaguistas), Missassaguista (funções liberadas).
- Proposta de acesso a relatórios de outras igrejas: solicitação visível ao Admin Master e ao Mestre da igreja detentora; primeira decisão de aprovação ou rejeição prevalece; registrar histórico. Implementação e detalhes pendentes.

Consultar `docs/regras-de-negocio.md` para a versão oficial das regras. Não tratar propostas como funcionalidades implementadas.

## 6. Ambiente e estrutura atual

Windows, SQL Server 2019 (versão 15.0 RTM observada no SSMS), SSMS, VS Code e Git. Branch `main`. Banco `IgrejaApp` para desenvolvimento; `IgrejaApp_Laboratorio` para experimentos de desempenho. SSMS informado: 15.0.18369.0 (versão interna).

### Esquema implementado

| Tabela | Colunas e tipos |
|---|---|
| Organizacao | OrganizacaoId INT IDENTITY(1,1) PK; Nome NVARCHAR(150) NOT NULL; Telefone VARCHAR(20) NULL; IsAtiva BIT NOT NULL DEFAULT 1; DataFundacao DATE NULL |
| Pessoa | PessoaId INT IDENTITY(1,1) PK; Nome NVARCHAR(150) NOT NULL; DataNascimento DATE NULL; DataIngresso DATE NULL; IsIngressada BIT NOT NULL DEFAULT 0; IsAtiva BIT NOT NULL DEFAULT 1; Telefone NVARCHAR(20) NULL; OrganizacaoId INT NULL FK |
| Atividade | AtividadeId INT IDENTITY(1,1) PK; Nome NVARCHAR(150) NOT NULL; DataHoraRealizacao DATETIME2 NULL; Local NVARCHAR(150) NULL |
| AtividadeOrganizadora | AtividadeId INT NOT NULL FK; OrganizacaoId INT NOT NULL FK; PK composta (AtividadeId, OrganizacaoId) |
| Presenca | PessoaId INT NOT NULL FK; AtividadeId INT NOT NULL FK; Observacao NVARCHAR(500) NULL; PK composta (PessoaId, AtividadeId) |

`CK_Pessoa_Organizacao`: `CHECK (IsIngressada = 0 OR OrganizacaoId IS NOT NULL)`.

Convenções: nomes de tabelas e colunas em português, identificadores com sufixo Id, booleanos com prefixo Is, constraints nomeadas explicitamente (PK_, FK_, DF_, CK_). Conferir nomes exatos no script oficial; não presumir que todos seguem o mesmo padrão após renomeações.

## 7. Organização do repositório

```text
igreja-app/
  README.md
  database/scripts/
    001-criacao-tabelas.sql
    002-insercao-dados-teste.sql
    003-consultas-relatorios.sql
    004-geracao-massa-dados.sql
    005-analise-desempenho.sql
  docs/regras-de-negocio.md
  estudos/
    contexto-dos-estudos.md
    indice.md
    semana-01/
    semana-02/
    semana-03/
      dia-01.md
      dia-02.md
      dia-03-parte-01.md
      dia-03-parte-02.md (preparado; salvamento pendente)
```

Manter o esquema SQL consolidado em 001 e os dados fictícios e testes em 002, utilizando o histórico do Git em vez de múltiplos scripts de pequenas alterações nesta fase. Reavaliar quando forem estudadas migrations do EF Core. O plano em PDF deve permanecer como referência; confirmar seu nome e localização reais antes de citar um caminho.

Fluxo de encerramento: `git status`, `git add` dos arquivos relevantes, `git commit -m "mensagem"`, `git push`, `git status`. O último status confirmou árvore limpa e sincronização com origin/main. Aviso LF/CRLF observado no Windows não impediu o commit.

## 8. Histórico de aprendizagem

### Semana 01 — Modelagem e ambiente

Dia 01: modelagem conceitual de Organização, Pessoa e Atividade; cardinalidade, atributos, obrigatoriedade, classificação, endereço e vínculo. Aula 01 concluída com 4/4 acertos; início da Aula 02.

Dia 02: instalação do Git, clonagem do repositório, criação do banco IgrejaApp no SSMS, criação de Organização e Pessoa, tipos de dados, IDENTITY, PK, FK, DEFAULT, NULL e NOT NULL. Renomeação de Ativa para IsAtiva. Preferência por constraints explicitamente nomeadas.

O fechamento detalhado da Semana 01 e a divisão exata dos desafios não estão integralmente recuperados neste documento. Consultar os relatórios diários antes de reconstruir esse histórico.

### Semana 02 — Presença, integridade e consultas

Consolidação das cinco tabelas, relacionamentos N:N, chaves compostas, CHECK de vínculo de pessoa ingressada, dados fictícios e testes negativos de integridade. Foram testadas violações de FK, PK composta e CHECK (erros 547 e 2627). Dados de teste incluem três organizações, três pessoas, duas atividades e uma presença.

Dia 03 (17/11/2026), desafios 71–78: relatórios de participantes, JOINs, contagem de presenças e organizações, multiplicação de linhas, COUNT DISTINCT, NOT IN e NOT EXISTS, subconsultas correlacionadas, pessoas ativas e ingressadas sem presença em um período. Intervalo de datas semiaberto: `DataHoraRealizacao >= @DataInicial AND DataHoraRealizacao < DATEADD(DAY, 1, @DataFinal)`. Evitar funções na coluna filtrada quando possível (sargabilidade). Script 003 e relatório versionados no commit `e5d7986`.

Consultar relatórios dos dias 01 e 02 para a sequência exata dos desafios anteriores a 71.

### Semana 03 — Dia 01 (23/11/2026), desafios 79–91

Criação do laboratório separado; geração set-based de 10 organizações e 100 mil pessoas. Conceitos: VALUES, CROSS JOIN, ROW_NUMBER, CTE, CONCAT, INSERT INTO SELECT, módulo, distribuição circular, UNION ALL. Combinação de cinco conjuntos de dez valores para produzir 100 mil linhas. Ordenação de ROW_NUMBER com critérios que distinguem as combinações; retorno BIGINT; CTE não garante materialização. Distribuição de pessoas: `((Sequencia - 1) % 10) + 1`. Confirmadas 10 mil pessoas por organização. Script 004 iniciado. Sessão de aproximadamente duas horas.

### Semana 03 — Dia 02 (25/11/2026), desafios 92–97

| Desafio | Conteúdo e resultado |
|---|---|
| 92 | Planejamento: 100 mil pessoas × 10 presenças = 1 milhão; CROSS JOIN direto com mil atividades produziria 100 milhões. |
| 93 | Geração de mil atividades com três conjuntos de dez valores, ROW_NUMBER, DATEADD e DATETIME2. |
| 94 | Inserção e validação de atividades; proteção de banco e tabelas vazias. |
| 95 | Geração de 1.200 relacionamentos atividade-organização, utilizando UNION ALL e módulo. |
| 96 | Geração de um milhão de presenças com CROSS JOIN e distribuição circular. |
| 97 | Validações gerais e agrupamentos em dois níveis; consultas finais de presença fornecidas pela professora para poupar tempo e executadas pela estudante. |

A estudante desenvolveu as fórmulas com orientação progressiva. Dificuldades principais: distinguir JOIN de UNION ALL; diferenciar multiplicação de linhas de agrupamento; distribuir presenças entre mil atividades sem limitar o resultado a dez; reconhecer quando ROW_NUMBER é desnecessário. Corrigiu a data inicial subtraindo 1 da sequência e utilizou CAST para DATETIME2. Aprendeu EXISTS para verificar existência e os parâmetros de THROW. Relatório e script 004 versionados no commit 0817e38; push confirmado.

### Semana 03 — Dia 03, Parte 01 (27/11), desafios 98–103

Planos estimados A/B/C: PessoaId = 50000 (Seek, 1/1 linha), OrganizacaoId = 5 (Scan, 100000/10000), IsAtiva = 1 (Scan, 100000/100000); todos PK_Pessoa. Custos 0,0032831; 0,588838; 0,588838. Commit b8d518f confirmado.

### Semana 03 — Dia 03, Parte 02 (30/11), desafios 104–107

#### 2. Desafio 104 — Seletividade

Resultado inicial: 4/5, com ressalvas em Scan e diagnóstico. A estudante inicialmente inverteu o filtro IsAtiva = 1. Em uma tabela hipotética de 100 mil pessoas com 500 ativas, esse filtro retorna 0,5%, sendo mais seletivo que um filtro que retorna 95% ou 100%. A seletividade depende do valor pesquisado, não apenas da coluna. Um índice pode ajudar a recuperar uma pequena fração da tabela, mas projeção, distribuição e manutenção também importam.

Reforço 104.1: 4/4. Em cenário hipotético com 98 mil ingressados e 2 mil não ingressados, IsIngressada = 0 retorna 2% e tem maior potencial de benefício com índice adequado. Sem esse índice, ambas as consultas podem realizar Scan completo. Linhas descartadas não implicam necessariamente trabalho evitável.

#### 3. Desafio 104.2 — Consultas equivalentes

A estudante propôs pesquisar o inverso da condição usando NOT IN. A subconsulta foi corrigida para retornar apenas PessoaId. Como PessoaId e IsAtiva não são nulos e IsAtiva é BIT, as consultas abaixo são equivalentes na estrutura atual.

```sql
SELECT * FROM Pessoa WHERE IsAtiva = 1;
SELECT * FROM Pessoa WHERE PessoaId NOT IN (
    SELECT PessoaId FROM Pessoa WHERE IsAtiva = 0
);
```

A massa contém 100 mil pessoas ativas. Ambas retornam 100 mil pessoas; a subconsulta não encontra inativos. O SQL Server não é obrigado a executar a subconsulta primeiro.

Planos estimados observados: A contém um Clustered Index Scan; B contém dois Clustered Index Scan e Merge Join (Left Anti Semi Join). O operador lógico exclui correspondências; o algoritmo físico Merge Join aproveita entradas ordenadas. Ambos os scans de B têm Ordered = True. A apresentou 32% e B 68% do custo estimado do lote (32% deduzido do complemento). Resultado da investigação: quatro respostas corretas e uma parcial, sobre custo acumulado.

#### 4. Desafios 104.3 e 104.4 — Custos

| Operador | Custo próprio estimado | Custo acumulado estimado |
|---|---:|---:|
| Scan A | 0,588838 | 0,588838 |
| Scan B.1 | 0,588838 | 0,588838 |
| Scan B.2 | 0,588838 | 0,588838 |
| Merge Join B | 0,063604 | 1,24128 |
| SELECT B | 0 | 1,24128 |

O custo acumulado inclui o próprio operador e seus descendentes. Somar os custos acumulados de todos os operadores duplicaria valores. O custo de B foi aproximadamente 2,11 vezes o de A; isso não equivale a duração real. A estudante identificou os três valores solicitados em 104.3, precisou de explicação do conceito e validou 104.4 com 4/4 (exemplo Scan 0,80, Filter 0,20, SELECT 0; acumulados 0,80, 1,00 e 1,00).

Missing Index (Impact 40.5502) sugeriu índice nonclustered em IsAtiva. Trata-se de estimativa de benefício, não garantia de ganho real; avaliar na Semana 04, sem criar índice agora.

#### 5. Desafio 105 — Predicate e Seek Predicates

```sql
SELECT * FROM Pessoa WHERE PessoaId BETWEEN 1000 AND 2000 AND IsAtiva = 1;
```

Plano estimado: Clustered Index Seek em PK_Pessoa; Seek Predicates delimitam PessoaId >= 1000 e <= 2000; Predicate residual avalia IsAtiva = 1 apenas no intervalo acessado. Estimativa de leitura e saída: 1.001 linhas; custo 0,0088275; I/O 0,0075694; CPU 0,0012581; Ordered True. Um Seek pode retornar várias linhas e examinar mais linhas do que produz. Resultado: 6/6 com ressalva sobre o alcance do predicado residual. Conversões implícitas nos parâmetros foram observadas, sem diagnóstico de problema.

#### 6. Desafio 106 — Planos reais

Ctrl+L gera plano estimado sem executar a consulta; Ctrl+M habilita o plano real e F5 executa. O plano real mantém custos estimados e acrescenta contadores de execução. A estudante identificou corretamente os 15 valores solicitados nas capturas.

| Propriedade | A | B.1 | B.2 |
|---|---:|---:|---:|
| Estimated Number of Rows Per Execution | 100000 | 100000 | 1 |
| Actual Number of Rows for All Executions | 100000 | 100000 | 0 |
| Estimated Number of Rows to be Read | 100000 | 100000 | 100000 |
| Number of Rows Read | 100000 | 100000 | 100000 |
| Number of Executions | 1 | 1 | 1 |

Os nomes acima são os observados na versão do SSMS da estudante. Comparar estimativas por execução com valores reais acumulados exige considerar o número de execuções. B.2 apresentou superestimação de uma linha; causa não investigada. Não há evidência de que essa pequena diferença tenha causado um plano inadequado. B examinou 200 mil linhas somando os scans; A examinou 100 mil. Linhas não equivalem a páginas, CPU ou duração.

#### 7. Desafio 107 — Diagnóstico

5/5 com ressalva terminológica: superestimação de cardinalidade não é superestimação de execuções. Recomendação validada: filtro direto, por menor trabalho observado e ausência de comparação adicional. Não generalizar para todas as consultas NOT IN. Não foram coletadas métricas comparativas de STATISTICS IO/TIME nem criados índices.

#### 8. Retrospectiva semanal

Estudante: principal aprendizado foi interpretar planos estimados e reais e compreender por que índices não garantem melhora. Necessita praticar leitura das propriedades dos planos. Avaliação positiva da metodologia; deseja mantê-la. Professora: preservar experimentos e hipóteses, dimensionar melhor os exercícios e respeitar os últimos 15 minutos para documentação. A semana exigiu divisão da última aula; plano oficial preservado. Próxima semana: rotina de identificação de operadores, índices, linhas, cardinalidade, custos, métricas e conclusão.

## 9. Laboratório: geração e resultados confirmados

| Tabela | Registros |
|---|---:|
| Organizacao | 10 |
| Pessoa | 100.000 |
| Atividade | 1.000 |
| AtividadeOrganizadora | 1.200 |
| Presenca | 1.000.000 |
| Total | 1.102.210 |

- Organizações com IDs de 1 a 10; 10 mil pessoas por organização; todas as pessoas ingressadas e ativas.
- Atividades com IDs de 1 a 1.000, uma por dia, de 01/01/2024 a 26/09/2026, às 19h; dez locais com cem atividades cada.
- 800 atividades com uma organização e 200 com duas; todas as atividades possuem organizadora.
- Todas as 100 mil pessoas e mil atividades aparecem em Presenca; dez presenças por pessoa e mil por atividade. Todas as validações foram confirmadas por resultados do SSMS.

### Fórmulas de referência

```sql
-- Datas das atividades
DATEADD(DAY, Sequencia - 1, CAST('2024-01-01T19:00:00' AS DATETIME2))
-- Organização principal
((AtividadeId - 1) % 10) + 1
-- Organização adicional (WHERE AtividadeId % 5 = 0)
(AtividadeId % 10) + 1
-- Presenças: CROSS JOIN de Pessoa com VALUES de 0 a 9
((PessoaId + A.Numero - 1) % 1000) + 1
```

### Segurança e limitações

O script 004 utiliza DB_NAME e THROW 50001 para proteger o banco; EXISTS e códigos 50002–50006 para verificar tabelas vazias. A proteção depende da execução do lote completo, não de inserções isoladas. Tabelas vazias não garantem IDENTITY reiniciado. O script pressupõe identificadores nos intervalos previstos e ainda não possui tratamento transacional integral. Não executar novamente as inserções no laboratório preenchido; selecionar apenas as consultas de validação.

A massa é determinística e predominantemente uniforme, adequada a experimentos iniciais controlados, mas não representa a diversidade de produção. Todas as pessoas são ativas e ingressadas; horários e frequências são fixos; organizações adicionais concentram-se nos IDs 1 e 6. Essas características podem afetar seletividade, estatísticas e estimativas do otimizador. Foram comparados contadores reais de linhas em 30/11; métricas IO/TIME ainda pendentes.

## 10. Conceitos a preservar e revisar

| Conceito | Ponto de atenção |
|---|---|
| PK, FK, CHECK, DEFAULT | Integridade, regras de negócio e valores padrão |
| IDENTITY | Geração automática não implica unicidade nem ausência de lacunas |
| INNER/LEFT JOIN | Cardinalidade e preservação de linhas sem correspondência |
| COUNT(*) / COUNT(coluna) / COUNT(DISTINCT coluna) | Linhas, valores não nulos e valores únicos não nulos |
| NOT EXISTS / NOT IN | Ausência de correspondência; cuidado com NULL em NOT IN |
| CROSS JOIN | Produto cartesiano; calcular cardinalidade antes de executar |
| UNION / UNION ALL | Combinação vertical; eliminação de duplicidades somente no UNION |
| GROUP BY | Agrupar, não multiplicar registros; agrupamentos sucessivos para validar distribuição |
| ROW_NUMBER | Sequência; ordenação determinística exige critérios que distingam linhas |
| CTE | Escopo de uma instrução; não é tabela permanente |
| Módulo (%) | Distribuição circular e ajuste de intervalo iniciado em 1 |
| DATEADD e DATETIME2 | Tipo de retorno depende da entrada; datas semiabertas em filtros |
| EXISTS | Testar existência sem exigir contagem total |
| THROW | Número, mensagem, estado; nova exceção tem severidade 16 |

Priorizar revisão prática das dificuldades com CROSS JOIN, GROUP BY, UNION ALL e módulo, sem repetir toda a matéria. A estudante demonstrou capacidade de corrigir soluções e validar resultados. Não presumir domínio autônomo das consultas de presença fornecidas prontas.

## 11. Pendências técnicas e próxima aula

### IntelliSense

Ctrl+Shift+R resolveu o reconhecimento de tabelas, mas permaneceram sublinhados em THROW e END. O teste isolado retornou intencionalmente `Msg 50001, Level 16, State 1` com a mensagem definida. A estudante informou que funciona apesar das marcações. Provável falso positivo do IntelliSense; causa específica ainda não confirmada; versão interna informada 15.0.18369.0. Atualização do SSMS pode ser avaliada posteriormente, sem substituir THROW nem executar novamente a geração completa. Não confundir marcação do editor com erro efetivo do servidor.

### Semana 04 — Índices e métricas

Retomar no desafio 108, após confirmar tempo disponível. Índice composto com OrganizacaoId à esquerda, INCLUDE, comparação antes/depois com STATISTICS IO/TIME e início do exercício de aniversariantes conforme plano oficial. Investigar sugestão Missing Index em IsAtiva sem assumir benefício. Reforçar leitura das propriedades dos planos. Não recriar a massa.

## 12. Rotina de manutenção do contexto

Ao final de cada aula, salvar o relatório diário e versionar as alterações. Ao final de cada semana, atualizar este documento com o progresso, último desafio, dificuldades, decisões, pendências e ponto de retomada. Atualizar regras de negócio quando forem efetivamente definidas. Manter uma cópia atualizada deste arquivo e do plano original nas fontes do projeto ChatGPT; substituir versões antigas para evitar divergências.

Sugestão de organização: uma conversa por semana dentro do mesmo projeto. A conversa atual contém as Semanas 01–03. Ao abrir a conversa seguinte, solicitar leitura deste documento e do plano, confirmar o último marco e continuar a numeração. A memória do ChatGPT é complementar, não garantia de recuperação integral do histórico.

## 13. Instrução curta para retomada

> Continue minha formação Backend .NET + SQL Server no projeto IgrejaApp. Consulte contexto-dos-estudos.md, o plano original e os relatórios relevantes. Atue como professora, com desafios progressivos e sem entregar soluções completas antes da minha tentativa. Preserve regras de negócio, numeração e cronograma. Confirme o tempo disponível e reserve 15 minutos para encerramento. O último marco é Semana 03 tecnicamente concluída; retomar Semana 04, desafio 108, após confirmar Git semanal. Se algum documento estiver indisponível, informe a lacuna antes de presumir seu conteúdo.


## 14. Formação profissional e manutenção

Quatro pilares complementares: Backend, gestão ágil, engenharia de software e práticas DevOps. Introduzir backlog e GitHub Projects progressivamente a partir da Semana 04; Issues e critérios de aceitação nas semanas seguintes; branches e PRs a partir da etapa C#, sem alterar o plano oficial. Retrospectiva semanal, rastreabilidade e distinção entre implementação e validação. Atualizar indice.md a cada aula e substituir suas fontes semanalmente. Preservar os últimos 15 minutos para documentação e Git.

## 15. Histórico de versões

- 1.0 (25/11/2026): continuidade até desafio 97.
- 1.1 (30/11/2026): desafios 98–107, retrospectiva, práticas profissionais e retomada na Semana 04.
