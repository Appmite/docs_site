# RCF · Portal de documentação do AppmiteUI

Este RCF especializado está subordinado ao [RCF global da organização Appmite](https://github.com/Appmite/RCF-transversal/blob/dev/RCF.md). Sua leitura, consulta e observância são obrigatórias em toda revisão. Em conflito prevalece o global. A revisão de impacto e as adaptações nos demais repositórios atingidos são condição de conclusão. Esta especificação define o destino e os critérios de aceite. O suporte comprovado depende das evidências indicadas.

## D1. Responsabilidade e origem

O portal consolida o uso independente e integrado dos subprodutos da [organização](https://github.com/Appmite). Cada produto fornece API, versão, exemplos, restrições e evidências. O portal deve indicar a revisão correspondente, preservar documentação anterior e encaminhar divergências ao titular. Uma mudança editorial jamais altera o contrato de origem.

## D2. Página por produto, componente e versão

1. Registrar finalidade, dependências obrigatórias e opcionais, instalação mínima, uso direto, configuração, valores padrão, tipos, eventos, estados, descarte, erros, acessibilidade, temas e migração. Apresentar consumo isolado e caso integrado removendo cada opcional separadamente.
2. Identificar os formatos G3 por funcionalidade. Vincular cada exemplo, ilustração, demonstração interativa e parâmetro ao formato testado e à limitação exata. Para parcial, a página e cada exemplo distinguem o que funciona e o que exige outra distribuição. Para incompatível, omitir oferta de CSS específico. Não converter um teste pendente em selo de suporte.
3. Reutilizar casos oficiais do produtor, sem segunda cópia editável. Oferecer controles de tema, modo, largura, idioma, direção e estado, código mínimo correspondente e saída esperada. Permitir consulta estática acessível quando o exemplo interativo estiver indisponível.
4. Conferir link de API, release, hash e URL imutável do canal. Relacionar a versão do produtor com a da composição, dependências compatíveis e documentação anterior. Evitar instruções que misturem versões.

## D3. Operação

Publicação estática planejada via GitHub Pages em docs.appmiteUI.jcem.pro. Conferir busca, rotas profundas, navegação por teclado, histórico, base path, links sem sessão, idiomas e G5. Exemplo que só funciona com dependência herdada da página reprova. Validar em ambiente limpo e manter a versão anterior em caso de falha. FT-038 responde pelo conteúdo de origem, FT-004 pelos casos de demonstração e FT-035 pelos limites de publicação.

## D4. Demonstrações e procedência

O portal deve manter fichas por versão e conservar a distinção entre capacidade especificada, exemplo executado e suporte homologado. Aplicar os [contratos globais](https://github.com/Appmite/RCF-transversal/blob/dev/CONTRATOS.md) conforme a [matriz local](MANUAL.md).

### D4.1 Demonstração sem confusão de versões

Aplicar o [protocolo de G5](https://github.com/Appmite/RCF-transversal/blob/dev/PROTOTIPACAO.md) a cada exemplo. Os [roteiros por componente](ROTEIROS.md) distinguem visualização, operação simulada e execução. Manter o código e as referências de origem no titular. Links para serviços dependem de prova da revisão publicada.

### D4.2 Percurso mínimo e recuperação

Começar pela tarefa e o menor exemplo válido. Expor opcionais, compatibilidade, composição e migração em níveis posteriores, mantendo restrições e custo visíveis antes da escolha. Oferecer o caso sem adaptador antes da integração. Verificar se a pessoa identifica a dependência opcional e consegue removê-la sem perder o caso básico. Testar um caminho direto por URL para a versão e o estado documentados.

Vincular [composição](https://github.com/Appmite/Appmite/blob/dev/docs/prototipos/estudio/README.md) e [formulário ampliado](https://github.com/Appmite/componentes/blob/dev/docs/prototipos/ampliacao/README.md) como desenhos. Na demonstração executável, cotejar erro local, falha de rede e recusa de configuração com C1.1 e C5.1 globais. Registrar o que muda em foco, anúncio, envio e seleção de tema. Não prometer recuperação por ação desenhada.

### D4.3 Descoberta de controles

Consultar o [catálogo de componentes](https://github.com/Appmite/componentes/blob/dev/CATALOGO.md) e seu [índice de nomes](https://github.com/Appmite/componentes/blob/dev/ORIGENS.md). A busca por alias ou tarefa deve remeter ao ID de destino e à versão. Exibir separadamente categoria de uso, estado de entrega, formato e nível de compatibilidade. Uma pesquisa por grade precisa distinguir tabela, edição por célula e coleção de cartões. Um item só especificado pode expor requisitos e desenhos com estado identificado. Nunca oferecer exemplo de instalação como se já existisse uma versão compatível.

### D4.4 Evidência e equivalência de comportamento

Vincular o nome de cada controle à sua [ficha de planejamento](https://github.com/Appmite/componentes/blob/dev/especificacoes/README.md) pelo ID do [catálogo](https://github.com/Appmite/componentes/blob/dev/CATALOGO.md). Ao apresentar uma opção, distinguir a intenção no Appmite, o termo de origem, a configuração suportada pela versão escolhida e a evidência de execução. Não gerar documentação pública de API a partir de identificadores coletados de bibliotecas. Usar os [casos de regressão](https://github.com/Appmite/componentes/blob/dev/especificacoes/CASOS.md) como roteiros de prova. Informar a alternativa disponível sem script e o efeito que ela não cobre.

As [capacidades com referência comercial](https://github.com/Appmite/componentes/blob/dev/especificacoes/AMPLIADO.md) seguem as mesmas regras de descoberta e acesso de qualquer controle do projeto. A denominação de uma edição externa cabe somente na atribuição da fonte. Não criar filtro de pagamento, símbolo de bloqueio ou promessa de funcionamento com base na comparação.

### D4.5 Autoria externa

Seguir o [percurso de autoria e prova](AUTORIA-TEMAS.md) e o [contrato de temas](https://github.com/Appmite/RCF-transversal/blob/dev/TEMAS.md). Documentar os dois padrões e seus modos com recursos do produtor. Para qualquer outro tema explicar o arquivo externo sob gestão do consumidor. Não manter temas de terceiros no projeto, nos exemplos ou nas distribuições. Evidenciar diferenças entre nível de personalização, categoria de uso, formato e suporte efetivo da versão.

### D4.6 Evidência por tarefa e origem do valor

Usar a [ordem de engenharia](https://github.com/Appmite/RCF-transversal/blob/dev/ENGENHARIA.md). Cada demonstração deve apontar para o ID, a tarefa, a revisão do desenho, a versão do artefato e o ambiente comprovado que existirem. Exibir o que ainda falta. Um exemplo de autoria pode explicar uma intenção sem oferecer instalação ou simular resultado verificado.

Na comparação sem script e com integração, apresentar lado a lado a operação, a alternativa e a perda. Em B007, demonstrar como selecionar texto quando a escrita automática falha. Em A041 distinguir selecionar arquivo e controlar a câmera. Em A033 identificar quais operações a tabela de leitura não cobre. Não atribuir classe G3 pela aparência idêntica ou por prova de outro formato.

Na revisão de tema, conduzir da parte ao nome público, ao valor esperado, ao escopo vencedor e ao valor observado no destino. Explicitar se o valor veio da base, família, exceção, preferência de acesso ou consumidor. Reproduzir retirada e falha de versão. Em indisponibilidade do canal, manter o estado de planejamento ou a evidência histórica devidamente identificada. Não redirecionar o exemplo para outra versão como se a prova fosse a mesma.
