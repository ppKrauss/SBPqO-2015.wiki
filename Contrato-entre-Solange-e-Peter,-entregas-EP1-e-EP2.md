&nbsp;[STATUS DESTE CONTRATO: **ACEITO**]

Considerando que na [cadeia de suprimentos do Projeto Resumos do SBPqO-2015](https://github.com/ppKrauss/SBPqO-2015/blob/master/README.md) o controle fiscal e de qualidade deve realizado a cada recebimento/entrega, de um prestador para o outro (participantes da cadeia), o presente documento, descritivo das **entregas *EP1.1*, *EP1.4*, *EP2.1* e *EP2.4* de Solange para Peter**, é parte integrante das Condições Gerais do contrato firmado entre as partes do Projeto.

A seguir HTM1 e CSV1 a CSV3 são os rótulos de materiais entregues, conforme fixado no *workflow* geral do projeto. O checklist refere-se ao conjunto de condições que serão averiguadas a cada entrega: não sendo cumpridas uma ou mais condições, a entrega não será aceita. O cumprimento de prazo refere-se sempre a entrega aceita.

## Prazos
As entregas EP1.1 e EP1.4, conforme fixado em [entendimentos prévios](https://trello.com/c/QDTyyyQg/14-entregas-ep1-1-e-ep1-4-para-todos-comecarem-a-produzir), tem como data máxima (12hs de) 3/8/2015. As entregas *EP2.1* e *EP2.4*,  (12hs de) 17/8/2015.

## Checklist de aceitação de HTM1
* Arquivo formatado em HTML5 e UTF8 conforme recomendações [ePING, Tabela 12 – Meios de Publicação](http://eping.governoeletronico.gov.br/#p2s3.1).
* Estruturação dos campos conforme `amostras/AO_t2.html`, com 6 campos separados por tags `<br>`.
* Um resumo da entrega, com o número total de resumos, e a lista dos identificadores dos resumos. 
* Nas entregas *EP2.1* e *EP2.4*, uma lista dos IDs dos resumos de fato alterados (serão ignorados os demais), que não podem exceder a 50 resumos alterados ou inclusos (número de deleções é livre).
* Na entrega final das planilhas, *EP2.4*, a planilha [`indiceAutores`](https://github.com/ppKrauss/SBPqO-2015/blob/master/amostras/indiceAutores-t1.csv) não será conferida: será fornecida (por Peter) uma listagem dos nomes de autores com respectivos resumos, a caberá ao responsável confirmar (assinar) que todos os nomes foram de fato contemplados por respectivos resumos.

## Checklist de aceitação dos arquivos CSV 

* Arquivo *MIME text/csv* ([RFC 4180](https://tools.ietf.org/html/rfc4180)), charset UTF-8.

  * CSV1 segue o modelo [indiceDescritores](https://github.com/ppKrauss/SBPqO-2015/blob/master/amostras/indiceDescritores-t1.csv).
  * CSV2 segue o modelo [localHorario](https://github.com/ppKrauss/SBPqO-2015/blob/master/amostras/localHorario-t1.csv).
  * CSV3 segue o modelo [indiceAutores](https://github.com/ppKrauss/SBPqO-2015/blob/master/amostras/indiceAutores-t1.csv).

* os dados CSV precisam estar consistentes entre si e com os IDs dos resumos.

## Responsabilidade Claudio+Solange nos CSVs de conteúdo-extra
... ver [conteúdo extra independente](https://github.com/ppKrauss/SBPqO-2015/wiki/Gloss%C3%A1rio-e-conven%C3%A7%C3%B5es) ... ainda acertando com Thiago  como serão as planilhas... 