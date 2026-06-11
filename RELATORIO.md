# Relatório Técnico — Estruturas, Big-O e Escolhas

## Estruturas usadas

| Estrutura | Onde | Operações | Big-O |
|---|---|---|---|
| Vetor ordenado (`VetorOrdenado`) | Índice de clientes por id | busca binária | O(log n) busca, O(n) inserção |
| Vetor não ordenado (lista Python) | Cadastros temporários, atendentes | append/varredura | O(1) append, O(n) busca |
| Fila comum (`collections.deque`) | Atendimentos normais | enqueue/dequeue | O(1) |
| Fila de prioridade (`FilaPrioridade` com heap) | Atendimentos urgentes | push/pop | O(log n) |
| Pilha (`Pilha` sobre lista) | Desfazer finalização | push/pop | O(1) |
| Lista encadeada (`ListaEncadeada`) | Clientes ativos | inserção/remoção | O(1) inserção no fim com tail, O(n) remoção por id |
| Ordenação (`merge_sort`, `insertion_sort`, `quick_sort`) | Relatórios | sort | O(n log n) merge/quick médio, O(n²) insertion |
| Recursão | `historico_recursivo` (percorre lista encadeada) e `merge_sort` | — | O(n) e O(n log n) |

## Justificativas

- **Busca por id**: vetor ordenado + binária reduz busca de O(n) para O(log n);
  o custo de manter ordenado (O(n) por inserção) é aceitável porque cadastros
  são menos frequentes que buscas.
- **Fila de prioridade**: heap binária garante extração do mais urgente em
  O(log n) mantendo ordem de chegada via timestamp como desempate.
- **Lista encadeada de ativos**: remoção em qualquer posição em O(n) sem
  realocar memória (vantagem sobre array para muitas inserções/remoções).
- **Pilha de desfazer**: LIFO casa perfeitamente com a regra "desfazer
  última finalização".
- **Merge sort** em relatórios: estável e O(n log n) garantido — relevante para
  ordenar por data e nome sem perder ordem relativa.

## Regras de negócio aplicadas
- Prioridade sempre na frente, ordem de chegada preservada.
- Atendente atende um por vez (flag `ocupado`).
- Não finaliza sem cliente em fila.
- Não remove cliente com atendimento aberto.
