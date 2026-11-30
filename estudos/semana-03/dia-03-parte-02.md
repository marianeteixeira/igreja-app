# Semana 03 — Dia 03 — Parte 02

**Data:** 30/11/2026 | **Desafios:** 104–107 | **Banco:** IgrejaApp_Laboratorio

## 1. Objetivos e revisão

Consolidar a interpretação de planos estimados e reais. Revisão: PK e UNIQUE possuem índices únicos de suporte; FK, CHECK e DEFAULT não criam índices automaticamente. O índice clusterizado PK_Pessoa contém os dados no nível folha. Seek e Scan são estratégias de acesso ao mesmo índice; nenhuma é universalmente superior. O SQL é declarativo: o otimizador escolhe operadores com base em estimativas, estatísticas e custos.

## 2. Desafio 104 — Seletividade

Resultado inicial: 4/5, com ressalvas em Scan e diagnóstico. A estudante inicialmente inverteu o filtro IsAtiva = 1. Em uma tabela hipotética de 100 mil pessoas com 500 ativas, esse filtro retorna 0,5%, sendo mais seletivo que um filtro que retorna 95% ou 100%. A seletividade depende do valor pesquisado, não apenas da coluna. Um índice pode ajudar a recuperar uma pequena fração da tabela, mas projeção, distribuição e manutenção também importam.

Reforço 104.1: 4/4. Em cenário hipotético com 98 mil ingressados e 2 mil não ingressados, IsIngressada = 0 retorna 2% e tem maior potencial de benefício com índice adequado. Sem esse índice, ambas as consultas podem realizar Scan completo. Linhas descartadas não implicam necessariamente trabalho evitável.

## 3. Desafio 104.2 — Consultas equivalentes

A estudante propôs pesquisar o inverso da condição usando NOT IN. A subconsulta foi corrigida para retornar apenas PessoaId. Como PessoaId e IsAtiva não são nulos e IsAtiva é BIT, as consultas abaixo são equivalentes na estrutura atual.

```sql
SELECT * FROM Pessoa WHERE IsAtiva = 1;
SELECT * FROM Pessoa WHERE PessoaId NOT IN (
    SELECT PessoaId FROM Pessoa WHERE IsAtiva = 0
);
```

A massa contém 100 mil pessoas ativas. Ambas retornam 100 mil pessoas; a subconsulta não encontra inativos. O SQL Server não é obrigado a executar a subconsulta primeiro.

Planos estimados observados: A contém um Clustered Index Scan; B contém dois Clustered Index Scan e Merge Join (Left Anti Semi Join). O operador lógico exclui correspondências; o algoritmo físico Merge Join aproveita entradas ordenadas. Ambos os scans de B têm Ordered = True. A apresentou 32% e B 68% do custo estimado do lote (32% deduzido do complemento). Resultado da investigação: quatro respostas corretas e uma parcial, sobre custo acumulado.

## 4. Desafios 104.3 e 104.4 — Custos

| Operador | Custo próprio estimado | Custo acumulado estimado |
|---|---:|---:|
| Scan A | 0,588838 | 0,588838 |
| Scan B.1 | 0,588838 | 0,588838 |
| Scan B.2 | 0,588838 | 0,588838 |
| Merge Join B | 0,063604 | 1,24128 |
| SELECT B | 0 | 1,24128 |

O custo acumulado inclui o próprio operador e seus descendentes. Somar os custos acumulados de todos os operadores duplicaria valores. O custo de B foi aproximadamente 2,11 vezes o de A; isso não equivale a duração real. A estudante identificou os três valores solicitados em 104.3, precisou de explicação do conceito e validou 104.4 com 4/4 (exemplo Scan 0,80, Filter 0,20, SELECT 0; acumulados 0,80, 1,00 e 1,00).

Missing Index (Impact 40.5502) sugeriu índice nonclustered em IsAtiva. Trata-se de estimativa de benefício, não garantia de ganho real; avaliar na Semana 04, sem criar índice agora.

## 5. Desafio 105 — Predicate e Seek Predicates

```sql
SELECT * FROM Pessoa WHERE PessoaId BETWEEN 1000 AND 2000 AND IsAtiva = 1;
```

Plano estimado: Clustered Index Seek em PK_Pessoa; Seek Predicates delimitam PessoaId >= 1000 e <= 2000; Predicate residual avalia IsAtiva = 1 apenas no intervalo acessado. Estimativa de leitura e saída: 1.001 linhas; custo 0,0088275; I/O 0,0075694; CPU 0,0012581; Ordered True. Um Seek pode retornar várias linhas e examinar mais linhas do que produz. Resultado: 6/6 com ressalva sobre o alcance do predicado residual. Conversões implícitas nos parâmetros foram observadas, sem diagnóstico de problema.

## 6. Desafio 106 — Planos reais

Ctrl+L gera plano estimado sem executar a consulta; Ctrl+M habilita o plano real e F5 executa. O plano real mantém custos estimados e acrescenta contadores de execução. A estudante identificou corretamente os 15 valores solicitados nas capturas.

| Propriedade | A | B.1 | B.2 |
|---|---:|---:|---:|
| Estimated Number of Rows Per Execution | 100000 | 100000 | 1 |
| Actual Number of Rows for All Executions | 100000 | 100000 | 0 |
| Estimated Number of Rows to be Read | 100000 | 100000 | 100000 |
| Number of Rows Read | 100000 | 100000 | 100000 |
| Number of Executions | 1 | 1 | 1 |

Os nomes acima são os observados na versão do SSMS da estudante. Comparar estimativas por execução com valores reais acumulados exige considerar o número de execuções. B.2 apresentou superestimação de uma linha; causa não investigada. Não há evidência de que essa pequena diferença tenha causado um plano inadequado. B examinou 200 mil linhas somando os scans; A examinou 100 mil. Linhas não equivalem a páginas, CPU ou duração.

## 7. Desafio 107 — Diagnóstico

5/5 com ressalva terminológica: superestimação de cardinalidade não é superestimação de execuções. Recomendação validada: filtro direto, por menor trabalho observado e ausência de comparação adicional. Não generalizar para todas as consultas NOT IN. Não foram coletadas métricas comparativas de STATISTICS IO/TIME nem criados índices.

## 8. Retrospectiva semanal

Estudante: principal aprendizado foi interpretar planos estimados e reais e compreender por que índices não garantem melhora. Necessita praticar leitura das propriedades dos planos. Avaliação positiva da metodologia; deseja mantê-la. Professora: preservar experimentos e hipóteses, dimensionar melhor os exercícios e respeitar os últimos 15 minutos para documentação. A semana exigiu divisão da última aula; plano oficial preservado. Próxima semana: rotina de identificação de operadores, índices, linhas, cardinalidade, custos, métricas e conclusão.

## 9. Encerramento e continuidade

Objetivos técnicos da Semana 03 validados. Próximo desafio 108, Semana 04 — índices e métricas (índice composto, INCLUDE, STATISTICS IO/TIME e início de aniversariantes). Reforçar leitura de propriedades; Merge Join e Left Anti Semi Join serão aprofundados posteriormente. Nenhuma mudança de esquema ou regra funcional nesta sessão. Horário planejado 18h10–19h40; término efetivo não confirmado.

Checklist: desafios e retrospectiva concluídos; relatório, script 005, índice v1.1, contexto v1.1 e revisão documental das regras preparados para conferência; salvamento local, commit, push e substituição das fontes ainda dependem de confirmação da estudante. Abrir nova conversa no mesmo projeto após encerramento semanal.
