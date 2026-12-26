# Manual de revisão dos casos de consumo

Origem das obrigações de distribuição em [RCF-transversal #6](https://github.com/Appmite/RCF-transversal/issues/6). Abaixo estão fichas de estudo, sem comando de instalação inferido a partir de um nome de projeto. A versão é a revisão da evidência. Cada execução futura deve informar o pacote e a versão exata que usou.

| Assunto e revisão do caso | Exercício | Resultado observado e limite |
|---|---|---|
| [PageZone](https://github.com/Appmite/Appmite/blob/2b69f20/docs/estudo-composicao.md) | Começar com o centro. Acrescentar cabeçalho e rodapé e depois trocar sua ordem. Repetir com lateral. | A ordem inversa é recusada. A opção de classe lateral sofre mutação. A chamada externa não testa o conteúdo do centro. |
| [ButtonX e MenuX](https://github.com/Appmite/componentes/blob/df43861/ESTUDO.md) | Comparar a saída de estilos do material migrado com a revisão de origem. | O CSS de MenuX coincidiu. O import de variáveis de ButtonX impede o mesmo ensaio. Sem verificação de formulário ou teclado. |
| [Inicialização](https://github.com/Appmite/boothtml/blob/e5f8403/ESTUDO.md) | Comparar retorno paralelo com dois recursos de durações diferentes. Repetir com falha. | O primeiro resultado chega antes de completar o lote. Não o usar como sinal de prontidão integral. |
| [Conjunto](https://github.com/Appmite/Appmite/blob/69b66dd/docs/prototipos/README.md) | Trocar largura, modo e tema. Abrir o menu, provocar uma falha e voltar. | Simulação navegável em PDF. Não executa o produto. |

## Como ler a compatibilidade

Para cada função confrontar primeiro HTML puro com CSS entregue, depois CSS e JS nativo, depois fontes SCSS/TSX sem framework obrigatório. Repetir com e sem cada adaptador anunciado. Registrar controle, ação, ambiente, pré-condição, resultado, limitação e formato alternativo na própria ficha e em cada exemplo. Nenhum dos quatro estudos acima prova, por si, uma classificação CSS.

Um menu que permite alcançar todos os destinos por links, mas exige script para comandos adicionais, pode ser parcial **se** essa utilidade tiver sido verificada. Um painel apenas desenhado, sem ação útil, não ganha oferta de CSS. Um componente totalmente compatível precisa demonstrar todas as funções da versão sem JS. Teste ausente mantém a classificação em aberto.

## Decisão sobre a ferramenta de demonstração

| Candidata | Utilidade | Contraprova necessária |
|---|---|---|
| [Storybook para Web Components e Vite](https://storybook.js.org/docs/get-started/frameworks/web-components-vite) | Separar histórias, variações e revisão de controles em ambiente de autoria. | Repetir cada exemplo exportado em documento vazio, sem o runtime do explorador. |
| [VitePress](https://vitepress.dev/guide/using-vue) | Combinar manual em Markdown e demonstrações Vue quando adequadas. | Desabilitar hidratação e verificar leitura e navegação. Evitar que dependências do portal completem um exemplo incompleto. |
| [Sandpack](https://sandpack.codesandbox.io/docs) | Edição ao vivo com dependências do exemplo. | Simular indisponibilidade do serviço e medir tráfego inicial antes de optar pela execução sob demanda. |

Preservar a página estática como caminho de consulta e o caso do titular como referência executável. Avaliar Storybook primeiro para autoria isolada e editor sob demanda apenas quando editar for parte do aprendizado. Nenhum motor foi homologado, instalado ou tornado dependência do produto.

C1 e C2 exigem versão e sequência de estados na ficha. C3 e C4 exigem execução limpa e comparação isolada. C5 exige exibir o resultado da submissão sem registrar dados pessoais. C6 e C7 exigem controle de largura real da prévia, foco, idioma e direção. C8 exige mostrar custo por entrada e confirmar ausência de opcionais pela rede e pelo grafo.
