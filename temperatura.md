# Temperatura

A temperatura é uma informação gerada pelo leggoR usando a classificação dos eventos e seus respecitivos pesos. Quanto mais eventos relevantes a proposição tiver, maior será sua temperatura no período. Portanto, a temperatura é uma medida de quanto a proposição está sendo discutida, mexida e efetivamente em tramitação no Congresso.

O cálculo da temperatrua surgiu com o objetivo de produzir uma metáfora compreensível de quão ativa está a tramitação de uma proposição. A temperatura deve ser um indicativo de atuação recente e de chance de progresso em curto prazo na proposição.


### Eventos

Como já mencionado, a temperatura é calculada a partir dos eventos. Um evento aqui é um evento definido pelo Parlametria. Esses eventos são criados a partir de eventos definidos pela câmara e senado, mas também a partir de outros sinais que o congresso não chama de eventos. Por exemplo, se uma proposição entra na pauta da semana, criamos um evento no parlametria, mas não há um evento correspondente no congresso. 

Hoje os eventos têm 3 níveis de prioridade criados manualmente (também chamados de pesos). Esses níveis determinam o quanto eles impactam na temperatura.

### Cálculo
A temperatura de uma proposição é um conceito criado com o objetivo de medir quão movimentada está a tramitação de um Projeto de Lei num determinado período, indicando quanto esforço tem sido empregado por atores do processo legislativo em avançar/barrar o projeto.

A temperatura de um PL pode ser calculada com diferentes granularidades/períodos (dia, semana, mês). Além disso, é possível escolher o tamanho da janela do histórico recente a ser considerado no cálculo (ex: os últimos 22 dias, ou as últimas 4 semanas). A temperatura de um período é definida como a quantidade de eventos ocorridos nesse período ponderados, estes pesos são dados de acordo com o tipo de evento (despacho, discussão e votação, etc) além do local do evento também influenciar o peso (plenário, ccj, cft, comissões especiais e cae têm um peso maior). A função de temperatura é dada pela fórmula:

![fórmula da temperatura](https://github.com/parlametria/leggoR/raw/master/wiki/images/formula_temperatura.png)

onde:  

  - n é o tamanho da janela móvel a ser utilizada
  - j é o índice da janela móvel a ser utilizada
  - alpha é a taxa de decaimento (deve estar entre 0 e 1);  
  - vj é a quantidade de eventos ponderados (requerimentos, votações, etc) do período de índice j na janela;  
  - t é a temperatura recente do período;  

Para acessar o relatório completo sobre o cálculo da temperatura com exemplos e visualizações acesse [aqui](https://parlametria.github.io/leggoR/backup_vignettes/tutorial_4_relatorio_temperatura.html). Versão em Nov/2020.

Mais análises sobre a temperatura podem ser encontradas [aqui](https://parlametria.github.io/leggo-frontend/temperatura/temperatura-por-tema-2019.html).

## Diagramas

O diagrama a seguir mostra a arquitetura para o cálculo da temperatura no leggoR:

![diagrama de compoenentes da temperatura](https://github.com/parlametria/leggoR/raw/master/wiki/images/diagrama_de_componentes_temperatura.png)

### Fluxo dos dados

A seguir apresentaremos o diagrama com mais detalhes do fluxo da informação da temperatura pelo leggoR.

![diagrama da temperatura](https://github.com/parlametria/leggoR/raw/master/wiki/images/arquitetura_temperatura.png)

O fluxo do cálculo da temperatura envolve 3 etapas principais:
1. Fetcher dos dados de tramitações (*rcongresso::fetch_tramitacao, agoradigital::fetch_tramitacao*): funções responsáveis por acessar as APIs da Câmara e do Senado para recuperar cada evento de tramitação das proposições.
2. Processador dos dados de tramitações (*agoradigital::process_tramitacao*): função responsável por classificar os eventos da tramitação, atribuir níveis de prioridade (peso dos eventos) e extrair os locais dos eventos.
3. Cálculo da temperatura (*agoradigital::get_historico_temperatura_recente_id_leggo*): função responsável por, a partir dos eventos, calcular a temperatura com a granularidade (período de tempo) e demais parâmetros definidos. Aplicando a fórmula citada acima.

