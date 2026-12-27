# Como planejar e verificar um tema externo

Guia de autoria para D4.5. Aplicar o [contrato de temas](https://github.com/Appmite/RCF-transversal/blob/dev/TEMAS.md), a [matriz de componentes](https://github.com/Appmite/componentes/blob/dev/MATRIZ-REUSO.md) e o [contrato de layout](https://github.com/Appmite/Appmite/blob/dev/RCF.md). O catálogo descreve requisitos. Ainda não há neste guia uma API de estilos liberada para uso.

## Descobrir se uma parte aceita o ajuste

Para localizar o nome exato, consulte a [matriz por ID](https://github.com/Appmite/componentes/blob/dev/VARIAVEIS.md) e o [registro de variáveis CSS](https://github.com/Appmite/RCF-transversal/blob/dev/VARIAVEIS.md). A matriz indica as funções candidatas. O registro contém nomes completos, tipo, unidade, alcance, valores nas duas bases e regras de herança. Antes de usar uma chave, confira se a versão e o formato escolhidos a leem naquela parte. Esta documentação especifica o contrato em projeto.

| Intenção do autor | O que procurar | O que verificar |
|---|---|---|
| Mudar a ação de E001 em um tema simples | `--am1-action` e `--am1-on-action` no escopo do tema | Validar o conteúdo também em hover e press e o uso da mesma tinta na seleção. Conferir a separação entre ação e foco. Uma mudança de cor só nesse botão não é uma paleta simples. |
| Aumentar o peso dos contornos em tema avançado | `--am1-edge` na região ou `--am1-control-edge` para o campo E019 | O contorno específico vence a reserva comum. Compare o campo com um cartão e um irmão fora da região. Não engrossar junto o foco e as divisórias. |
| Afinar as linhas de A033 sem alterar uma tabela de leitura | `--am1-grid-width` na grade. Se omitida, vale `--am1-divider` onde a grade é renderizada | Trocar o separador no pai e no filho e retirar a exceção local. A grade segue o separador mais próximo e E015 mantém o seu. |
| Redistribuir os filtros da grade em tema pleno | `--am1-region-min` e `--am1-region-weight` somente nas regiões liberadas | Conferir as regras de composição da versão. As chaves não criam uma coluna, não movem nós nem substituem a preferência de largura do usuário. |

Se uma mudança desaparecer, confira o ID, a parte, o estado e a versão. Verifique então a grafia, a unidade, a camada, a fronteira de tema mais próxima e o valor computado no destino. Um número de peso não recebe unidade de comprimento. Uma referência já resolvida no pai pode ignorar o filho. Se a chave não existir naquele formato, conserve a base e registre a lacuna. Não tente adivinhar um nome privado abreviado.

Abra o [catálogo](https://github.com/Appmite/componentes/blob/dev/CATALOGO.md), escolha o componente e leia **Personalização** após a base sem script. Consulte a [norma de propriedades e partes](https://github.com/Appmite/componentes/blob/dev/PERSONALIZACAO.md) para interpretar o nível e a unidade. Use a revisão correspondente à versão de destino. A ficha de planejamento orienta a proposta. A lista pública efetivamente comprovada naquela versão limita a entrega.

Por exemplo, considere um painel com [filtro de duas alças](https://github.com/Appmite/componentes/blob/dev/especificacoes/B018.md#b032) e [grade interativa](https://github.com/Appmite/componentes/blob/dev/especificacoes/A033.md#a033).

1. Para mudar as cores, identifique na linha **Simples** os papéis usados pela pista, pelo intervalo, pelas alças e pela seleção na grade. Verifique todos os consumidores dos papéis alterados. Não deduza um nome de variável a partir do nome da parte.
2. Se o pedido inclui engrossar a pista e afinar as divisões internas da grade, leia **Avançado** em ambos. Preserve o alvo das alças e a moldura externa. A folha inteira passa a avançada.
3. Separar os rótulos dos extremos quando se aproximam ou levar os filtros próprios da grade a uma coluna exige **Pleno**. Posicionar um filtro independente fora da grade exige verificar também as regiões do hospedeiro. A grade não governa seus vizinhos.
4. Leia **Preservar** em cada ficha. Aproxime as alças até o limite permitido, teste a regra de cruzamento e volte à célula em edição depois da troca. Rejeite a folha se trocar a identidade de um extremo, perder a célula ou alterar a escolha de colunas.

Repita o percurso com cada padrão declarado compatível, em claro e escuro, primeiro sozinho, depois com o mesmo arquivo externo e por fim após sua retirada. Registre a base, a versão, o ID, a variante, a parte, o estado simultâneo, o nível mínimo e o resultado. Entregue as diferenças de todos os componentes juntos em um único arquivo externo por tema e versão.

Se a ficha indicar **Sem acréscimo**, use somente as permissões anteriores. O [ícone](https://github.com/Appmite/componentes/blob/dev/especificacoes/E001.md#e008) aceita tinta e escala nas condições indicadas, sem redesenho interno. **Sem ajuste** desde a paleta protege a superfície inteira, como no [canal de anúncios](https://github.com/Appmite/componentes/blob/dev/especificacoes/A053.md#a062). Personalize a mensagem visível no componente que a apresenta.

## De que o autor realmente precisa

1. Escolher versão, formato, base entre os dois padrões, superfícies e estados que se pretende cobrir. Conferir se a versão publica os papéis e as partes necessários. Se faltar um ponto legítimo, documentar a lacuna no produtor. Não alcançar o elemento por sua posição entre irmãos.
2. Identificar a menor liberdade necessária na tabela a seguir. Trabalhar sempre com claro e escuro. Para economizar, manter o que já funciona na base. A omissão herda o valor previsto para aquele modo, inclusive para uma parte nova compatível.
3. Conferir os pares efetivos em cada estado. Uma nova cor principal pode afetar texto sobre ação, foco e seleção. Testar o conjunto mesmo quando a mudança declarada se limita a uma cor.
4. Entregar **um arquivo CSS próprio por tema externo e versão**, fora do projeto. Incluir os dois modos ali. O consumidor decide onde hospedá-lo e se o ativa. Manter fontes de design, registros de verificação e ferramentas com o autor. Sem manifesto adicional obrigatório, instalação no projeto ou pedido a provedor de tema.
5. Confirmar compatibilidade, escopo e procedência antes de habilitar a folha. Escolher a base funcional antes da extensão. Verificar o retorno à base ao remover ou perder o arquivo. Mudança de modo não troca o arquivo.

| Objetivo do autor | Nível | Mínimo a especificar | Exercício obrigatório |
|---|---|---|---|
| Trocar a identidade cromática | Simples | somente os papéis de cor alterados por modo | conferir a mesma ação em botão, diálogo e lista, junto a erro e foco |
| Suavizar contornos, compactar campos ou mudar alinhamento | Avançado | função geral e apenas os desvios de família ou parte necessários | testar dois campos adjacentes, grade com divisórias e alça dupla sem perda de alvo ou salto no foco |
| Redistribuir cabeçalho, região auxiliar e conteúdo | Pleno | áreas públicas existentes, dimensões disponíveis, comportamento estreito e revisão de estrutura | comparar DOM, leitura, Tab e retorno ao mesmo elemento antes e depois. Se exigir mover o nó, interromper o redesenho |

Uma troca de fonte ou raio transforma em avançado até um arquivo de poucas linhas. O autor de paleta não precisa redefinir por controle os estados cuja reserva continuará válida. Se a modificação só pretende espessar separadores internos de uma grade, começar pela parte da grade. Mudar a função de toda a família só quando outras coleções também devem ser afetadas.

## Folha de decisão do autor

| Campo a registrar pelo autor | Exemplo de preenchimento de planejamento |
|---|---|
| Identidade, revisão e origem | identificador exclusivo do consumidor, primeira revisão, distribuição própria |
| Base e compatibilidade | referência Linha nos dois modos, restringir ao contrato da versão verificada. Enquanto não houver versão aprovada, manter como estudo |
| Nível e escopo | simples, região local com E001, E017, E019 e E032. Incluir painel deslocado. Irmão continua na base |
| Mudança | par de conteúdo e superfície de ação por modo. Preservar as métricas da base e rever estados derivados |
| Reserva | base do mesmo modo se ausente, recusar arquivo inválido antes da ativação, manter última revisão íntegra para reversão |
| Provas | pares efetivos, estados concorrentes, acessibilidade, motores e dispositivos, ordem de folhas, custos por corpo, falha e retorno |
| Decisão | registrar combinações aprovadas, limitações e alterações que obrigam nova avaliação |

O registro de decisão não faz parte do carregamento. No percurso de documentação futura, mostrar separadamente o que é valor de autoria, nome público da versão, valor herdado e resultado computado, incluindo a origem da substituição vencedora. Não inferir chave de CSS a partir dos nomes desta ficha.

## Caso medido nos quatro desenhos existentes

Nos [SVGs do formulário de 320 px](https://github.com/Appmite/componentes/tree/dev/docs/prototipos/ampliacao), calcular contraste sRGB pela definição de [luminância relativa da WCAG 2.2](https://www.w3.org/TR/WCAG22/#dfn-relative-luminance). Usar o primeiro texto sobre o segundo retângulo, o segundo texto sobre o primeiro retângulo e o traço do terceiro e quarto retângulos sobre o preenchimento do cabeçalho, igual ao interior dos campos. Razões para 1 arredondadas só para exibição.

| Referência | Marca no cabeçalho | Título na página | Borda no campo | Erro no campo | Raio e traço do primeiro campo em unidades SVG |
|---|---:|---:|---:|---:|---|
| Linha claro | 7,636 | 14,888 | 7,731 | 7,566 | 5 e 2 |
| Linha escuro | 8,700 | 16,923 | 8,978 | 8,640 | 5 e 2 |
| Acervo claro | 8,065 | 12,275 | 6,253 | 7,812 | 16 e 2 |
| Acervo escuro | 9,621 | 15,290 | 8,979 | 8,062 | 16 e 2 |

Os 16 pares medidos superam 4,5 para 1. A mudança de modo conserva a geometria observada dentro de cada referência. A variação entre referências muda raio e tipografia. Seria insuficiente modelá-la só por cor. O traço comum de duas unidades permite estudar um valor compartilhado. Não prova que todo contorno deveria ter essa espessura.

Dois contraexemplos de texto regular em fundo opaco devem ser recusados. Branco sobre #F0F2F4 dá 1,122 para 1. A cor #705290 sobre #142030 dá 2,579 para 1. Verificar sempre o fundo composto real. Os desenhos não provam foco, contraste externo da borda, erro comunicado sem cor, leitores de tela ou navegação funcional.

## Roteiro de aceitação

- **Sem arquivo** conferir os quatro contextos internos sem solicitações de terceiros. Repetir com folha ausente, bloqueada, desatualizada e removida. Não obter tela em branco nem perder texto digitado.
- **Com arquivo** conferir os dois modos, preferência automática, substituição local, vizinho com outra identidade, escopo aninhado e painel deslocado. Inverter a ordem de carregamento e simular chegada tardia. A reserva interna não pode vencer uma substituição válida pela ordem de rede.
- **Com interação** deixar um erro no campo, abrir diálogo por teclado, trocar modo, fechar e verificar origem, rolagem, valor, foco e anúncio único. Repetir em direção oposta, com ampliação, cores forçadas e movimento reduzido.
- **Com mudança de versão** comparar papéis, partes e métricas por formato. Nova região pode herdar uma função existente. Remoção de parte usada por tema pleno requer transição e nova validação. Reverter o par incompatível sem alterar a folha do terceiro no projeto.
- **Com medição** separar bytes e pedidos do produto dos de cada arquivo escolhido. Comparar primeira visita, cache, troca de modo e de identidade pelo [estudo de custo](https://github.com/Appmite/RCF-transversal/blob/dev/MEDICOES-TEMAS.md). Uma paleta sintética não constitui orçamento de rede nem homologação.
