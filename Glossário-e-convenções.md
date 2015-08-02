## Glossário
Alguns termos técnicos relevantes para contrato e demais entendimentos:

* **Resumo**: os resumos são representados no XML pela tag `<article>`, apenas isso. Como se trata de um congresso o resumo também é portador de cópia das informações de agendamento (vcalendar), tais como data e local da apresentação do resumo. Os "dados brutos" do resumo, sem data, local ou palavras-chave, são aqueles contidos (ver *workflow*) nas entregas de material do tipo *HTM1*. 

* **Conteúdo-extra**: 

  * **Conteúdo-extra estático**: imagens, capas, banners, instruções de submissão, etc. conforme exemplificado pelo [conteudoExtra2014](https://github.com/ppKrauss/SBPqO-2015/blob/master/amostras/conteudoExtra2014.zip), não requerem template (não são afetados pelos resumos nem pelas planilhas). Por isso chamamos esse material de *estático*.

  * **Conteúdo-extra dinâmico**: todo o restante do conteúdo, transformado dinamicamente em XML a partir das planilhas (de horários, locais, palavras-chave, etc.)... Pode ser isolado no XML1 (tag `<sec>`) se excluirmos as tags `<article>`.  É gerado dinamicamente.

## Convenções de sintaxe nos nomes de arquivo
Sintaxe dos nomes dos arquivos nas pastas [`amostras`](https://github.com/ppKrauss/SBPqO-2015/tree/master/amostras) e [`entregas`](https://github.com/ppKrauss/SBPqO-2015/tree/master/entregas):&nbsp; `NOME-tXvY.ext.zip`, onde `NOME.ext` é o nome original do arquivo, e `X` e `Y` a numeração sequencial da versão (1.1, 1.2, 2.1, etc.) que é hieraquizada em *teste* (1 para primeira tentativa, 2 para a segunda, etc.) e *versão* (pequenas alterações de formato ou correções do arquivo). Exemplos: `AO-t1v1.html.zip`, o primeiro teste de dados brutos, `AO-t1v2.html.zip` uma versão convertida para UTF8 e acrescida de tags para encapsulamento. Quando a versão não requer backup (controle pelo git) pode-se dispensar o indicador de versão `vY`.

