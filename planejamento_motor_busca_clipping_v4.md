# Planejamento e Execução: Motor de Busca do Clipping IF Baiano v4

Data: 03/12/2026. Projeto: `IF Baiano APPs\clipping-completo` (GitHub `ascomifbaiano/clipping`, produção em https://ascomifbaiano.github.io/clipping/). Contexto: IF Baiano, DICOM.

## 1. Fluxo de trabalho (decisão de Yuri, 03/12/2026)

- A pasta do Drive serve para ajustar código, lógica e design.
- O clone `D:\Github Luna\clipping`, ligado ao GitHub Desktop, espelha a produção. Os dados (`data\*.csv`) vêm sempre dele e são conferidos com a aplicação em produção.
- A coleta roda só no GitHub Actions.
- Ao final, só código e design passam do Drive para o clone, nunca os dados.

## 2. Diagnóstico (dados de produção de 03/12/2026, 3.393 notícias)

| Problema | Evidência | Efeito |
|---|---|---|
| Links `google.com/goto` | 831 links em 2026, formato novo devolvido pelo Google desde novembro; o decodificador aceitava qualquer endereço `http` | 789 sem veículo, 621 títulos repetidos, redes sociais e portal próprio passando pelo filtro |
| Contagem inflada | Novembro com 504 notícias automáticas | Dos 831 links goto, 376 eram posts de Instagram, Facebook, Threads e TikTok, e 94 eram páginas do portal ifbaiano.edu.br |
| Veículo com o endereço inteiro | 165 linhas; a busca comum da Serper não traz o nome do site | Ranking de veículos dividido |
| Data provisória | Item sem data recebia 1º de janeiro | 390 notícias em janeiro; conteúdo antigo ("Processo Seletivo 2015.2") entrando como novo |
| Ruído | Resultado de eleição do G1 com o IF Baiano como local de votação; cadastro de escolas; ranking do ENEM; histórico editorial de periódico | Falsos positivos |

## 3. Decisões de Yuri (03/12/2026)

- **D1**: as páginas do portal institucional ficam fora do clipping. O portal e as unidades são tratados pelo Painel DICOM.
- **D2**: para itens sem data, buscar a data correta na própria página.
- **D3**: a execução segue no GitHub, onde os colegas usam a aplicação.

## 4. Alterações (v4.0.0)

`clipping_utils.py`:
- `desembrulhar_goto()`: segue o redirecionamento 302 do Google até o endereço da matéria.
- O decodificador do Google News só aceita endereço fora do domínio do Google.
- `link_pendente_google()` passa a incluir `google.com/goto`.
- `extrair_data_publicacao()` e `data_da_pagina()`: leem a data nos metadados de artigo, no JSON-LD ou em `<time datetime>`.
- `SITES_SEM_NOTICIA`, a regra de títulos sem notícia (eleição, zona eleitoral, histórico editorial) e `threads.com` entre as redes sociais.
- Gravação:
  - veículo vazio ou com endereço passa a ser o domínio;
  - o domínio recebe o nome que já tem em outras linhas da base.

`scraper_clipping.py`:
- `definir_data_publicacao()`, nesta ordem:
  1. a data da busca;
  2. sem ela, a data marcada na página, com descarte de conteúdo com mais de 60 dias;
  3. sem nenhuma das duas, a data da coleta.
- Veículo pelo domínio quando a fonte não informa.
- `resolver_links_pendentes()`: resolve até 250 links por execução. Na busca automática, também:
  - remove duplicados, redes sociais e o portal próprio;
  - preenche o veículo;
  - corrige a data de 1º de janeiro.
- A curadoria da DICOM só tem o link corrigido.

## 5. Teste (cópia isolada com os dados do clone, sem coleta nova e sem chaves)

- 12 casos sem rede aprovados.
- Data lida em página real do G1 (2026-11-05).
- Migração completa:
  - os 831 links goto foram resolvidos, sem nenhuma falha;
  - a base passou de 3.393 para 2.592 notícias;
  - nenhum veículo ficou ausente.
- Notícias automáticas por mês: setembro 30 (igual), outubro 89 para 50, novembro 504 para 90, dezembro 12 para 5.
- Duas gravações seguidas dão o mesmo total.
- Harness 3/3.

Em produção, a migração leva cerca de quatro execuções do robô, com até 250 links por vez e três execuções por dia.

## 6. Depois da publicação

1. Acompanhar as quatro primeiras execuções no Actions: a linha `[Links]` do log mostra o progresso.
2. Com os links resolvidos, disparar uma vez o workflow manual com "Executar saneamento", que aplica as regras novas de título à base inteira.
3. Conferir a produção: total, ranking de veículos e novembro.

## 7. Próximas etapas sugeridas

- Agrupar a repercussão (mesma pauta em vários veículos) na interface.
- Aplicar o redesenho Gov.br de 16/11/2026 (`index_govbr_hallmark.html`) aos dados reais.
- Relatório mensal automático do clipping em Word para a Diretoria.
