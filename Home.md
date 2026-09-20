# Eleicoes2026 — Guia de uso

Bem-vindo! Este repositório contém prompts gratuitos em português para LLMs
avaliarem candidatos às **Eleições 2026** (Presidente, Governador, Senador e
Deputado Estadual/Federal) na sua região, com critérios técnicos e democráticos.

> Este é um projeto de **análise técnica**, não uma recomendação de voto.

## Como usar

1. Escolha o cargo em [Prompts disponíveis](https://github.com/m4ctavares/Eleicoes2026#prompts-disponíveis).
2. Copie todo o conteúdo do arquivo do cargo desejado.
3. Cole na LLM de sua preferência (ChatGPT, Claude, Gemini, DeepSeek etc.).
4. Responda à primeira pergunta de direcionamento (região, estado e/ou cidades).
5. Revise o relatório nas [fontes oficiais](https://github.com/m4ctavares/Eleicoes2026#fontes-oficiais).

## O que cada prompt faz

| Arquivo | Cargo | Escopo |
|---|---|---|
| presidente.md | Presidente da República | Nacional, com recorte por região e temas |
| governadores.md | Governador de Estado | Estadual (UF) |
| senadores.md | Senador Federal | Estadual (UF) |
| deputados.md | Deputado Estadual e Federal | Regional (região + até 2 cidades) |

## Estrutura dos prompts

- **Regra 1** — não gera o relatório antes de ouvir a sua resposta.
- **Regra 2** — segue estritamente as diretrizes após o direcionamento.
- **Regra 3** — o relatório é análise técnica, **não recomendação de voto**.
- **Limiar 1 (eliminatório)** — candidatos com histórico antidemocrático são
  excluídos automaticamente (Tolerância Zero).
- **Critérios pontuados (0 a 10)** — viabilidade fiscal, histórico, ficha limpa etc.
- **Entregáveis** — painel, tabela de avaliação, gráficos ASCII, exclusões, lacunas.

## Fontes oficiais

Verifique os dados no TSE / DivulgaCandContas, Tesouro Nacional (Siconfi/STN),
TCU / TCE, IFI / Senado e portais da transparência.

## Transparência

- Os relatórios são **gerados sinteticamente por IA**.
- Lacunas de dados são informadas, nunca preenchidas por suposição.
- A decisão de voto é sempre sua.