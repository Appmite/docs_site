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
