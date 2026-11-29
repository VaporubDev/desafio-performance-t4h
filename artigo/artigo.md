# Otimização Baseada em Evidências: Elevando o Throughput em 37x e Reduzindo o p95 em 96% sem Custo Adicional

## 1. Resumo

A API da loja virtual apresentava severa degradação de desempenho sob concorrência (20 VUs), sustentando apenas 2,17 req/s com p95 de 28.953 ms devido à saturação total da CPU do banco de dados (98,4%). Através de diagnóstico com `EXPLAIN (ANALYZE, BUFFERS)`, aplicamos sete otimizações incrementais: indexação B-Tree composta/funcional, eliminação de N+1 com agregação JSON, agregação SQL *sargable* em vendas, *Materialized View* em top-produtos, busca textual com trigramas GIN, pool de conexões persistente e tuning do PostgreSQL — além de testar uma hipótese de sobredimensionamento de conexões sem ganho (`max: 60`), posteriormente revertida. O throughput saltou para 81,66 req/s (+3.663%), o p95 caiu para 1.002 ms (-96,5%) e a mediana geral atingiu 100,7 ms, com uso de memória reduzido e 100% do contrato preservado.

Mais do que o ganho de desempenho em si, esta revisão aprofunda a investigação sobre **o problema central na literatura** (colapso por enfileiramento e contenção sob cargas mistas OLTP/OLAP em hardware restrito), **os caminhos alternativos e trade-offs de cada decisão** e **os limites e cenários adversos onde a solução atual pode falhar ou mascarar gargalos**.

---

## 2. Contexto e diagnóstico

A aplicação é composta por Node.js 20 (Express) e PostgreSQL 16 em containers Docker com limites de 0.5 CPU / 256MB (API) e 1.0 CPU / 512MB (Banco). Na medição inicial da Linha de Base ([resumo da medição](../resultados/20261105-195040-00-linha-de-base/resumo.txt)), o sistema atendeu 195 requisições em 60 segundos (2,17 req/s), com mediana de 1.112,7 ms e p95 de 28.953,4 ms. O container do banco operou saturado a 98,4% de CPU, enquanto a API usou apenas 7,1%.

Diagnósticos via `EXPLAIN (ANALYZE, BUFFERS)` revelaram seis gargalos estruturais ([diagnóstico inicial](../diagnostico/01-explain-inicial.txt)):
1. **Varredura Sequencial:** `/clientes?email=` (15% da carga), `/clientes/:id/pedidos` (20%) e `/pedidos?status=` (15%) executavam `Seq Scan` em tabelas de 100.000, 500.000 e 1.500.000 tuplas por ausência de índices.
2. **Consultas N+1:** `/clientes/:id/pedidos` executava dezenas de `SELECT` síncronos em `itens_pedido` e `produtos` para cada pedido retornado.
3. **Agregação na Aplicação e Filtro Não-*Sargable*:** `/relatorios/vendas-por-dia` (8%) transferia dezenas de milhares de linhas brutas para agregação em memória no JavaScript com `new Map()`, utilizando filtro `criado_em::date` que impedia o uso de índices.
4. **Junção Massiva (Carga Analítica em Meio Transacional):** `/relatorios/top-produtos` (2%) cruzava 1,5 milhão de itens e 500 mil pedidos com ordenação a cada chamada ([diagnóstico de top-produtos](../diagnostico/06-explain-top-produtos.txt)), levando 2.120,7 ms por execução.
5. **Busca Textual Arbitrária:** `/produtos/busca` (15%) realizava `ILIKE '%termo%'` com varredura completa da tabela `produtos` (20.000 linhas).
6. **Conexões Efêmeras:** `api/src/db.js` abria e fechava um `new Client()` a cada query, multiplicando handshakes TCP, autenticação e criação de processos backend no PostgreSQL.

**Hipótese de causa:** A combinação de varreduras $O(N)$, multiplicação de round-trips (N+1 e conexões descartáveis) e consultas analíticas pesadas concorrendo com consultas transacionais curtas saturava a única vCPU do PostgreSQL, gerando efeito cascata de enfileiramento.

---

## 3. Fundamentação teórica: o que a literatura diz sobre o problema central

> **Síntese:** O problema central não é a falta isolada de índices, mas o **colapso por enfileiramento e contenção de CPU/I/O em cargas mistas (OLTP + OLAP) sob hardware restrito** (1 vCPU / 512 MB). A literatura — Lei de Little, *The Tail at Scale* (Dean & Barroso), Lei Universal da Escalabilidade (Gunther) e engenharia de índices/pools (Winand, PostgreSQL Wiki, HikariCP) — explica por que requisições lentas bloqueiam as leves, por que conexões em excesso causam queda de vazão e por que pré-computação troca latência de leitura por defasagem de dados.

O problema central deste desafio é um fenômeno clássico de engenharia de sistemas: a saturação de recursos compartilhados onde consultas analíticas pesadas, varreduras $O(N)$ e conexões efêmeras disputam a mesma vCPU. Abaixo, conectamos cada evidência empírica à literatura:

### 3.1 Teoria das Filas, Lei de Little e Latência de Cauda (*The Tail at Scale*)
Pela **Lei de Little** ($L = \lambda W$), o número médio de requisições simultâneas esperando ou em execução no sistema ($L$) é proporcional à taxa de chegada ($\lambda$) multiplicada pelo tempo médio de serviço ($W$). Quando $W$ é alto (varreduras de 169 ms a 2.120 ms no banco) e a utilização $\rho \to 1$ (98,4% de CPU na linha de base), a fila cresce de forma não linear, fazendo a latência de cauda explodir muito antes da mediana.

Em *The Tail at Scale*, Dean e Barroso (2013) demonstram que, sob concorrência em recursos compartilhados, requisições rápidas ficam presas atrás de operações lentas (*head-of-line blocking*). Isso explica um resultado empírico marcante do nosso experimento: embora `/relatorios/top-produtos` representasse apenas **2% do tráfego**, sua execução de ~2,1 segundos bloqueava trabalhadores e CPU do PostgreSQL; ao eliminá-la com *Materialized View* (etapa 04), o **p95 global caiu de 7.079 ms para 1.904 ms e o throughput dobrou** (12,73 para 26,68 req/s).

### 3.2 Lei Universal da Escalabilidade (USL) e Dimensionamento de Pools
A **Universal Scalability Law (USL)**, formulada por Neil Gunther, modela a vazão relativa $X(N)$ em função da concorrência $N$ como:

$$X(N) = \frac{N}{1 + \sigma(N - 1) + \kappa N(N - 1)}$$

onde $\sigma$ representa a **contenção** (disputa por recursos seriais como 1 vCPU ou *locks*) e $\kappa$ representa o custo de **coerência/sincronização** (troca de contexto e coordenação entre processos). Como o termo $\kappa N(N-1)$ cresce quadraticamente, ultrapassar o ponto de saturação não apenas estabiliza a vazão — provoca **escalabilidade retrógrada** (queda real de throughput).

Na prática do PostgreSQL, que cria um processo de sistema operacional dedicado por conexão, a documentação comunitária ([PostgreSQL Wiki: Number Of Database Connections](https://wiki.postgresql.org/wiki/Number_Of_Database_Connections)) descreve o "joelho" (*knee*) da curva de desempenho após o qual mais conexões degradam o sistema. De forma complementar, o guia [HikariCP: About Pool Sizing](https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing) populariza a fórmula:

$$\text{Conexões} = (\text{core\_count} \times 2) + \text{effective\_spindle\_count}$$

Para 1 vCPU e armazenamento SSD, o ótimo teórico situa-se em poucas conexões ativas simultâneas (~3 a 5), mantendo o excesso enfileirado fora do banco. Isso fundamenta diretamente o resultado da nossa **hipótese 08**: elevar o pool de `max: 20` para `max: 60` gerou escalabilidade retrógrada (-4,2% de vazão e +66% de RAM no banco por *context switching* e memória por backend).

### 3.3 Caminhos de Acesso, *Sargability* e Paginação em B-Trees
Como detalhado por Markus Winand em *SQL Performance Explained* / [Use The Index, Luke!](https://use-the-index-luke.com/), índices B-Tree reduzem buscas de $O(N)$ para $O(\log N)$, mas exigem predicados *sargables* (*Search ARGument ABLE*). Aplicações de função sobre a coluna indexada (como `criado_em::date`) ou curingas à esquerda (`ILIKE '%termo%'`) inviabilizam a travessia ordenada da árvore (PostgreSQL Global Development Group, 2024a).

Para buscas por substring arbitrária, a literatura e a documentação do PostgreSQL (2024b) apontam índices invertidos **GIN com decomposição em trigramas (`pg_trgm`)**. Já para paginação profunda, Winand ([No-Offset / Keyset Pagination](https://use-the-index-luke.com/no-offset)) demonstra que `LIMIT/OFFSET` degrada linearmente em $O(N)$ porque o motor precisa percorrer e descartar todas as tuplas anteriores — um limite estrutural que permanece presente na rota `/pedidos` devido à restrição de contrato.

### 3.4 Isolamento OLTP/OLAP, Pré-Computação e Consistência
Kleppmann (2017) e Elmasri & Navathe (2015) destacam o conflito clássico entre cargas transacionais (OLTP, leituras pontuais rápidas) e analíticas (OLAP, varreduras e agregações amplas). A pré-computação via *Materialized Views* (PostgreSQL Global Development Group, 2024d) resolve a latência de leitura ao custo de **defasagem temporal (*staleness*)** ou custo de atualização (*refresh* / *write amplification*), configurando um trade-off direto entre latência, custo de escrita e frescor dos dados.

---

## 4. Alternativas consideradas por problema e justificativa das escolhas

> **Síntese:** Priorizamos otimizações estruturais de custo zero antes de escalar hardware ou adicionar Redis, pois hardware extra não corrige algoritmos $O(N)$. Para cada um dos 7 gargalos, escolhemos a alternativa que preservava 100% o contrato HTTP e o schema original (`01-estrutura.sql`) com o melhor equilíbrio entre latência de leitura, uso de memória e simplicidade operacional.

Em vez de tratar a otimização como uma escolha binária (escalar hardware vs. adicionar cache), avaliamos alternativas concretas **para cada gargalo diagnosticado**, ponderando preservação de contrato, custo computacional (CPU/RAM), impacto em escrita e complexidade operacional.

### 4.1 Macroestratégia arquitetural
| Alternativa | Custo de Infra | Desempenho | Risco / Complexidade | Decisão |
|---|---|---|---|---|
| **A. Escalonamento Vertical (CPU/RAM)** | Alto (contínuo) | Baixo a Médio (algoritmos $O(N)$ saturam qualquer CPU extra) | Baixo | **Descartada** — mascara a causa-raiz e aumenta custo. |
| **B. Cache Distribuído (Redis)** | Médio (+serviço e RAM) | Alto (< 2 ms em hits) | Médio (invalidação e consistência) | **Postergada** — útil para escala maior, mas desnecessária antes de corrigir SQL/índices. |
| **C. Otimização Estrutural (Código + Banco)** | **Zero** (mesmos limites) | **Excepcional** (elimina gargalos de I/O e CPU) | Baixo (contrato validado) | **Escolhida** — resolve a causa-raiz sem custo adicional. |

### 4.2 Alternativas específicas por problema encontrado

| Problema diagnosticado | Caminhos alternativos considerados | Por que escolhemos a nossa solução | Trade-offs assumidos |
|---|---|---|---|
| **1. Seq Scan em `/clientes?email=`, `/clientes/:id/pedidos` e `/pedidos?status=`** | **a)** Índices **Hash** em `email` e `status`;<br>**b)** Extensão `citext` na coluna `email`;<br>**c)** Índices **B-Tree** compostos com ordenação pré-alinhada e índice funcional `lower(email)`. | Índices Hash não suportam `ORDER BY criado_em DESC, id DESC` nem *Index-Only Scan* para `COUNT(*)`. `citext` exigiria alterar `banco/01-estrutura.sql` (vetado pelas regras). Os **B-Tree compostos** (`banco/03-indices.sql`) eliminam *Sort* em memória e habilitam *Index-Only Scan*. | Custo adicional de manutenção em `INSERT`/`UPDATE` e aumento do tamanho em disco dos índices compostos. |
| **2. Consultas N+1 em `/clientes/:id/pedidos`** | **a)** *Batching* em 2 queries (`WHERE pedido_id = ANY($1)`) + junção em JS;<br>**b)** `JOIN` plano + deduplicação na API;<br>**c)** `CTE` + `json_agg` no PostgreSQL;<br>**d)** `LEFT JOIN LATERAL` único. | `CTE` + `json_agg` consolidou dezenas de round-trips em 1 consulta de pedidos/itens (além do check 404 do cliente), mantendo a serialização simples no Node.js sem trafegar linhas repetidas de cabeçalho de pedido pela rede. | Como visto em [02-explain-query-pedidos-cliente.txt](../diagnostico/02-explain-query-pedidos-cliente.txt), a query ainda executa 2 `SubPlan`s em `itens_pedido` (`json_agg` e `sum`), que poderiam ser fundidos em um único `LATERAL`. |
| **3. Agregação em JS e filtro `criado_em::date` em `/relatorios/vendas-por-dia`** | **a)** Índice funcional em `(criado_em::date)`;<br>**b)** *Materialized View* diária;<br>**c)** Reescrever filtro para intervalo *sargable* (`>=` e `<`) + `GROUP BY` no SQL;<br>**d)** Adicionar índice parcial dedicado em `pedidos(criado_em)`. | Como os parâmetros `inicio` e `fim` variam dinamicamente (até 31 dias), a agregação SQL *sargable* evitou trafegar dezenas de milhares de linhas ao Node.js (reduzindo RAM da API de 58 MB para 25 MB) sem exigir manutenção de view para datas arbitrárias. | Sem um índice liderado por `criado_em`, o otimizador varreu `idx_pedidos_status_criado_id` (2.688 buffers, pois `status <> 'cancelado'` não restringe a coluna líder `status`). |
| **4. Join massivo de 1,5M de itens em `/relatorios/top-produtos`** | **a)** *Covering/Partial Indexes* mantendo o `JOIN` em tempo real;<br>**b)** Tabela de sumário atualizada por *triggers*;<br>**c)** Cache HTTP em Redis;<br>**d)** `MATERIALIZED VIEW` (`mv_top_produtos`). | Mesmo indexado, agregar ~1,35M de itens por requisição levaria centenas de ms sob concorrência. *Triggers* penalizariam toda escrita transacional. Redis exigiria novo container. A **Materialized View** reduziu a query de 2.120 ms para 0,043 ms ([07-explain-mv-top-produtos.txt](../diagnostico/07-explain-mv-top-produtos.txt)). | **Dado estático:** não reflete novos pedidos até que um `REFRESH` seja executado. |
| **5. Busca `ILIKE '%termo%'` em `/produtos/busca`** | **a)** B-Tree com `text_pattern_ops`;<br>**b)** *Full-Text Search* (`tsvector` + GIN);<br>**c)** `pg_trgm` com índice **GiST**;<br>**d)** `pg_trgm` com índice **GIN**;<br>**e)** Motor externo (Elasticsearch). | `text_pattern_ops` só acelera prefixo (`termo%`). `tsvector` tokeniza palavras inteiras e **quebraria o contrato** para substrings parciais (ex.: `'adeir'`). Entre GiST e GIN no `pg_trgm`, **GIN** oferece leituras ~3x mais rápidas e menor taxa de falsos positivos para `ILIKE` arbitrário. | Índices GIN são mais lentos para atualizar em escritas e consomem mais espaço/manutenção (`fastupdate` pending list). |
| **6. Conexões efêmeras (`new Client()`) em `api/src/db.js`** | **a)** `pg.Pool` embarcado no Node.js;<br>**b)** *Pooler* externo (PgBouncer) em container separado;<br>**c)** Aumentar `max_connections` no PostgreSQL. | Aumentar `max_connections` não elimina o custo de handshake TCP/auth nem o *fork* de processos. Com apenas 1 réplica da API e queries sem estado de sessão, **`pg.Pool`** resolve o reuso nativamente sem a sobrecarga operacional de um container PgBouncer. | Em arquitetura com múltiplas réplicas da API (escala horizontal), um pool local por processo exigiria coordenação global (ou PgBouncer). |
| **7. Tuning de memória e tamanho do pool (`max: 20` vs `max: 60`)** | **a)** Manter defaults do PostgreSQL (`shared_buffers=128MB`, `work_mem=4MB`, `random_page_cost=4.0`);<br>**b)** Ajustar custos/memória para SSD e container de 512 MB + testar `max: 60` vs `max: 20`. | `random_page_cost=4.0` (padrão de disco giratório) desencorajava *Index Scans* mesmo com dados em SSD/cache. Ajustar para `1.1` e elevar `work_mem=8MB` estabilizou planos e reduziu RAM do banco para 289 MB. Testar `max: 60` provou empiricamente a degradação por contenção. | `max: 20` ainda é superior ao ótimo teórico (~3–5 conexões para 1 vCPU); `work_mem=8MB` sob 20 conexões simultâneas pode elevar o pico de RAM em sorts paralelos. |

---

## 5. Solução implementada (resumo técnico)

A implementação incremental atacou os gargalos na seguinte ordem:
1. **Índices B-Tree direcionados (`banco/03-indices.sql`):** `idx_clientes_lower_email`, `idx_pedidos_cliente_criado_id`, `idx_itens_pedido_pedido_id_id` e `idx_pedidos_status_criado_id`.
2. **Eliminação de N+1 (`api/src/rotas.js`):** CTE com `json_agg` e `json_build_object` em `/clientes/:id/pedidos`.
3. **Agregação SQL *sargable* (`api/src/rotas.js`):** intervalo temporal indexável e `GROUP BY` no PostgreSQL em `/relatorios/vendas-por-dia`.
4. **Visão Materializada (`banco/04-top-produtos.sql`):** `mv_top_produtos` com índice `idx_mv_top_produtos_rec_id`.
5. **Busca textual com trigramas (`banco/05-busca-produtos-trgm.sql`):** extensão `pg_trgm` e índice GIN `idx_produtos_nome_trgm`.
6. **Pool persistente (`api/src/db.js`):** `pg.Pool` com `max: 20`, `idleTimeoutMillis: 30000`, `connectionTimeoutMillis: 2000`.
7. **Parâmetros do PostgreSQL (`docker-compose.yml`):** `shared_buffers=128MB`, `work_mem=8MB`, `effective_cache_size=384MB`, `random_page_cost=1.1`.

---

## 6. Experimento e resultado

Cada hipótese foi medida 3 vezes sob o protocolo oficial (20 VUs, 60s, aquecimento 15s, semente 42) com `scripts/medir.sh`, avaliada pela mediana das execuções e confirmada por `scripts/verificar-contrato.sh comparar`:

| Mudança | Hipótese | p95 antes → depois | req/s antes → depois | CPU/memória | Pastas de resultados | Conclusão |
|---|---|---|---|---|---|---|
| **01-indices** | Índices B-Tree eliminam sequential scans nas rotas frequentes. | 28.953 ms → **8.597 ms** | 2,17 → **8,35** | Banco: 99% / 416MB<br>API: 19% / 41MB | [resultados 01](../resultados/20261105-195616-01-indices) | Confirmada. Throughput quase quadruplicou e o p95 caiu 70%. |
| **02-elimina-n-mais-1** | Consulta consolidada com `json_agg` elimina round-trips da API. | 8.597 ms → **11.709 ms** (global)<br>*Rota cliente/pedidos: 8.790 ms → 1.036 ms* | 8,35 → **11,07** | Banco: 100% / 408MB<br>API: 16% / 58MB | [resultados 02](../resultados/20261105-200216-02-elimina-n-mais-1) | Confirmada. Latência da rota caiu ~90%, aliviando a fila. |
| **03-agregacao-vendas** | Agregar vendas no banco com filtro sargable desonera a API. | 11.709 ms → **7.079 ms** | 11,07 → **12,73** | Banco: 97% / 409MB<br>API: 4,6% / **25MB** | [resultados 03](../resultados/20261105-200838-03-agregacao-vendas) | Confirmada. Memória da API caiu pela metade e a rota acelerou 82%. |
| **04-top-produtos** | Materialized View pré-calculada elimina join de 1,5M de itens. | 7.079 ms → **1.904 ms** | 12,73 → **26,68** | Banco: 100% / 444MB<br>API: 8,5% / 27MB | [resultados 04](../resultados/20261105-201533-04-top-produtos) | Confirmada. Throughput dobrou; rota top-produtos caiu de 21,4s para 295 ms. |
| **05-busca-trgm** | Índice GIN com `pg_trgm` acelera o ILIKE na busca de produtos. | 1.904 ms → **1.768 ms** | 26,68 → **27,88** | Banco: 98% / 444MB<br>API: 9,3% / 26MB | [resultados 05](../resultados/20261105-202137-05-busca-trgm) | Confirmada. Custo unitário da query caiu de 13 ms para 2 ms. |
| **06-connection-pool** | Pool persistente elimina handshake TCP/auth a cada consulta. | 1.768 ms → **1.591 ms**<br>*Mediana: 492 ms → **95,1 ms*** | 27,88 → **47,55** | Banco: 97% / 408MB<br>API: 6,8% / 26MB | [resultados 06](../resultados/20261105-202704-06-connection-pool) | Confirmada. Mediana despencou 80%, rotas leves em 5–8 ms. |
| **07-pg-tuning** | Ajuste de `shared_buffers`, `work_mem` e `random_page_cost` estabiliza planos e cache. | 1.591 ms → **1.002 ms** | 47,55 → **81,66** | Banco: 96% / **289MB**<br>API: 9,3% / 26MB | [resultados 07](../resultados/20261105-203230-07-pg-tuning) | Confirmada. Recorde de 81,66 req/s (pico 82,77 req/s) e memória do banco caiu 29%. |
| **08-sem-ganho-pool-grande** | Aumentar pool para `max: 60` alivia suposta fila de conexões. | 1.002 ms → **997,9 ms** | 81,66 → **78,20** (-4,2%) | Banco: 98,9% / **481MB**<br>API: 10,2% / 27MB | [resultados 08](../resultados/20261105-205203-08-sem-ganho-pool-grande) | **Refutada (sem ganho).** Em 1 vCPU, 60 conexões geraram *context-switch* e elevaram RAM para 481 MB (+66%) com queda de vazão. Revertida para `max: 20`. |

**Comparativo Consolidado (Linha de Base → Etapa 07):**
- **Throughput:** **2,17 req/s → 81,66 req/s** (**+3.663%**, ou **37,6x**).
- **Latência Mediana:** **1.112,7 ms → 100,7 ms** (**-90,9%**).
- **Latência p95:** **28.953,4 ms → 1.002,2 ms** (**-96,5%**).
- **Memória do Banco:** **404 MiB → 289 MiB** (-28,5%).
- **Contrato:** **100% mantido** em todas as medições.

![Tempo de resposta p95 antes e depois de cada mudança](img/p95-por-mudanca.png)

![Evolução do throughput em requisições por segundo por etapa](img/throughput-req-s.png)

---

## 7. Análise crítica: o que poderia mostrar que a solução não funciona tão bem quanto parece

> **Síntese:** Os ganhos de 37x em vazão foram medidos em carga **100% somente-leitura, com dados estáticos e *warm cache*** — um cenário favorável que mascara riscos reais de produção: defasagem de `mv_top_produtos` sob escritas, *write amplification* dos índices GIN/B-Tree, degradação $O(N)$ remanescente em `COUNT(*)`/`OFFSET` de `/pedidos` e leituras extras de buffer em `/relatorios/vendas-por-dia`.

Uma avaliação rigorosa exige questionar as próprias métricas. Identificamos **oito fragilidades e vieses experimentais** que não aparecem no benchmark atual, mas comprometeriam o sistema sob outras condições de produção:

1. **Ilusão de consistência por benchmark somente-leitura (`mv_top_produtos`):**
   O script `carga/teste-carga.js` executa exclusivamente requisições `GET` sobre dados estáticos. Em uma loja real com escritas concorrentes (`POST /pedidos`), `mv_top_produtos` serviria **dados defasados**, violando o contrato semântico em tempo real. Além disso, `idx_mv_top_produtos_rec_id` (`banco/04-top-produtos.sql`) **não é `UNIQUE`**; portanto, rodar `REFRESH MATERIALIZED VIEW CONCURRENTLY` falharia no estado atual sem antes criar um índice único em `(id)`.

2. **Custo oculto de escrita (*Write Amplification*) dos índices B-Tree e GIN:**
   Adicionamos 4 índices B-Tree (três deles compostos sobre tabelas grandes) e 1 índice GIN `pg_trgm`. Índices GIN possuem custo elevado de inserção/atualização e acumulam listas pendentes (`fastupdate`), causando picos de latência quando esvaziadas. Um teste de carga misto (ex.: 80% leitura / 20% escrita) revelaria degradação de *throughput* de escrita e maior consumo de *WAL* e `VACUUM`.

3. **Degradação $O(N)$ remanescente em `/pedidos?status=&pagina=` (`COUNT(*)` + `OFFSET`):**
   O diagnóstico em [09-explain-pedidos-status.txt](../diagnostico/09-explain-pedidos-status.txt) prova que o problema nessa rota foi apenas atenuado, não resolvido:
   - `SELECT count(*) ... WHERE status = 'pago'` executa `Parallel Index Only Scan` em 100.000+ entradas, consumindo **33,98 ms** (`1.666 buffers`, `Heap Fetches: 358`).
   - `OFFSET 15000` leva **60,62 ms** (`15.097 buffers`), pois o PostgreSQL percorre e descarta 15.020 linhas no índice.
   Se a base crescer 10x (5 milhões de pedidos), essa rota (15% da carga) voltará a saturar a CPU do banco. A solução definitiva (*Keyset Pagination* + contagem aproximada/cacheada) exigiria alterar o contrato da API.

4. **Índice sub-ótimo em `/relatorios/vendas-por-dia`:**
   Em [05-explain-sql-vendas-por-dia.txt](../diagnostico/05-explain-sql-vendas-por-dia.txt), embora a query tenha caído para 37,25 ms, o PostgreSQL usou `idx_pedidos_status_criado_id` — cuja coluna líder é `status`, não `criado_em`. Como o filtro é `status <> 'cancelado'`, o motor não pôde saltar diretamente para a janela de datas, lendo **2.688 buffers** no índice (`20.046 buffers` no total da query). Para janelas de 31 dias sob alta concorrência, isso geraria contenção evitável com um índice parcial `ON pedidos (criado_em) WHERE status <> 'cancelado'`.

5. **Dupla varredura em `itens_pedido` e ausência de limite em `/clientes/:id/pedidos`:**
   Em [02-explain-query-pedidos-cliente.txt](../diagnostico/02-explain-query-pedidos-cliente.txt), a query dispara dois `SubPlan`s separados sobre `itens_pedido` por pedido (um para `json_agg` e outro para `sum`). Além disso, não há paginação: um cliente atípico com milhares de pedidos (*whale customer*) geraria um payload JSON gigante em memória no PostgreSQL e no Node.js (risco de *OOM* no container de 256 MB).

6. **Viés de *Warm Cache* e semente determinística (`SEMENTE=42`):**
   Os dados da loja (~300 MB) cabem integralmente na memória do container (512 MB) após o aquecimento de 15s (`Buffers: shared hit=20046`, zero leituras físicas em `05-explain-sql-vendas-por-dia.txt`). Em um cenário *cold cache* ou com dataset maior que a RAM (*disk-bound*), o parâmetro `random_page_cost=1.1` superestimaria a velocidade de leituras aleatórias em disco, induzindo planos com *Index Scan* onde um *Seq Scan* seria mais barato.

7. **Pool `max: 20` ainda acima do ótimo teórico para 1 vCPU e risco de memória:**
   Testamos `max: 60` vs `max: 20`, mas não testamos valores menores (`max: 5` ou `10`), que pela fórmula do HikariCP estariam mais próximos do ótimo para 1 vCPU. Ademais, com `work_mem=8MB`, 20 conexões executando ordenações ou *hash joins* paralelos simultaneamente podem alocar dezenas de megabytes extras e pressionar o limite de 512 MB do container.

8. **Baixa seletividade em trigramas curtos (`pg_trgm`):**
   A API aceita termos a partir de 3 caracteres (`termo.length >= 3`). Consultas com trigramas muito comuns (ex.: `'pro'`, `' de'`) casam com grande fração da tabela `produtos`, fazendo o `Bitmap Heap Scan` perder eficiência e reverter quase ao custo de uma varredura completa.

Os próximos experimentos planejados para endereçar esses limites (Redis com TTL, *Keyset Pagination*, `node:cluster` e particionamento por data) estão documentados em [próximos testes](../proximos-testes.md).

---

## 8. Referências

1. Dean, J., & Barroso, L. A. (2013). *The Tail at Scale*. Communications of the ACM, 56(2), 74–80. Disponível em: https://cacm.acm.org/magazines/2013/2/160173-the-tail-at-scale/fulltext.
2. Elmasri, R., & Navathe, S. B. (2015). *Fundamentals of Database Systems* (7th ed.). Pearson.
3. Fowler, M. (2012). *Patterns of Enterprise Application Architecture*. Addison-Wesley Professional.
4. Gunther, N. J. (2007). *Guerrilla Capacity Planning: A Tactical Approach to Planning for Highly Scalable Applications and Services* (Universal Scalability Law). Performance Dynamics. Disponível em: https://www.perfdynamics.com/Manifesto/USLscalability.html.
5. HikariCP. (2024). *About Pool Sizing*. GitHub Wiki. Disponível em: https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing.
6. Kleppmann, M. (2017). *Designing Data-Intensive Applications*. O'Reilly Media.
7. node-postgres. (2024). *Pool Documentation*. Disponível em: https://node-postgres.com/apis/pool.
8. PostgreSQL Global Development Group. (2024a). *PostgreSQL 16 Documentation: Chapter 11. Indexes*. Disponível em: https://www.postgresql.org/docs/16/indexes.html.
9. PostgreSQL Global Development Group. (2024b). *PostgreSQL 16 Documentation: pg_trgm*. Disponível em: https://www.postgresql.org/docs/16/pgtrgm.html.
10. PostgreSQL Global Development Group. (2024c). *PostgreSQL 16 Documentation: Queries with (CTEs)*. Disponível em: https://www.postgresql.org/docs/16/queries-with.html.
11. PostgreSQL Global Development Group. (2024d). *PostgreSQL 16 Documentation: Materialized Views*. Disponível em: https://www.postgresql.org/docs/16/rules-materializedviews.html.
12. PostgreSQL Global Development Group. (2024e). *PostgreSQL 16 Documentation: Chapter 20. Server Configuration*. Disponível em: https://www.postgresql.org/docs/16/runtime-config-resource.html.
13. PostgreSQL Wiki. (2024). *Number Of Database Connections*. Disponível em: https://wiki.postgresql.org/wiki/Number_Of_Database_Connections.
14. Winand, M. (2012). *Use The Index, Luke! — A Guide to Database Performance for Developers* (e *No-Offset / Keyset Pagination*). Disponível em: https://use-the-index-luke.com/no-offset.

---

## 9. Uso de IA

Utilizei o agente de codificação autônoma Antigravity (desenvolvido pelo time do Google DeepMind, operando com modelos Gemini) como copiloto de engenharia para acelerar o ciclo de experimentação e revisão. O agente foi empregado para:
1. Automatizar o disparo sequencial das baterias de carga e coleta de métricas com o script oficial `scripts/medir.sh`;
2. Capturar e estruturar as saídas de telemetria e planos de execução brutos (`EXPLAIN (ANALYZE, BUFFERS)`);
3. Auxiliar na escrita sintática das refatorações SQL (agregações JSON, CTEs, criação de visões materializadas e extensão `pg_trgm`), na implementação do `pg.Pool` no Express e na revisão estrutural da fundamentação teórica e análise crítica do artigo.

Todas as decisões arquiteturais, formulações de hipóteses de causa-raiz, validação contínua da conformidade do contrato HTTP (42/42 respostas idênticas), teste de hipótese sem ganho (08), verificação individual de cada link e fonte bibliográfica primária, e a redação analítica deste relatório foram conduzidas, auditadas e validadas criticamente por mim sobre os dados reais gerados nos containers.
