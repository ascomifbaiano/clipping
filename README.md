# Motor de Clipping Inteligente & Dashboard Analytics | IF Baiano

Sistema automatizado de busca, classificação, mineração e monitoramento de menções na imprensa para o **Instituto Federal de Educação, Ciência e Tecnologia Baiano (IF Baiano)**, acompanhado de um dashboard interativo em HTML5/JS com estatísticas históricas.

---

## Sobre a Aplicação
O Motor de Clipping Inteligente monitora diariamente matérias veiculadas na grande imprensa (Google News, Bing News), portais governamentais (MEC, CONIF, Planalto) e mídias regionais/locais de todas as cidades onde o IF Baiano possui *campus*. O sistema classifica as matérias automaticamente por eixos institucionais, abrangência de mídia e campus associado.

## Funcionalidades Principais
- **Varredura Multi-Motor**: Coleta contínua de notícias via Google News RSS, Bing News RSS e raspagem direcionada em dezenas de portais parceiros da Bahia.
- **Classificação Heurística Automática**:
  - **Eixos Institucionais**: Gestão e RH, Ensino, Pesquisa, Extensão e Institucional.
  - **Abrangência**: Nacional, Regional (Bahia), Governamental, Especializada e Imprensa Local.
  - **Identificação de Campus**: Mapeamento inteligente por cidade ou unidade.
  - **Detecção de Erros da Imprensa (*Somos IF Baiano*)**: Algoritmo para identificar matérias que atribuem ao IFBA ações realizadas pelo IF Baiano em cidades exclusivas.
- **Dashboard Analytics Interativo**: Painel em HTML5/JS com estatísticas em tempo real, filtros dinâmicos por ano/campus, gráficos e exportação instantânea para CSV.
- **Identidade Visual Oficial**: Interface estilizada rigorosamente nas cores institucionais do IF Baiano (Verde `#3E9A2D` e Vermelho `#C80710`).
- **Barra de Acessibilidade Governamental (WCAG 2.1 AAA)**: Controles de alto contraste e redimensionamento dinâmico de fonte com persistência via armazenamento local.

## Tecnologias Utilizadas
- **Scraper & Processamento**: Python 3.x, Pandas, Requests, ElementTree, Unicodedata.
- **Dashboard Frontend**: HTML5 Semântico, Vanilla CSS3 (Custom Properties), JavaScript ES6+, Chart.js, PapaParse.

## Estrutura do Projeto
- `clipping_utils.py`: Módulo central v3.0 com as listas de unidades do IF Baiano e de campi do IFBA, classificação da menção nos dois sentidos (`tipo_mencao`), validação, decodificação dos links do Google News, datas relativas e geração de estatísticas.
- `scraper_clipping.py`: Motor diário v3.0 com 4 camadas (Serper News e orgânico, Google News RSS, Bing RSS, portais locais agrupados uma vez por dia). Janela móvel de 7 dias e resolução gradual dos links `news.google.com` antigos.
- `ingestao_clipping_manual.py`: Leitura somente leitura do documento de curadoria da DICOM, por nome de coluna, com a marca `origem = curadoria_dicom`.
- `limpar_clipping_falsos_positivos.py`: Saneamento da base, sem acesso à rede e sem tocar na curadoria. Só roda no disparo manual do workflow.
- `planejamento_motor_busca_clipping_v3.md`: Diagnóstico e plano da versão 3.0.
- `scraper_busca_profunda.py`: Motor de recuperação de menções perdidas em janela temporal configurável (`DIAS_ATRAS`, padrão: 45 dias). Disparo manual via GitHub Actions.
- `scraper_carga_inicial.py`: Motor de varredura histórica v2.0 com brackets anuais desde 2008 via Serper API + Google RSS + Scraping Direto de portais locais. Checkpoints a cada 3 anos.
- `index.html`: Dashboard analytics para visualização, busca, acessibilidade e geração de relatórios.
- `tokens-ifbaiano.css` e `base-ifbaiano.css`: Tokens e regras de base do sistema visual das aplicações IF Baiano / DICOM, cópia dos arquivos mestres do sistema.
- `data/`: Diretório contendo os bancos de dados históricos em CSV e estatísticas em `stats.json`.

---

## Log de Atualizações (Changelog)

### 15/12/2026 - Motor de Busca v4.1: links novos resolvidos antes de publicar
- **Links do Google**: os antigos terminaram de migrar. Os recém-coletados entravam sem resolver e só eram corrigidos na execução seguinte; enquanto isso, posts de redes sociais e páginas do próprio portal apareciam como notícia, com o endereço do Google no lugar do veículo. Agora passam pela resolução antes de gravar. O que falhar fica na fila `links_pendentes` de `data/estado_busca.json`, fora do site, e é tentado de novo por até 60 dias.
- **Datas**: dia e mês trocados na planilha de curadoria (mês acima de 12) são corrigidos ao gravar.
- **Agendamento**: 06h23, 12h23 e 18h23, fora do minuto zero.
- **Log**: o motor informa por que um link do Google não foi resolvido.

### 03/12/2026 - Novo visual: sistema da DICOM com a marca oficial e o Padrão Mínimo Gov.br
- **Cores da marca**: verde #2F9E41 e vermelho #CD191E, conferidos no manual da marca de 2015. O verde oficial fica nos fios e na marca; textos e botões usam um verde escuro do mesmo tom (#1B5A25), com contraste de 7:1 ou mais.
- **Tipografia**: Rawline (Padrão Gov.br) na interface e Open Sans (manual da marca) nos títulos. Saem Outfit e Merriweather.
- **Camada Gov.br**: Barra Brasil no topo, atalhos de teclado do eMAG (Alt+1 a Alt+4), trilha Ministério da Educação / IF Baiano / DICOM e rodapé com Fala.BR, Ouvidoria, Acesso à Informação e privacidade.
- **Tela**: placar do período em uma faixa só, no lugar dos quatro cartões; gráficos e tabelas em painéis de fio fino, sem sombra e sem faixa lateral; rótulos em letra comum; estados de seleção em contorno; janela do relatório mensal refeita.
- **Acessibilidade**: alto contraste agora troca também a marca para a versão branca; botões de paginação, palavras-chave e botão de limpar busca passam a ter nome para leitor de tela e foco pelo teclado.
- **Arquivos novos**: `tokens-ifbaiano.css` e `base-ifbaiano.css` (tokens do sistema visual) e `marca-if-baiano-horizontal-branca.png` (rodapé e alto contraste).
- **Sem mudança na lógica**: busca, filtros, gráficos, exportação, impressão e relatório mensal funcionam como antes. O bloco de impressão escondido no fim da página, que nenhum código preenchia, foi retirado.

### 03/12/2026 - Motor de Busca v4.0: links google.com/goto, datas pela página e contagem sem redes sociais
- **Links do Google**: desde novembro, o Google devolve `google.com/goto?url=...` no lugar do endereço da matéria, e 831 notícias de 2026 ficaram gravadas assim, sem veículo e sem deduplicação. O motor passa a seguir o redirecionamento até a matéria, nas coletas novas e nos links já gravados (até 250 por execução).
- **Efeito na base**:
  - dos 831 links, 376 eram posts de Instagram, Facebook, Threads e TikTok, 94 eram páginas do portal ifbaiano.edu.br e 223 eram matérias repetidas; todos saem, como já previa a regra de redes sociais e de autoclipping;
  - novembro cai de 504 para 90 notícias de imprensa;
  - a base cai de 3.393 para cerca de 2.600 notícias.
- **Data**: sem data na busca, a data passa a ser lida na própria página (metadados de artigo, JSON-LD ou `<time>`). Conteúdo com mais de 60 dias que volta à busca é descartado. Sem data em lugar nenhum, fica a data da coleta, e não mais 1º de janeiro.
- **Veículo**: quando a fonte não informa, vale o domínio do link, com o nome que o mesmo domínio já tem na base (por exemplo, `falavoce.com.br` vira "Fala Você Notícias").
- **Ruído**: ficam fora os resultados de eleição com o IF Baiano como local de votação, o histórico editorial de periódicos e os sites de cadastro de escolas e de ranking do ENEM.
- **Depois da publicação**: quando a linha `[Links]` do log mostrar zero pendentes, disparar uma vez o workflow manual com "Executar saneamento".
- Plano e diagnóstico: `planejamento_motor_busca_clipping_v4.md`.

### 02/10/2026 - Motor de Busca v3.0: curadoria preservada, Serper corrigido e "Nós Somos" nos dois sentidos
- **Curadoria da DICOM**: a ingestão adicionava as notícias dos jornalistas e o saneamento apagava todas na mesma execução. O documento passou a ser lido pelo nome das colunas (o campus não vai mais para o lugar do veículo), a deduplicação usa só a URL e a curadoria não passa pelo validador automático. A base de teste passou de 1.504 para cerca de 2.700 notícias.
- **Serper**: a camada nunca trazia resultados, porque a chave recusa `num` acima de 10 (erro 400) e o filtro de datas no formato AAAA-MM-DD voltava vazio. Corrigido para `num: 10` e datas em M/D/AAAA, com o erro registrado no log. A camada 4 agrupa os portais com `site:a OR site:b` e roda uma vez por dia: cerca de 16 consultas por rodada.
- **Validação**: comparação por palavra inteira, sem a variante "federal baiano"; nome de cidade só vale com termo de instituição; trecho de resumo usado só em notícias; redes sociais, páginas iniciais e páginas de listagem descartadas; leitura do corpo só em portais `.gov.br`, `.edu.br` e Conif.
- **"Nós Somos o IF Baiano"**: coluna `tipo_mencao` calculada no Python (`correta`, `ambos_citados`, `ifba_no_lugar_do_ifbaiano`, `ifbaiano_no_lugar_do_ifba`) pela sigla colada ao nome da cidade. IFBA citado no lugar de IF Baiano conta no clipping com etiqueta; IF Baiano citado no lugar de IFBA aparece só na aba e fica fora das estatísticas. A regra em JavaScript foi removida do `index.html`. Novas buscas no RSS para o sentido inverso.
- **Links do Google News**: decodificação do formato novo (batchexecute), com a ScraperAPI como contingência. Os links antigos são resolvidos até 150 por execução, e os que já existiam na base com o endereço real são removidos como duplicados.
- **Outros**: datas relativas ("3 days ago", "há 2 dias") e abreviadas, campus decidido pelo título antes do nome do veículo, ordenação estável na gravação, `stats.json` com contagem por origem e por direção de confusão.
- **Workflow**: saneamento só no disparo manual; opção `forcar_camada4`.

### 16/09/2026 - Implementação da Barra de Acessibilidade Institucional e Alto Contraste (WCAG 2.1 AAA)
- **Barra Superior Fixa de Acessibilidade**: Inserção da barra institucional padronizada no topo do `index.html`, contendo botão de alternância de Alto Contraste com ícone vetorial SVG e controles de escala tipográfica (`A-`, `A` normal e `A+`).
- **Tema de Alto Contraste Completo**: Definição de regras CSS específicas para a classe `body.high-contrast` assegurando contraste superior a 7.0:1 (Nível AAA) com fundo preto puro (`#000000`), textos e títulos em amarelo vivo (`#ffff00`) e ciano (`#00e5ff`), e bordas destacadas.
- **Persistência de Preferências**: Armazenamento automático da escala de fonte (`clipping-font-scale`) e do estado de contraste (`clipping-high-contrast`) via `localStorage`, mantendo a configuração ativa entre sessões de navegação.
- **Preservação de Impressão (@media print)**: Ocultação automática da barra de acessibilidade e desativação das regras de alto contraste durante a impressão de relatórios analíticos, garantindo folhas limpas e economia de tinta.

### 07/08/2026 - Reestruturação Radical dos Motores de Busca v2.0 (Arquitetura Multi-Engine 4 Camadas)
- **Diagnóstico de Falhas**: Identificadas e corrigidas as causas exatas de 5 notícias reais perdidas pelo robô antigo (portais locais, redirecionamentos Google RSS, matérias com título genérico mas corpo citando o IF Baiano).
- **`clipping_utils.py` v2.0**: Resolver de URL robusto com decodificação Base64 de links do Google News e extração de Tag Canonical `<link rel="canonical">`. Full-Text Content Scan automático em portais `.edu.br` e `.gov.br`.
- **`scraper_clipping.py` v2.0**: Arquitetura Multi-Engine de 4 Camadas com Serper API Organic + News, Google News RSS fragmentado em sub-queries curtas, Bing News RSS e Scraping Direto de 60+ portais locais da Bahia via Serper `site:domínio`. Janela móvel de 7 dias para capturar matérias indexadas com atraso.
- **`scraper_busca_profunda.py` v2.0**: Versão intensificada do diário com 30+ queries e inspeção de corpo de texto. Janela temporal configurável via parâmetro `DIAS_ATRAS` no GitHub Actions.
- **`scraper_carga_inicial.py` v2.0**: Varredura histórica 2008-hoje com brackets anuais via Serper API (Organic+News) + Google RSS + Scraping Direto de portais locais. Checkpoints automáticos a cada 3 anos para preservar progresso.
- **Garantia de Layout**: O `index.html` foi mantido preservado na camada de layout básico.

### 07/08/2026 - Motor de Busca Profunda e Varredura Histórica 2012 (Recuperação de Menções Perdidas)
- Novo Script `scraper_busca_profunda.py`: Motor de recuperação de menções em janela temporal configurável (padrão: 45 dias). Opera em três fases sequenciais com Serper API com filtro de data preciso (Fase 1), Google News RSS com parâmetros after/before (Fase 2) e Bing News RSS como terceiro motor de diversidade (Fase 3).
- Novo Workflow `busca_profunda.yml`: Disparo exclusivamente manual via GitHub Actions. Aceita o parâmetro `dias_atras` (padrão: 45) para configurar a janela de recuperação sem alterar a rotina diária.
- Novo Workflow `varredura_historica_2012.yml`: Disparo manual com confirmação obrigatória (digitar "CONFIRMAR"). Executa o `scraper_carga_inicial.py` com timeout de 300 minutos para varredura completa desde 2012 até hoje, recompondo a base histórica integral.
- Proteção de Dados: Todos os três workflows incluem `fetch-depth: 0`, `git pull --rebase origin main` e saneamento de falsos positivos antes do commit.

### 07/08/2026 - Reestruturação e Unificação do Workflow do GitHub Actions (.yml)
- Unificação de Workflows: Removido o arquivo duplicado update_clipping.yml (30 minutos) e consolidado o fluxo de coleta e saneamento no arquivo clipping_diario.yml.
- Remoção de Arquivo Inadequado: Deletado o arquivo de dados clipping.csv salvo erroneamente na pasta .github/workflows/.
- Estabilidade de Git Push: Adicionado fetch-depth: 0 no actions/checkout@v4 e incluído o comando git pull --rebase origin main para prevenir rejeições de commit e perda de menções.
- Segurança e Timeouts: Adicionados timeout-minutes: 30 e permissões explícitas permissions: contents: write.

### 20/07/2026 - Desambiguação Profunda (Web Scraping) & Prevenção de Falsos Positivos (IFBA)
- **Desambiguação por Web Scraping (puxar_conteudo)**: Verificação profunda na função `validar_noticia` de [clipping_utils.py](file:///G:/Meu%20Drive/APP/2.%20Projetos%20e%20Aplica%C3%A7%C3%B5es/2.2%20Aplica%C3%A7%C3%B5es%20e%20C%C3%B3digos%20(GitHub)/IF%20Baiano%20APPs/clipping-completo/clipping_utils.py) que realiza requisições HTTP (`requests.get`) para baixar e analisar o texto completo da notícia em tempo real (limpando o HTML com regex em `limpar_html`), garantindo a exclusão de notícias legítimas do IFBA com base na presença de seus 20 campi oficiais.
- **Normalização Antiacidentes Geográficos**: Criação da rotina `normalizar_para_busca` que higieniza e remove termos ambíguos comuns (como a "Medalha Anísio Teixeira", a "Lavagem do Bonfim" e a "Estação da Lapa" em Salvador) antes das buscas de correspondência de campus e validação. Isso impede a falsa associação de prêmios e festivais de Salvador a cidades como Teixeira de Freitas, Senhor do Bonfim e Bom Jesus da Lapa.
- **Refinamento de Regras Salvador e Valença**: Remoção de palavras genéricas (como "reitor", "concurso", "edital") dos termos sinalizadores de confusão nas cidades de Salvador e Valença, evitando o descarte de portarias, licitações e contratações legítimas do IFBA dessas regiões.
- **Auditoria e Saneamento do Banco**: Execução do script [limpar_clipping_falsos_positivos.py](file:///G:/Meu%20Drive/APP/2.%20Projetos%20e%20Aplica%C3%A7%C3%B5es/2.2%20Aplica%C3%A7%C3%B5es%20e%20C%C3%B3digos%20(GitHub)/IF%20Baiano%20APPs/clipping-completo/limpar_clipping_falsos_positivos.py) em lote, expurgando 4 falsos positivos adicionais identificados nas bases de 2023 e 2025.

### 05/07/2026 - Categorização de Mídia, Busca Acadêmica & Filtro de Falsos Positivos (IFBA)
- **Segregação de Abrangência**: Dividida a antiga categoria `'Institucional / Governamental'` em duas categorias distintas: `'Governamental'` (para portais federais, prefeituras e órgãos públicos) e `'Outras Instituições de Ensino'` (para universidades federais como UFBA, e outros Institutos Federais como IFSC, IFSP, IF Sertão PE, etc.).
- **Abas de Segmentação no Frontend**: Adicionadas 3 novas abas no menu superior do dashboard em [index.html](file:///G:/Meu%20Drive/APP/2.%20Projetos%20e%20Aplica%C3%A7%C3%B5es/2.2%20Aplica%C3%A7%C3%B5es%20e%20C%C3%B3digos%20(GitHub)/IF%20Baiano%20APPs/clipping-completo/index.html) (Grande Mídia, Portais Governamentais e Outras Inst. de Ensino). Cada aba possui uma tabela dedicada e paginação dinâmica gerenciada de forma assíncrona por uma rotina JS genérica reutilizável.
- **Badges e Gráficos do Dashboard**: Adicionado o badge CSS `.badge-abrangencia-edu` no visualizador e na rotina de impressão em [index.html](file:///G:/Meu%20Drive/APP/2.%20Projetos%20e%20Aplica%C3%A7%C3%B5es/2.2%20Aplica%C3%A7%C3%B5es%20e%20C%C3%B3digos%20(GitHub)/IF%20Baiano%20APPs/clipping-completo/index.html) e atualizada a paleta de cores do gráfico de abrangência do Chart.js para suportar as 6 categorias de mídia.
- **Busca Acadêmica Expandida (.edu.br)**: Adicionado suporte à varredura dirigida a menções do IF Baiano sob qualquer domínio educacional brasileiro no Google News RSS em [scraper_clipping.py](file:///G:/Meu%20Drive/APP/2.%20Projetos%20e%20Aplica%C3%A7%C3%B5es/2.2%20Aplica%C3%A7%C3%B5es%20e%20C%C3%B3digos%20(GitHub)/IF%20Baiano%20APPs/clipping-completo/scraper_clipping.py) e [scraper_carga_inicial.py](file:///G:/Meu%20Drive/APP/2.%20Projetos%20e%20Aplica%C3%A7%C3%B5es/2.2%20Aplica%C3%A7%C3%B5es%20e%20C%C3%B3digos%20(GitHub)/IF%20Baiano%20APPs/clipping-completo/scraper_carga_inicial.py).
- **Filtro de Auto-Clipping**: Implementado filtro no processamento de links do scraper que descarta matérias originadas no domínio `ifbaiano.edu.br` para evitar registro redundante de notícias institucionais próprias como menções externas na imprensa.
- **Refatoração de Regras de Classificação**: Atualizada a biblioteca [clipping_utils.py](file:///G:/Meu%20Drive/APP/2.%20Projetos%20e%20Aplica%C3%A7%C3%B5es/2.2%20Aplica%C3%A7%C3%B5es%20e%20C%C3%B3digos%20(GitHub)/IF%20Baiano%20APPs/clipping-completo/clipping_utils.py) para classificar adequadamente os novos termos identificadores de outras instituições federais e estaduais de ensino superior e técnico.
- **Filtro Avançado de Falsos Positivos (IFBA vs IF Baiano)**: Criada a função `validar_noticia` em [clipping_utils.py](file:///G:/Meu%20Drive/APP/2.%20Projetos%20e%20Aplica%C3%A7%C3%B5es/2.2%20Aplica%C3%A7%C3%B5es%20e%20C%C3%B3digos%20(GitHub)/IF%20Baiano%20APPs/clipping-completo/clipping_utils.py) para distinguir notícias legítimas do IFBA daquelas que constituem confusão da mídia (identificando se as matérias que usam apenas "IFBA" citam cidades, campi, reitoria ou termos exclusivos de atuação do IF Baiano). Se a matéria referenciar apenas o IFBA e não citar elementos do IF Baiano, ela é sumariamente descartada na raspagem.
- **Saneamento do Acervo Histórico (2008-2026)**: Desenvolvido e executado o script [limpar_clipping_falsos_positivos.py](file:///G:/Meu%20Drive/APP/_Scripts/limpar_clipping_falsos_positivos.py) para auditar retroativamente todos os bancos de dados CSV. O processo eliminou com sucesso 3.283 registros de falsos positivos que haviam sido erroneamente incorporados nas raspagens de anos anteriores, reduzindo e consolidando o acervo histórico para 688 menções e confusões de mídia legítimas.
- **Script Concorrente de Limpeza**: Desenvolvido o script concorrente [buscar_e_limpar_redirecionados_locais.py](file:///G:/Meu%20Drive/APP/_Scripts/buscar_e_limpar_redirecionados_locais.py) com `ThreadPoolExecutor` para resolver redirecionamentos de links codificados do Google News RSS em paralelo nas pastas de dados.
- **Favicon do IF Baiano**: Inserido o ícone da marca vertical oficial do IF Baiano como `favicon.png` em todas as páginas HTML de todas as aplicações do IF Baiano no repositório (incluindo `clipping-completo`, `clipping-main`, `IFBaiano Overlays` e `Teorias EaD Scraper`).
- **Refinamento do Filtro IFBA Legítimo**: Ajustado o algoritmo de distinção de siglas em [clipping_utils.py](file:///G:/Meu%20Drive/APP/2.%20Projetos%20e%20Aplica%C3%A7%C3%B5es/2.2%20Aplica%C3%A7%C3%B5es%20e%20C%C3%B3digos%20(GitHub)/IF%20Baiano%20APPs/clipping-completo/clipping_utils.py) e [index.html](file:///G:/Meu%20Drive/APP/2.%20Projetos%20e%20Aplica%C3%A7%C3%B5es/2.2%20Aplica%C3%A7%C3%B5es%20e%20C%C3%B3digos%20(GitHub)/IF%20Baiano%20APPs/clipping-completo/index.html) para identificar e manter fora do clipping matérias que citam o IFBA de forma legítima (como visitas acadêmicas conjuntas com a UFBA ou termos de engenharia), mesmo quando ocorrem em cidades de atuação do IF Baiano.
- **Filtro de Auto-Veículo**: Adicionada regra em [clipping_utils.py](file:///G:/Meu%20Drive/APP/2.%20Projetos%20e%20Aplica%C3%A7%C3%B5es/2.2%20Aplica%C3%A7%C3%B5es%20e%20C%C3%B3digos%20(GitHub)/IF%20Baiano%20APPs/clipping-completo/clipping_utils.py) para rejeitar matérias cujo veículo seja o próprio IF Baiano (evitando que coletas identifiquem os portais institucionais locais como fontes de mídias externas).

### 27/06/2026 - Otimização Ponytail & Arquitetura Modular
- **Acessibilidade Universal (WCAG / A11y)**: Suporte a alternância de Alto Contraste e atalhos para ajuste de escala de fonte.
- **Criação do Módulo Central (`clipping_utils.py`)**: Centralização das funções de classificação e exportação, reduzindo mais de 350 linhas de código duplicado nos scrapers.
- **Normalização Unicodedata (Degrau 3)**: Implementação de remoção nativa de acentos em Python e JS, simplificando os dicionários de busca e aumentando a precisão das heurísticas.
- **Harmonização da Marca IF Baiano**: Atualização completa das variáveis CSS de cor no `index.html` para as tonalidades oficiais (`#3E9A2D` e `#C80710`).
- **Garantia de Responsividade**: Ajuste fluido para exibição em dispositivos móveis e celulares na vertical (portrait mode).
- **Atualização da Documentação**: Reformulação do arquivo `README.md` com detalhes arquiteturais e histórico de alterações.