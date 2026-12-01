# Gerador de Matriz de Competências

Aplicação web desenvolvida no contexto da **Iniciativa Consultoria (UERJ)** para facilitar a criação e a padronização de matrizes de competências.

O sistema permite selecionar categorias, definir os níveis de cada competência e gerar uma representação visual da matriz, com possibilidade de exportação em PNG.


---

## O problema

A organização de uma matriz de competências envolve selecionar as áreas que serão avaliadas, organizar suas respectivas competências, definir os níveis e manter uma apresentação visual padronizada.

A proposta do projeto é reunir essas etapas em uma única ferramenta, simplificando a montagem e facilitando a geração de matrizes com diferentes configurações.

## A solução

Um gerador interativo que permite personalizar a composição da matriz diretamente pelo navegador.

O usuário escolhe as categorias, ajusta individualmente os níveis de cada competência e visualiza o resultado antes de exportá-lo como imagem.

## Funcionalidades

| Funcionalidade | Comportamento |
|---|---|
| Seleção de categorias | Escolha entre 8 categorias disponíveis |
| Quantidade de cards | Permite utilizar de 2 a 4 cards por matriz |
| Validação de seleção | Impede a utilização de categorias repetidas |
| Níveis de competência | Permite definir individualmente os níveis 1, 2 e 3 |
| Prévia dinâmica | Atualiza a matriz conforme as alterações |
| Layout adaptável | Ajusta a disposição e as dimensões conforme a quantidade de cards |
| Exportação | Gera uma imagem PNG da matriz |
| Reset | Restaura a configuração inicial |

## Categorias e competências

O sistema possui oito categorias previamente configuradas:

| Categoria | Competências |
|---|---|
| **Geral** | Proatividade e Engajamento, Trabalho em Equipe, Organização e Gestão do Tempo, Comunicação |
| **JFIN** | Google Sheets, Google Docs, Conhecimento Financeiro, Prudência |
| **Projetos** | Melhoria de Processos, Pensamento Crítico, Capacidade Analítica |
| **P&I** | Notion, Google Sheets/Excel, Pesquisa Estruturada |
| **Comercial** | Oratória, Escuta Ativa, Técnicas de Venda, Domínio do Portfólio, Diagnóstico |
| **Marketing** | Criatividade, Senso Estético, Atualização de Tendências, Análise de Métricas, Capacidade de Adaptação |
| **Liga** | Ética, Empatia, Consciência Social, Flexibilidade |
| **GP** | Criatividade, Empatia, Inteligência Emocional, Pensamento Crítico |

## Níveis de competência

Cada competência possui três níveis de classificação, definidos individualmente pelo usuário.

- **Nível 1:** representado pela cor vermelha.
- **Nível 2:** representado pela cor laranja.
- **Nível 3:** representado pela cor verde.

A matriz apresenta os níveis por meio de barras visuais, facilitando a leitura e a comparação entre competências.

## Decisões técnicas

- **Seleção dinâmica de categorias.** A quantidade de cards pode variar entre dois e quatro. Os controles são habilitados ou desabilitados conforme os limites estabelecidos.
- **Prevenção de duplicidades.** As opções já selecionadas são desabilitadas nos demais campos, evitando que uma mesma categoria apareça mais de uma vez.
- **Separação entre dados e apresentação.** As categorias e suas competências são organizadas em um objeto JavaScript (`cardsData`), enquanto os níveis selecionados são armazenados em `levelsState`.
- **Renderização dinâmica.** Os campos de edição e os cards da matriz são construídos com JavaScript de acordo com as categorias selecionadas.
- **Layout adaptável.** A área de exportação e a disposição dos elementos são ajustadas conforme a quantidade de cards, mantendo a organização visual.
- **Exportação em PNG.** A biblioteca `html2canvas` transforma a área da matriz em imagem. O processo utiliza escala 2 e ajustes na cópia do documento para preservar a exibição do título na imagem final.

## Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| HTML5 | Estrutura da aplicação |
| CSS3 | Estilização, organização dos elementos e responsividade |
| JavaScript | Lógica de seleção, validação, gerenciamento dos níveis e renderização |
| html2canvas | Conversão da matriz em imagem PNG |

O projeto utiliza JavaScript puro, sem dependência de frameworks ou backend próprio.

## Como utilizar

### Gerar uma matriz

1. Selecione de duas a quatro categorias.
2. Defina o nível de cada competência.
3. Confira o resultado na prévia.
4. Clique em **Baixar PNG** para exportar a matriz.
5. Utilize **Resetar** para retornar à configuração inicial.

## Possíveis evoluções

- Permitir a inclusão e edição de categorias e competências pela própria interface.
- Implementar o salvamento e a recuperação de configurações.
- Adicionar novas opções de exportação e personalização visual.

## Autor

Desenvolvido por [@pethrusaraujo8-ops](https://github.com/pethrusaraujo8-ops), no contexto da Iniciativa Consultoria — UERJ.
