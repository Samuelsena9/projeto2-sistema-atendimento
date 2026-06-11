# Sistema de Atendimento e Análise

Sistema completo de gerenciamento de atendimentos em Python (CLI), desenvolvido
para a disciplina de Estruturas de Dados. Cobre conteúdos de Python básico,
Big-O, vetores, pilhas/filas/deques, listas encadeadas, recursão e ordenação.

## Objetivo
Gerenciar clientes, atendentes, filas (comum e prioritária), histórico de
atendimentos, relatórios e exportação CSV — tudo via terminal e com
persistência em arquivos JSON.

## Como executar

Requisitos: Python 3.10+

```bash
# (opcional) ambiente virtual
python -m venv .venv
source .venv/bin/activate   # Linux/Mac
# .venv\Scripts\activate    # Windows

pip install -r requirements.txt   # (sem dependências externas)

# carregar dados de exemplo (opcional)
cp exemplos/*.json data/

# rodar o sistema
python -m src.interface.menu
```

## Testes
```bash
python -m unittest discover -s tests -v
```

## Estrutura de pastas
```
src/
  dados/        # persistência JSON
  regras/       # regras de negócio (serviços)
  estruturas/   # vetor ordenado, fila prioridade, pilha, lista encadeada
  interface/    # menu CLI
  utils/        # logger, validação, ordenação
tests/          # testes unitários
exemplos/      # dados de exemplo
data/           # dados persistidos em runtime
```
## Estruturas de Dados Utilizadas

| Estrutura | Finalidade |
|------------|------------|
| Vetor Ordenado | Busca binária de clientes por ID |
| Vetor Não Ordenado | Armazenamento temporário de cadastros |
| Fila de Prioridade | Atendimento de clientes urgentes |
| Fila Comum | Atendimento normal |
| Pilha | Desfazer última finalização |
| Lista Encadeada | Controle de clientes ativos |
| Recursão | Histórico de atendimentos por cliente |
| Ordenação | Relatórios e Top 5 clientes |

## Exemplo de Uso
  1. Cadastrar cliente
 2. Cadastrar atendente
 3. Abrir atendimento
 4. Chamar próximo
 5. Finalizar atendimento em andamento
 6. Desfazer última finalização
 7. Buscar cliente (binária)
 8. Histórico por cliente (recursivo)
 9. Remover cliente inativo
10. Tempo médio de atendimento
11. Top 5 clientes
12. Filtrar histórico por data
13. Alertas de espera
14. Exportar CSV
15. Listar filas

Todas as operações são realizadas pelo menu interativo via terminal.

## Funcionalidades
- Cadastro de clientes (id, nome, telefone, prioridade)
- Cadastro de atendentes
- Abertura/chamada/finalização de atendimentos
- Fila comum + fila de prioridade (mantém ordem de chegada)
- Histórico por cliente (recursivo)
- Desfazer última finalização (pilha)
- Remoção de clientes inativos (lista encadeada)
- Tempo médio de atendimento
- Exportação CSV
- Busca binária por id (vetor ordenado)
- Filtro por data, Top 5 clientes, alerta de espera alta

Ver `RELATORIO.md` para análise de Big-O e justificativas.

## Autor

Samuel Lopes

Projeto desenvolvido para a disciplina de Estruturas de Dados.