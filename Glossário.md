Alguns termos técnicos relevantes para contrato e demais entendimentos:

* **Resumo**: os resumos são representados no XML pela tag `<article>`, apenas isso. Como se trata de um congresso o resumo também é portador de cópia das informações de agendamento (vcalendar), tais como data e local da apresentação do resumo. Os "dados brutos" do resumo, sem data, local ou palavras-chave, são aqueles contidos (ver *workflow*) nas entregas de material do tipo *HTM1*. 

* **Conteúdo-extra**: todo o restante do conteúdo que não é *resumo*... Com o cuidado de lembrar que os dados de agendamento são mais enfatizados como conteúdo-extra. Se data tag `<sec>` excluirmos as tags `<article>`, ficamos com "conteúdo-extra", mas não é tudo: é também considerado *conteúdo extra*, a capa, as instruções de submissão, os anúncios, os cursos, etc.

* **Conteúdo-extra estático**: imagens, capas, banners, instruções de submissão, etc. não são afetados pelos resumos nem pelo calendário do evento. Por isso chamamos esse material de *estático*.

* **Conteúdo-extra dinâmico**: índices de palavras-chave (relacionando lista de resumos), datas e horários, locais, etc. são afetados pelos resumos, e, como conteúdo, são gerados dinamicamente.



