# Próximos Testes e Ideias Futuras

Fichas técnicas das ideias pesquisadas durante o projeto com status **"Pesquisada, teste futuro"**, que não puderam ser aplicadas dentro do escopo ou restrições das etapas anteriores.

---

### 1. Cache em Memória com Redis para Relatórios e Buscas
- **Origem / Referência:** [Redis Caching Solutions](https://redis.io/solutions/caching/)
- **O que ganharia:** Desoneração de até 90% das leituras repetidas em rotas analíticas (`/relatorios/top-produtos` e `/relatorios/vendas-por-dia`), reduzindo o consumo de CPU do container PostgreSQL de 98% para menos de 30% e viabilizando latências sub-milissegundo (< 2 ms).
- **Como testaria:** Adicionar um serviço `redis:7-alpine` ao `docker-compose.yml`, implementar middleware de cache com TTL (ex.: 60 segundos) na API Express para respostas HTTP 200, invalidando ou expirando dados sob demanda. Medir com `scripts/medir.sh 08-cache-redis`.
- **O que precisaria para testar:** Alocar cerca de 64 MB de limite de memória para o container Redis e validar no edital o balanço de custo computacional vs. ganho de vazão.

---

### 2. Paginação Baseada em Cursor (Keyset Pagination) para `/pedidos`
- **Origem / Referência:** [Use The Index, Luke! - Keyset Pagination (Markus Winand)](https://use-the-index-luke.com/no-offset)
- **O que ganharia:** A rota `GET /pedidos?status=&pagina=` sofre com degradação progressiva em páginas profundas (`OFFSET 15000` demora ~60 ms porque o motor do PostgreSQL precisa percorrer e descartar 15.000 tuplas no índice). A paginação por cursor (`WHERE criado_em < $ultimo_criado_em AND id < $ultimo_id`) tem complexidade $O(1)$ constante em qualquer profundidade de página.
- **Como testaria:** Modificar a API para aceitar um cursor criptografado ou tupla `(criado_em, id)` além ou no lugar de `pagina`, mantendo ordenação estrita.
- **O que precisaria para testar:** Mudança na interface da API; violaria o contrato estrito atual que exige parâmetro `pagina` e resposta com `{ pagina, tamanho_pagina, total }`. Exigiria flexibilização do contrato na especificação da rota.

---

### 3. Clustering / Multi-Processamento do Node.js (Cluster Module ou Worker Threads)
- **Origem / Referência:** [Node.js Documentation - Cluster Module](https://nodejs.org/api/cluster.html)
- **O que ganharia:** O container da API atualmente executa em uma única thread no Event Loop. Embora o limite de CPU da API esteja em 0.5 CPU no Compose, permitir que múltiplos processos concorram pelo processamento de serialização JSON (`express` / V8) evitaria que o loop de eventos ficasse bloqueado em momentos de pico de RPS (> 100 req/s).
- **Como testaria:** Utilizar a biblioteca nativa `node:cluster` inicializando 2 workers no container da API, compartilhando a porta 3000.
- **O que precisaria para testar:** Aumentar ligeiramente o limite de CPU da API de 0.5 para 1.0 CPU no `docker-compose.yml`, mensurando a relação custo-benefício de recursos.

---

### 4. Particionamento Declarativo por Range de Data na Tabela `pedidos`
- **Origem / Referência:** [PostgreSQL Documentation - Table Partitioning](https://www.postgresql.org/docs/16/ddl-partitioning.html)
- **O que ganharia:** Particionar a tabela `pedidos` mensalmente ou anualmente (`PARTITION BY RANGE (criado_em)`). Consultas que filtram intervalos de data (como `/relatorios/vendas-por-dia`) realizariam *Partition Pruning*, lendo apenas as partições relevantes em vez de navegar pela árvore B-Tree de meio milhão de registros.
- **Como testaria:** Recriar a tabela em `banco/` como particionada e medir a taxa de I/O e tempo de planejamento sob carga.
- **O que precisaria para testar:** Alteração em `01-estrutura.sql`, o que é estritamente proibido pelas regras da régua do edital (que veta alterações no `01-estrutura.sql` original).

---

### 5. Índice Parcial Dedicado em `pedidos(criado_em)` para `/relatorios/vendas-por-dia`
- **Origem / Referência:** Diagnóstico `diagnostico/05-explain-sql-vendas-por-dia.txt` e [PostgreSQL Docs - Partial Indexes](https://www.postgresql.org/docs/16/indexes-partial.html)
- **O que ganharia:** O `EXPLAIN ANALYZE` revelou que a rota lê 2.688 buffers em `idx_pedidos_status_criado_id` porque `status` é a coluna líder e `status <> 'cancelado'` não restringe a busca por data. Um índice parcial `CREATE INDEX idx_pedidos_criado_ativo ON pedidos (criado_em, id) WHERE status <> 'cancelado'` permitiria salto direto na janela `[inicio, fim)` com redução drástica de buffers lidos.
- **Como testaria:** Adicionar `banco/06-indice-vendas-parcial.sql`, recriar o volume (`docker compose down -v && docker compose up -d --build`) e medir o impacto no p95 e CPU do banco.

---

### 6. Ajuste Fino de Pool (`max: 5` e `max: 10`) Baseado na Fórmula do HikariCP
- **Origem / Referência:** [HikariCP - About Pool Sizing](https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing) e [PostgreSQL Wiki - Number Of Database Connections](https://wiki.postgresql.org/wiki/Number_Of_Database_Connections)
- **O que ganharia:** Embora `max: 20` tenha superado `max: 60` (experimento 08), a literatura sugere `(cores * 2) + spindles` (~3 a 5 conexões para 1 vCPU). Reduzir `max` para `5` ou `10` pode diminuir ainda mais a troca de contexto no kernel e o pico de memória por `work_mem`.
- **Como testaria:** Alterar `max` em `api/src/db.js`, medir 3 vezes para `max: 5` e `max: 10`, e comparar com `max: 20`.

---

### 7. Índice `UNIQUE` e `REFRESH MATERIALIZED VIEW CONCURRENTLY` em `mv_top_produtos`
- **Origem / Referência:** [PostgreSQL Docs - REFRESH MATERIALIZED VIEW](https://www.postgresql.org/docs/16/sql-refreshmaterializedview.html)
- **O que ganharia:** Mitigaria a principal fraqueza da solução atual (dados defasados sob escritas) sem bloquear leituras durante a atualização. Atualmente `mv_top_produtos` não possui índice `UNIQUE` em `(id)`, o que impede o uso da cláusula `CONCURRENTLY`.
- **Como testaria:** Adicionar `CREATE UNIQUE INDEX idx_mv_top_produtos_id ON mv_top_produtos (id);` e medir o custo de CPU/latência de um `REFRESH CONCURRENTLY` periódico durante carga concorrente.
