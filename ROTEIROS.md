# Consultar os componentes e interpretar as provas

O [estúdio editável](https://github.com/Appmite/Appmite/blob/dev/docs/prototipos/estudio/README.md) é uma simulação. Abra os três SVGs na mesma pasta e comece pelo tamanho desejado. A primeira coluna leva à referência técnica mantida pelo titular. As entradas abaixo não dependem de um portal publicado.

| Componente | Exercício de leitura | Evidência e limite |
|---|---|---|
| [PageZone](https://github.com/Appmite/Appmite/blob/dev/docs/inventario.md#pagezone) | Abrir o primeiro projeto. Conferir a identidade do cabeçalho e a troca do centro. | 300 combinações montadas. As filhas misturadas a texto ainda passam pela validação. |
| [HeaderZone](https://github.com/Appmite/Appmite/blob/dev/docs/inventario.md#headerzone) | Alternar o tamanho e localizar o menu. | Quatro combinações. A faixa não garante o alinhamento dos itens da barra. |
| [HeaderBar](https://github.com/Appmite/Appmite/blob/dev/docs/inventario.md#headerbar) | Comparar extremos ocupados com título central. | 24 combinações, oito assinaturas. Não prometer mudança de posição por titleAlign. |
| [EnclosureContent](https://github.com/Appmite/Appmite/blob/dev/docs/inventario.md#enclosurecontent) | Comparar centro com e sem trilho lateral. | Quatro combinações de presença das laterais. Não pressupor controle de rolagem do documento. |
| [ContentWrapper](https://github.com/Appmite/Appmite/blob/dev/docs/inventario.md#contentwrapper) | Distinguir classe aplicada na raiz da aplicada ao interior. | Oito combinações. A classe externa solicitada não apareceu no ensaio de atualização. |
| [SectionWrapperBase](https://github.com/Appmite/Appmite/blob/dev/docs/inventario.md#sectionwrapperbase) | Observar o agrupamento dos campos do registro. | Oito combinações. Não persistir chaves de negócio com base em data-section. |
| [FooterZone](https://github.com/Appmite/Appmite/blob/dev/docs/inventario.md#footerzone) | Alternar o tamanho com o formulário já salvo. | Quatro combinações. A ligação entre arquivos conserva o estado representado, sem comprovar persistência de dados. |
| [NavIcon](https://github.com/Appmite/Appmite/blob/dev/docs/inventario.md#navicon) | Comparar trilho amplo com navegação sob demanda. | 48 combinações. O perfil toolbar não equivale ao de menu de comandos. |
| [ButtonX](https://github.com/Appmite/componentes/blob/dev/inventario.md#buttonx) | Acionar Salvar sem data e voltar ao campo inválido. | 16 combinações. O protótipo simula uma ação. O legado produz um label. |
| [MenuX](https://github.com/Appmite/componentes/blob/dev/inventario.md#menux) | Abrir o menu e iniciar a simulação de carga. | 27 combinações. Não usar o par global_menu como dado de negócio. |

## Reproduzir o que já é observável

- Estrutura e entradas inválidas — seguir o [ensaio DOM](https://github.com/Appmite/Appmite/blob/dev/docs/ensaio-dom.md). Usar o mesmo Preact para as identidades de tipos. Não agregar resultados da chamada externa e da montagem como se fossem o mesmo teste.
- Formulário — confrontar [HTML serializado](https://github.com/Appmite/componentes/blob/dev/ENSAIO-FORMULARIO.md) e DOM vivo. Anotar o primeiro valor, o resultado do clique e os pares de envio. O CSS não foi carregado nesse experimento.
- Inicialização — distinguir o [resultado ao resolver e ao terminar](https://github.com/Appmite/boothtml/blob/dev/DIAGNOSTICO.md). No quadro 14, um de dois é um exemplo de contagem válida. O lote atual não garante o denominador.
- Alternativas externas — a [comparação em Chrome](https://github.com/Appmite/RCF-transversal/blob/dev/COMPARACAO.md) cobre teclado e custo de pacotes independentes. Não anunciar nenhuma como integração instalada.

## O que pode ser distribuído

Nenhuma das dez entradas teve demonstração suficiente para classificar uma release HTML e CSS puro. O teste sem scripts de MenuX revelou conflito de formulário. Para CSS com JS nativo não há artefato independente comprovado por estas fichas. Para SCSS e TSX permanecem o grafo de origem e o impedimento de importação de estilos já descritos no [manual](MANUAL.md). As três classes de G3 ficam reservadas a versões testadas. O estado de investigação não cria uma quarta classificação de compatibilidade.

Ao revisar uma ficha, conferir a referência selecionada e as dependências realmente disponibilizadas antes de exibir instalação ou playground. Registrar operações que exigem outro formato ao lado da ação afetada. Usar a [matriz de publicação](https://github.com/Appmite/site/blob/dev/PUBLICACAO.md) antes de substituir os vínculos Git.
