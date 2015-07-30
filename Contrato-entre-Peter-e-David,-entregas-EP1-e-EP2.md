Considerando que na [cadeia de suprimentos do Projeto Resumos do SBPqO-2015](https://github.com/ppKrauss/SBPqO-2015/blob/master/README.md) o controle fiscal e de qualidade deve realizado a cada recebimento/entrega, de um prestador para o outro (participantes da cadeia), o presente documento, descritivo das **entregas *EP1.5* e *EP2.5* de Peter para David**, é parte integrante das Condições Gerais firmadas entre as partes do Projeto.

A seguir *XML1* (dividido em *XML1/res* e *XML1/cont*)  são os rótulos de materiais entregues, conforme fixado no *workflow* geral do projeto.

## Prazos
A entrega *EP1.5* (XML1), conforme fixado em entendimentos prévios, tem como data máxima (12hs de) 6/8/2015. A entrega *EP2.5* (12hs de) 20/8/2015.

## Checklist de aceitação de XML1
*  Arquivo *MIME text/xml*  codificado em  UTF-8, conforme recomendações [ePING, Tabela 12 – Meios de Publicação](http://eping.governoeletronico.gov.br/#p2s3.1).
* Estruturação conforme [`amostras/loteMix-t2`](https://github.com/ppKrauss/SBPqO-2015/blob/master/amostras/loteMix-t2.xml).
* ...

### Atualizações do formato 2015
Apesar das convenções de 2014 terem sido mantidas, houveram pequenas mudanças no *XML schema* das entregas fixadas pelo presente contrato. A ilustração abaixo evidencia os atributos introduzidos em 2015,

``` xml
<sec id="PE" label="PE" sec-order="0" subsec="" sec-type="modalidade">

<days n="1"><day iso="2014−09−04">04/09/2014</day></days>
<locations><location idref="loc2">Sala Camerino – 1 andar</location>
</locations>

<keys><key pubid-list="PE004" id="k10">Acolhimento</key> ...

<article id="PE001" secid="PE">
...

<period><start day="2014−09−04">9:00</start>...

... <location idref="loc2">Sala Camerino – 1 andar</location>

... <keys><key idref="k2">Aulas</key> ...

```
Resumindo em XPath, esses são os novos atributos:
* `/sec/days/day/@iso`
* `/sec//key/@id`
* `//article//key/@idref`
* `//article//location/@idref`

